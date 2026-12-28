# Lyapunov 안정성을 검사로 확인하기

> 에너지 같은 수 하나로 컨트롤러가 어떤 출발 상태에서도 안정한지 확인하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 03/04 PID와 튜닝, 03/06 LQR   **시간:** 약 15분

## 쉽게 말하면

관절에 매달린 팔을 한쪽으로 살짝 밀어 보세요. 팔은 흔들리고 브레이크가 에너지를 빼 가서 흔들릴 때마다 폭이 작아져요. 움직임의 에너지와 높이의 에너지를 더한 수는 줄어들기만 해요.

Lyapunov function이 바로 이런 에너지 같은 수예요. 브레이크가 너무 늦게 반응하면 흔들림과 같은 방향으로 밀어서 에너지를 오히려 더할 수 있어요.

## 핵심 용어

- **State**: 한순간의 팔의 각도와 속도입니다.
- **Lyapunov function (`V`)**: 목표에서는 0이고 다른 곳에서는 양수인 에너지 같은 수입니다. 이 수가 오르지 않으면 목표 가까이에서 시작한 상태는 계속 가까이에 머뭅니다.
- **Slope (`vdot`)**: 시스템이 움직이면서 에너지 같은 수가 얼마나 빨리 변하는지입니다.
- **Level set**: 에너지 같은 수가 같은 모든 상태를 곡선으로 그린 것입니다.
- **Counterexample**: 기울기가 양수인 상태 하나입니다. 이 에너지 같은 수는 시험을 통과하지 못하지만 다른 수는 통과할 수 있습니다.
- **PD control**: 각도에는 스프링을, 각속도(각도가 얼마나 빨리 변하는지)에는 브레이크를 거는 제어입니다.

## 문제

로봇의 컨트롤러를 조정한 뒤 시뮬레이션 한 번으로 시험했더니 시스템이 가라앉았습니다. 하지만 정지 상태에서 시작한 실행은 시스템이 불안정해도 움직이지 않습니다. 또 출발점 하나로는 발산하는 구석을 놓칠 수 있습니다.

## 개념

팔을 옆으로 1 rad 들고 있습니다. 높이와 spring에 에너지가 쌓이고 멈춰 있으므로 움직임의 에너지는 없습니다.

```text
높이:   9.81 x (1 - cos 1)
        = 9.81 x 0.46  = 4.51
spring: 10 x 1 x 1 / 2 = 5
V = 4.51 + 5 = 9.51
```

이제 `V`가 어느 쪽으로 가는지 봅니다. 마찰 `c`와 브레이크 `kd`가 에너지를 빼 갑니다.

```text
V의 기울기 = -(c + kd) x 속도 x 속도
c = 0.1, 속도 2

kd  2:  -(0.1 + 2) x 4 = -8.4   내려감
kd -1:  -(0.1 - 1) x 4 = +3.6   올라감!
멈춰서 속도 0:           0      아무것도 모름
```

기울기가 양수인 곳이 하나만 있어도 이 `V`는 탈락입니다. 마지막 줄을 보면 멈춘 상태에서 시작한 실행이 왜 아무것도 증명하지 못하는지 알 수 있습니다.

![Lyapunov 시험](../assets/diagram-lyapunov-logic.png)

*번호를 따라가세요. 파랑은 목표에서만 0인 `V`를 고르는 것입니다. 보라는 모든 상태에서(at every state) 기울기가 양수가 아닌지 확인하는 것입니다. 초록은 그러면 팔이 목표 가까이에 머문다는(state stays close) 결론입니다.*

[![정지, 건드림, damping이 있는 팔](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*왼쪽 파란 팔은 브레이크가 나쁘지만 멈춰 있어서 괜찮아 보입니다. 가운데 파란 팔은 같은 브레이크인데 살짝 건드리자 흔들림이 커집니다. 오른쪽 초록 팔은 좋은 브레이크라서 가라앉습니다.*

![실행 한 번과 표본 검사](../assets/diagram-lyapunov-sweep.png)

*빨강은 나쁜 브레이크(Negative damping)입니다. 노랑은 멈춘 상태에서 한 번 돌려 보면(Run once from rest) 놓친다는 뜻입니다. 보라는 여러 상태를 시험하는 것(Sample many states)이고 그 아래 빨강에서 반례(Counterexample)를 찾습니다.*

![화살표와 level set](../assets/fig-lyapunov-level-sets.png)

*가로축은 각도(angle)이고 세로축은 속도(rate)입니다. 고리 하나에서는 `V`가 모두 같습니다. 왼쪽 파란 화살표는 바깥으로 나가지 않고(no arrow points outward) 오른쪽 주황 화살표는 바깥으로 나갑니다.*

좋은 브레이크도 옛 소식을 들으면 엉뚱한 쪽으로 밀 수 있습니다.

![늦게 도착한 속도 신호](../assets/fig-lyapunov-delay.png)

*속도를 바로 보거나(0 ms late, 파랑) 0.1초 늦게 보면(회색 점선) `V`가 내려갑니다. 0.3초 늦게 보면(주황) 올라갑니다.*

<details><summary>The math (optional)</summary>

각도가 `q`이고 속도가 `w`일 때 `V = 1/2 w^2 + (g/l)(1 - cos q) + 1/2 kp q^2`입니다. 움직임을 따라가면 spring과 높이의 항이 상쇄되어 `dV/dt = -(c + kd) w^2`만 남습니다. 그래서 `c + kd >= 0`일 때만 언제나 양수가 아닙니다.

</details>

## 만들기

```python
def V(x, p):   # V([1, 0], DEFAULT) gives 9.51: held 1 rad to the side, not moving
    return 0.5 * x[1] ** 2 + G_L * (1 - np.cos(x[0])) + 0.5 * p["kp"] * x[0] ** 2

def vdot(x, p, h=1e-6):   # speed 2: about -8.4 with kd 2, and +3.6 with kd -1
    grad = np.array([(V(x + h * e, p) - V(x - h * e, p)) / (2 * h) for e in np.eye(2)])
    return float(grad @ f(x, p))

def check(p, n=20000, box=(3.0, 8.0), seed=0):   # tries n random states; returns the worst slope and where it is
    rng = np.random.default_rng(seed)
    xs = rng.uniform(-1, 1, (n, 2)) * np.array(box)
    vd = np.array([vdot(x, p) for x in xs])
    i = int(vd.argmax())
    return float(vd[i]), xs[i]
```

검사가 깨끗해도 증거일 뿐 증명은 아닙니다. 나쁜 상태가 표본 사이에 숨어 있을 수 있습니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/09-lyapunov-stability -q
python3 phases/03-dynamics-and-control/09-lyapunov-stability/code/main.py
```

## 실제 도구로 보기

SciPy의 `minimize`를 `-vdot`에 쓰면 가장 나쁜 상태를 찾아 줍니다.

## 결과물

`outputs/skill-lyapunov-check.md`는 안정하다는 주장을 후보 `V`와 표본 검사로 바꾸는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 마찰이 0.1이고 브레이크가 0.5이고 속도가 3입니다. `V`의 기울기는 얼마일까요?
2. 마찰이 0.1입니다. 브레이크를 얼마까지 음수로 내려도 기울기가 양수가 되지 않을까요?
3. 아래 명령은 속도가 0.1초 늦게 올 때 10초 뒤의 `V`를 출력합니다. 처음 값은 9.51입니다. `0.2`와 `0.3`으로도 해 보세요.

```bash
(cd phases/03-dynamics-and-control/09-lyapunov-stability/code && python3 -c "from main import *; print(round(float(simulate(dict(DEFAULT,kd=5.0),[1.0,0.0],delay=0.1)[-1]),3))")
```

<details><summary>정답</summary>

1. -(0.1 + 0.5) x 9 = -5.4입니다.
2. -0.1까지입니다. 그때는 어떤 속도에서도 기울기가 0입니다.
3. 0.0이고 0.2에서는 0.142입니다. 느리지만 여전히 가라앉습니다. 0.3에서는 300,000을 넘습니다.

사이트 미션: 차례로 양수(6.4), 0, 0입니다. 마찰과 브레이크가 상쇄되는 `kd` = -0.1에서 바뀝니다.

</details>
