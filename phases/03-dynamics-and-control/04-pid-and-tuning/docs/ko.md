# PID와 튜닝 (PID and Tuning)

> 가장 흔한 컨트롤러의 세 부분이 각각 하는 일과, gain을 올리면 무엇이 잘못되는지를 배웁니다.

**유형:** 만들기   **선수 지식:** 03/01 샘플링 한계, 03/03 임피던스 제어   **시간:** 약 15분

## 쉽게 말하면

P, I, D 세 부분을 가진 컨트롤러가 장난감 자동차를 정지선에 세운다고 해 보세요. P는 차가 선에서 멀수록 더 세게 밀어요. D는 빠를수록 더 세게 브레이크를 걸어요. I는 차가 선에 못 미친 채로 오래 있을수록 미는 힘을 더해요. 그래서 계속 부는 맞바람도 이겨 내요.

페달을 끝까지 밟고 있어도 I는 못 미친 만큼을 계속 쌓아요. 그러다 나중에 차를 선 너머로 밀어 버려요. anti-windup은 이것을 막아요.

## 핵심 용어

- **PID**: P(오차), I(시간에 따라 쌓은 오차), D(속도에 거는 브레이크) 세 부분으로 조종하는 방법입니다.
- **Gain**: 컨트롤러가 얼마나 세게 반응하는지입니다. 예를 들어 오차 한 단위당 미는 힘입니다.
- **Steady offset**: 어떤 힘이 관절을 계속 미는데 P와 D만 일할 때 남는 오차입니다.
- **Saturation**: 모터가 토크 한계에 닿아서 더 세게 밀 수 없는 상태입니다.
- **Windup**: 포화된 동안 I 부분이 계속 쌓였다가 overshoot를 일으키는 현상입니다.
- **Stable**: 윙윙거리거나 폭주하지 않고 가라앉는 loop입니다.

## 문제

로봇 관절이 흔들려서 누군가 미는 힘과 브레이크의 세기(gain)를 올렸습니다. 이제 관절이 윙윙거립니다. gain은 마음대로 돌릴 수 있는 손잡이처럼 보이지만 관절의 무게, 모터의 힘, 제어 주기가 모두 gain에 한계를 정합니다.

## 개념

한 단계를 손으로 계산해 봅니다. 관절이 목표에 0.5 못 미쳤고 속도는 2입니다. I는 그동안 5를 쌓아 두었습니다.

```text
P:  100 x 0.5 =  50   목표 쪽으로 밀기
I:                5   쌓아 둔 힘
D:  -20 x 2   = -40   브레이크
합: 50 + 5 - 40 = 15
```

![세 항과 하나의 한계](../assets/diagram-pid-structure.png)

*파랑은 오차(Error)입니다. 보라는 P, I, D 세 부분입니다. 회색은 셋을 더한 다음 모터의 한계에서 자르는 것(clip at umax)입니다. 노랑은 부하가 걸린 관절(Joint with load)입니다.*

이제 무언가가 20의 힘으로 계속 되밉니다. P와 D만 있으면 P가 그 힘과 같아지는 곳에서 관절이 멈춥니다.

```text
100 x 오차 = 20이므로 오차 = 0.2
I는 1초에 300 x 0.2 = 60씩 힘을 더해
20을 혼자 버티게 되면 오차가 0
```

[![일정한 힘이 밀어도 선을 지키려는 장난감 자동차 두 대](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*빨간 화살표는 계속 미는 힘입니다. 파란 차(P와 D)는 선에 못 미치고 초록 차(I 포함)는 선으로 돌아옵니다.*

![P, P+D, P+I+D 제어의 응답 비교](../assets/fig-pid-terms.png)

*P만 쓰면 출렁이고 D를 더하면 차분해집니다. 주황 선에서 힘이 걸리기 시작하고(load steps in) I만 남은 오차(offset)를 없앱니다.*

그런데 I는 모터가 한계에 있어도 계속 쌓입니다.

![모터가 한계에 걸린 동안 적분 항이 쌓이는 windup](../assets/diagram-windup.png)

*번호를 따라가세요. 노랑은 모터가 한계에 닿은 것(Motor at its limit)입니다. 빨강은 I가 필요보다 훨씬 커져서(Integral grows) 차를 선 너머로 미는 것입니다. 초록은 한계에서는 쌓지 않는 해법(Clamp)입니다.*

![windup과 clamp를 건 적분기](../assets/fig-windup.png)

*주황(no anti-windup)은 해법이 없어서 1.5 rad 지나칩니다. 파랑(clamped integrator)은 해법을 써서 0.3만 지나칩니다.*

![올린 gain은 명령을 떨게 합니다](../assets/fig-raised-gains.png)

*왼쪽에서 gain이 너무 높으면(after, 주황) 명령이 단계마다 뒤집힙니다. 오른쪽에서 점선보다 위에 있으면 움직임이 커집니다(the loop grows).*

오른쪽 그림의 숫자는 가장 나쁜 움직임이 단계마다 몇 배가 되는지입니다. 1보다 크면 커지고 1보다 작으면 사라집니다.

<details><summary>The math (optional)</summary>

P와 D만 쓰면 `load / kp`만큼 오차가 남습니다. loop의 숫자는 갱신 행렬의 고유값 크기 가운데 가장 큰 값이고 `spectral_radius()`가 구합니다. 이 숫자는 모터의 한계를 고려하지 않습니다. `kd`가 약 `2 J / dt`를 넘으면 loop가 깨집니다(레슨 21).

</details>

## 만들기

```python
def simulate(J, b, kp, ki, kd, dt, n, q_des=1.0, load=0.0, t_load=0.0, umax=np.inf, anti_windup=True):
    q = v = I = 0.0
    out = np.empty((3, n))
    for i in range(n):
        e = q_des - q
        raw = kp * e + I - kd * v              # 50 + 5 - 40 = 15
        u = float(np.clip(raw, -umax, umax))   # raw 200 with umax 20 gives 20
        if not anti_windup or u == raw or e * raw < 0:   # at the limit and pushing deeper: stop adding
            I += ki * e * dt                   # 300 x 0.2 x 0.001 = 0.06 more push each step
        v += dt / J * (u - b * v - (load if i * dt >= t_load else 0.0))
        q += dt * v
        out[:, i] = q, u, I
    return out                                 # the angle, the push and the I part at every step

def spectral_radius(J, b, kp, kd, dt, ki=0.0):   # kd 2 gives 0.946: settles.  kd 40 gives 1.015: grows
    return float(np.abs(np.linalg.eigvals(closed_loop_matrix(J, b, kp, kd, dt, ki))).max())
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/04-pid-and-tuning -q
python3 phases/03-dynamics-and-control/04-pid-and-tuning/code/main.py
```

## 실제 도구로 보기

ROS 2의 control toolbox에는 만들어진 anti-windup이 있습니다.

출처: [control_toolbox 문서](https://control.ros.org/master/doc/control_toolbox/doc/index.html), [PID controller 사용자 문서](https://control.ros.org/rolling/doc/ros2_controllers/pid_controller/doc/userdoc.html), 2026년 11월 9일 확인.

## 결과물

`outputs/skill-pid-tuning-check.md`는 gain을 바꿨을 때 남는 오차와 windup과 샘플링 한계를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 계속 미는 힘이 20이고 `kp`가 200입니다. P와 D만 쓰면 오차가 얼마나 남을까요?
2. `kp`는 100, `kd`는 20, 오차는 1, 속도는 1, I는 0입니다. 모터의 한계는 20입니다. 모터는 얼마로 밀까요? 해법을 쓴 I는 더 쌓일까요?
3. 아래 명령은 관절이 목표를 얼마나 지나치는지 출력합니다. `True`를 `False`로 바꿔 보세요.

```bash
(cd phases/03-dynamics-and-control/04-pid-and-tuning/code && python3 -c "from main import *; print(round(overshoot(simulate(1,2,100,300,20,1e-3,12000,q_des=2,umax=20,anti_windup=True)[0],2),2))")
```

<details><summary>정답</summary>

1. 20 / 200 = 0.1입니다.
2. 100 - 20 = 80을 요구하므로 한계인 20으로 밉니다. I는 쌓이지 않습니다. 모터가 한계에 있고 오차는 더 밀라고 하기 때문입니다.
3. 해법이 있으면 0.31이고 없으면 1.47입니다.

사이트 미션: 1보다 크고 약 1.015입니다. 움직임이 단계마다 1.5%씩 커집니다.

</details>
