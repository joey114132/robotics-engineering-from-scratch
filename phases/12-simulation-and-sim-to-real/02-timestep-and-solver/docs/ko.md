# Time Step과 Solver

> 시뮬레이션 속 공이 떨어진 높이보다 높이 튀는 이유와 한 줄짜리 해결법을 배웁니다.

**유형:** 만들기   **선수 지식:** 12/01 시뮬레이터가 근사하는 것   **시간:** 약 15분

## 쉽게 말하면

상자가 단단한 스프링 패드 위로 떨어져요. 눌린 패드가 상자를 위로 밀어 올리니 상자는 떨어뜨린 높이까지만 올라와야 해요. 컴퓨터는 이 움직임을 정해진 짧은 시간 간격으로 계산해요.
컴퓨터가 옛 속도로 상자를 옮기면 상자가 에너지(여분의 튐)를 공짜로 얻어서 너무 높이 튀어요. 속도를 먼저 갱신하면 대부분 해결돼요.

## 핵심 용어

- **Time step (`dt`)**: 한 번 갱신할 때 시간을 앞으로 넘기는 작은 간격입니다.
- **Integrator**: 시뮬레이션을 한 step 앞으로 보내는 규칙입니다.
- **Old-speed update**: 옛 속도로 움직이는 integrator입니다.
- **Speed-first update**: 속도를 먼저 갱신하고 새 속도로 움직이는 integrator입니다.
- **Energy drift**: 시뮬레이션 속 상자나 진자가 원래 없어야 할 튐이나 흔들림을 얻는 현상입니다.
- **Stiff contact**: 아주 단단한 접촉면입니다. 작은 step이 필요합니다.

## 문제

시뮬레이션에서 공을 떨어뜨렸더니 떨어진 높이보다 높이 튀거나 time step을 키우자 팔이 떨립니다. 물리는 그대로이고 계산만 바뀌었습니다.

## 개념

1 kg짜리 추를 스프링에 매답니다. 스프링은 1 m마다 1 N으로 되당깁니다. 1 m 떨어진 곳에서 가만히 놓습니다. 0.5초짜리 step 하나를 두 가지로 계산합니다.

```text
옛 속도:    x = 1 + 0.5 x 0     = 1.0
            v = 0 - 0.5 x 1     = -0.5
속도 먼저:  v = 0 - 0.5 x 1     = -0.5
            x = 1 + 0.5 x -0.5  = 0.75
```

에너지는 x 제곱의 절반과 v 제곱의 절반을 더한 값이고 0.50 그대로여야 합니다.

```text
            처음   1 step  2 step  12 step
옛 속도     0.50   0.63    0.78    7.28
속도 먼저   0.50   0.41    0.43    0.56
```

옛 속도를 쓰면 없던 에너지가 생깁니다. 속도를 먼저 바꾸면 조금 오르내릴 뿐입니다.

![갱신 순서](../assets/diagram-update-order.png)

*빨강은 옛 속도로 움직이는 방식(Explicit Euler)이고 에너지가 늘어납니다(gains energy). 초록은 속도를 먼저 바꾸는 방식(Semi-implicit Euler)이고 에너지가 일정한 범위에 머뭅니다(stays bounded).*

단단한 패드에는 작은 step이 필요합니다.

[![상자 셋](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*셋 다 옛 속도를 씁니다. 파랑은 step이 3 ms와 1 ms이고 너무 높이 튑니다. 초록은 0.1 ms입니다. 호박색 눈금은 떨어뜨린 높이입니다.*

![drift와 반발](../assets/fig-dt-sweep.png)

*주황은 옛 속도(explicit Euler)이고 파랑은 속도 먼저(semi-implicit Euler)입니다. 오른쪽에서 step(time step)이 크면 둘 다 맞는 높이인 점선(drop height)에서 벗어납니다.*

![step 크기](../assets/diagram-dt-sweep.png)

*번호를 따라가세요. 파랑과 초록은 아주 작은 step으로 기준(reference)을 만드는 것입니다. 노랑은 step을 키우는 것(Raise dt)이고 빨강은 답이 달라지면(Answer moves?) 다시 줄이는 것입니다.*

<details><summary>The math (optional)</summary>

스프링 `K`에 달린 추 `m`은 `w = sqrt(K / m)`으로 흔들립니다. 옛 속도 방식은 step마다 에너지에 `1 + (w dt)^2`를 곱하고 여기서는 1.25입니다. 속도 먼저 방식은 `w dt < 2`일 때 안정합니다. 패드는 `w`가 100이라서 `dt`가 0.02초보다 작아야 합니다.

</details>

## 만들기

```python
# x 1, v 0, pull back -x, dt 0.5: "euler" -> (1.0, -0.5), anything else -> (0.75, -0.5)
def step(method, x, v, acc, dt):
    if method == "euler":
        return x + dt * v, v + dt * acc(x)      # old speed
    v = v + dt * acc(x)                         # speed first
    return x + dt * v, v

# 10 s with dt 0.01: "euler" -> 0.39, "semi" -> 0.0095
def pendulum_drift(method, dt, T=10.0, q0=1.0) -> float:
    q, w, e0, worst = q0, 0.0, pendulum_energy(q0, 0.0), 0.0
    for _ in range(round(T / dt)):
        q, w = step(method, q, w, lambda a: -K_GRAV / J * math.sin(a), dt)
        worst = max(worst, abs(pendulum_energy(q, w) - e0) / e0)
    return worst

# dropped from 0.1 m with dt 0.003: "euler" -> 0.274, "semi" -> 0.099
def rebound_height(method, dt, h0=H0, T=0.6) -> float:
    acc = lambda x: -G + K_CONTACT * max(-x, 0.0)       # the pad pushes only below x = 0
    x, v, hit, apex = h0, 0.0, False, 0.0
    for _ in range(round(T / dt)):
        x, v = step(method, x, v, acc, dt)
        if abs(x) > 1e6:
            return math.inf
        hit = hit or x < 0
        apex = max(apex, x) if hit and x > 0 else apex
    return apex
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/12-simulation-and-sim-to-real/02-timestep-and-solver -q
python3 phases/12-simulation-and-sim-to-real/02-timestep-and-solver/code/main.py
```

## 실제 도구로 보기

MuJoCo의 기본 integrator는 속도 먼저 갱신하는 방식입니다.

출처는 MuJoCo XML reference의 `option/timestep`과 `option/integrator`입니다(https://mujoco.readthedocs.io/en/stable/XMLreference.html, 2026년 11월 9일 확인).

## 결과물

`outputs/skill-timestep-sweep.md`는 시뮬레이션 결과가 `dt`에 따라 달라지지 않는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 옛 속도 방식에서 `w dt`가 0.1입니다. step 하나에 에너지가 얼마나 늘어날까요?
2. 어떤 패드의 `w`가 200입니다. 속도 먼저 방식은 step이 얼마보다 작아야 안정할까요?
3. `code/main.py`에서 `K_CONTACT, G, H0 = 1e4`를 `K_CONTACT, G, H0 = 4e4`로 바꾸세요. 패드가 네 배 단단해집니다. semi는 3 ms와 19 ms에서 얼마나 높이 튈까요?

<details><summary>정답</summary>

1. 1 + 0.1^2 = 1.01이므로 1%입니다.
2. 2 / 200 = 0.01초입니다.
3. 0.108 m와 7.757 m입니다. 이제 `w`가 200이고 19 ms는 한계인 10 ms를 훌쩍 넘습니다.

사이트 미션: 0.105 m이고 0.1에 가깝습니다. euler 열은 0.502 m로 다섯 배나 높습니다.

</details>
