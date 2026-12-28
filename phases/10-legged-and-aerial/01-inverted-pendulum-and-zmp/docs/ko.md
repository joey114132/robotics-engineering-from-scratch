# 도립진자와 ZMP

> 걷는 로봇이 넘어지기 전에 미리 알아채는 방법과 다음 발이 어디에 닿아야 하는지 알아봅니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

누가 뒤에서 확 밀었다고 해 보세요. 발끝에 힘을 실어 버틸 수는 있지만 살짝 밀렸을 때만 가능해요. 발 아래에서 바닥이 위로 미는 곳은 발 길이만큼밖에 움직이지 못하기 때문이에요. 그곳이 ZMP예요.

더 세게 밀리면 몸은 발끝 너머 더 먼 곳에서 멈추게 돼요. 그 지점이 capture point이고 그곳에 발을 놓으면 멈출 수 있어요.

## 핵심 용어

- **Inverted pendulum**: 다리 위에 균형 잡고 선 추입니다. 연필을 끝으로 세운 것과 같아서 잡아 주지 않으면 넘어집니다.
- **Acceleration**: 속도가 얼마나 빨리 바뀌는지입니다. 여기서는 중력 때문에 기우는 속도가 얼마나 빨리 커지는지입니다.

- **ZMP**: zero-moment point입니다. 발 아래에서 지면의 미는 힘이 작용하는 점입니다.
- **Capture point**: 발을 놓으면 넘어짐이 멈추는 지점입니다.


## 문제

걷는 로봇이 뒤에서 밀렸다고 상상해 보세요. 발목으로 세게 버티는데도 계속 기웁니다. 발목은 바닥이 받치는 점을 발바닥 안에서만 옮길 수 있기 때문입니다. 한 걸음 내디뎌야 하는지, 내디뎌야 한다면 어디에 놓아야 하는지 알아야 합니다.

## 개념

무게가 0.9 m 높이에 있는 로봇이 서 있습니다. 발은 발목에서 0.05 m 앞까지 닿습니다. 밀리면 몸이 얼마나 나갈지 계산합니다.

```text
기우는 시간:   sqrt(0.9 / 9.81) = 0.30 s
밀침 0.1 m/s:  0.1 x 0.30 = 0.03 m   발 안
밀침 0.4 m/s:  0.4 x 0.30 = 0.12 m   발 밖
```

이 지점이 capture point입니다. 발 안에 있으면 발목으로 버팁니다. 발끝을 넘으면 발을 내디뎌야 하고 서둘러야 합니다.

```text
발끝을 넘은 거리:  0.12 - 0.05 = 0.07 m
0.30 s 뒤:         0.07 x 2.7  = 0.19 m
디딜 곳:           0.05 + 0.19 = 0.24 m
```

![다리에서 time constant로](../assets/diagram-lipm-flow.png)

*파랑은 무게 하나로 본 몸(one mass at height h)이고 노랑은 발(Foot at p)입니다. 보라는 중력이 몸을 넘어뜨리는 것(Gravity pulls it on)입니다. 초록은 기우는 시간 0.30 s입니다.*

[![두 번의 밀침](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*보라색 기둥은 capture point이고 회색 기둥 두 개는 발의 양 끝입니다. 빨간 화살표는 밀침입니다. 초록은 0.1 m/s이고 버팁니다. 파랑은 0.4 m/s이고 넘어집니다.*

![발목인가 걸음인가](../assets/diagram-capture-decision.png)

*파랑은 capture point를 구하는 것(xi = x + v*Tc)입니다. 회색은 그 점이 발 안에 있는지(inside the foot?) 묻습니다. 초록은 발목으로 버티는 것(ankle)이고 빨강은 발을 내딛는 것(step)입니다.*

![넘어짐과 회복](../assets/fig-fall-and-recovery.png)

*주황은 발목만 쓸 때(ankle only)이고 넘어집니다. 초록은 0.1 s에 내디딜 때(step at 0.1 s)이고 멈춥니다. 회색 띠는 발(foot)입니다.*

<details><summary>The math (optional)</summary>

바닥이 미는 점(ZMP)이 `p`이면 몸은 `x'' = (g / h)(x - p)`를 따릅니다. 기운 정도는 `Tc = sqrt(h / g)`마다 2.7배가 됩니다. Capture point는 `x + v Tc`이고 그 위에 발을 놓으면 더 움직이지 않습니다.

</details>

## 만들기

```python
# 0.9 m -> 0.30 s,  3.6 m -> 0.61 s
def time_constant(h, g: float = G):
    return np.sqrt(h / g)

# body over the ankle, 0.4 m/s, 0.9 m high -> 0.12 m ahead
def capture_point(x, v, h, g: float = G):
    return x + v * time_constant(h, g)

# push 0.4, foot 0.05, step=True -> the foot lands at 0.149 m and the body stops there
def fall_or_recover(v0, h, half_foot, step, t_step=0.1, T=2.0, dt=1e-3):
    state = {}

    def foot(t, x, v):
        xi = capture_point(x, v, h)
        if step and t >= t_step:
            state.setdefault("p", xi)                       # the foot lands and stays
            return state["p"]
        return float(np.clip(xi, -half_foot, half_foot))    # the ankle: only inside the foot

    return simulate(0.0, v0, foot, h, dt, T)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/10-legged-and-aerial/01-inverted-pendulum-and-zmp -q
python3 phases/10-legged-and-aerial/01-inverted-pendulum-and-zmp/code/main.py
```

## 실제 도구로 보기

마지막 테스트가 이 모델을 완성된 SciPy solver와 비교합니다.

## 결과물

`outputs/skill-capture-point-check.md`는 균형 코드의 ZMP 제한, capture point 검사, 걸음 조건을 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 발이 0.05 m 앞까지 닿고 기우는 시간은 0.303 s입니다. 발목이 버틸 수 있는 가장 큰 밀침은 얼마일까요?
2. 거인 로봇은 무게가 네 배 높은 3.6 m에 있고 발은 똑같이 0.05 m입니다. 0.1 m/s의 밀침을 발목으로 버틸 수 있을까요?
3. `code/main.py`에서 `0.4, 0.9, 0.05`를 `0.4, 0.9, 0.15`로 바꾸세요. 발이 세 배 깁니다. 이제 발목으로 버틸까요?

<details><summary>정답</summary>

1. 0.05 / 0.303 = 0.165 m/s입니다.
2. 아닙니다. 기우는 시간이 두 배인 0.61 s가 되어 capture point가 0.06 m 앞이고 0.05를 넘습니다. 더 천천히 넘어지지만 더 멀리 갑니다.
3. 네. 0.12는 0.15 안에 있고 몸은 0.121 m에서 멈춥니다.

사이트 미션: 네, 내딛지 않아도 0.030 m 앞에서 멈춥니다.

</details>
