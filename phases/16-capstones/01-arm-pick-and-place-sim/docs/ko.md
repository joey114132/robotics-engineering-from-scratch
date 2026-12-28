# 시뮬레이션 팔 Pick and Place

> 앞서 배운 네 가지를 합쳐 로봇 팔이 공을 옮기게 하고 하나가 빠지면 무엇이 깨지는지 봅니다.

**유형:** 만들기   **선수 지식:** 02/02 역기구학, 03/02 중력 보상, 09/01 궤적 프로파일   **시간:** 약 30분

## 쉽게 말하면

작업대 위 로봇 팔이 받침(A) 위의 공을 집어 올려 표시(B) 위에 내려놓아요. 중력이 팔을 아래로 당기기 때문에 팔은 가만히 있기만 해도 위로 받쳐 주는 힘이 계속 필요해요.

gravity feedforward는 그 힘을 미리 더해 줘요. 이것이 없으면 controller는 팔이 처진 뒤에야 되밀어서 공이 표시 옆에 떨어져요.

## 핵심 용어

- **Inverse kinematics (IK)**: 손이 정한 지점에 닿는 관절 각도를 찾는 일입니다.
- **PD loop**: 팔이 벗어난 만큼 밀고 움직이는 속도만큼 브레이크를 거는 controller(모터를 움직이는 프로그램)입니다.
- **Feedforward**: 오차가 나타난 뒤가 아니라 팔이 움직이기 전에 미리 계산해 두는 힘입니다.
- **Sag**: 중력 때문에 팔이 계획한 자세보다 아래로 꾸준히 처지는 것입니다.
- **Waypoint**: A 위에 떠 있는 자세처럼 경로가 꼭 지나가야 하는 자세입니다.
- **Energy check**: 팔 모델을 시험하는 방법입니다. 모터가 밀지 않고 마찰도 없으면 올바른 모델은 매번 비슷한 높이까지 흔들립니다.

## 문제

앞의 레슨은 모두 자기 테스트를 통과했는데 팔은 공을 표시에서 2 cm 벗어난 곳에 놓습니다. 빗나감은 어디서 올까요?

## 개념

표시 B에서 중력은 어깨를 6.11 Nm로 아래로 돌립니다. feedforward가 없으면 controller의 스프링만 팔을 받칩니다. 스프링은 휘어야만 밉니다. 스프링의 세기 `kp`는 1 rad마다 150 Nm입니다.

```text
어깨의 처짐             6.11 / 150  = 0.04 rad
손은 0.5 m 떨어져 있음  0.04 x 0.5  = 0.02 m
B에서 허용되는 오차                   0.005 m
```

그래서 고장 난 부품이 하나도 없는데 공이 2 cm 벗어납니다. feedforward는 6.11 Nm를 처음부터 더해 주므로 스프링이 받칠 것이 남지 않습니다.

![IK, 경로, controller, 팔로 이어진 pick and place 사슬](../assets/diagram-pick-place-system.png)

*번호를 따라가세요. 파랑은 할 일(Ball at A, marker at B)이고 보라는 프로그램이 계산하는 것(Joint angles, Smooth path, PD + gravity ff)입니다. 노랑은 팔(Bench arm)이고 초록은 검사(Tip within 5 mm)입니다.*

![깨진 체인](../assets/diagram-pick-place-broken.png)

*번호를 따라가세요. 회색은 feedforward를 뺀 것(removed)이고 보라는 스프링이 가라앉는 것(Spring sinks)입니다. 빨강은 잘못되는 것들이고 끝은 검사 실패(FAILS)입니다.*

[![팔 둘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*옅은 공이 표시입니다. 파란 팔은 feedforward가 꺼지고 처집니다. 초록 팔은 켜져 있습니다. 처짐은 6배로 크게 그렸습니다.*

![끝점이 계획을 따라가 marker 위에서 끝나는 그래프](../assets/fig-pick-place-result.png)

*feedforward가 있을 때입니다. 왼쪽은 A(pick, 네모)에서 B(place, 별)까지 손이 간 길(tip path)입니다. 오른쪽에서 손은 움직이는 동안 늦다가 0 mm로 끝납니다.*

![feedforward가 없으면 끝점이 계획에서 처지는 그래프](../assets/fig-pick-place-sag.png)

*주황은 feedforward가 없을 때(without)이고 출발한 뒤로 5 mm 한계(점선) 아래로 내려오지 못합니다. 파랑은 있을 때(with)입니다.*

<details><summary>The math (optional)</summary>

팔은 `M(q) a + C(q, v) + g(q) = tau`를 따릅니다. 멈춰 있을 때 `tau = kp * error`이므로 `error = g(q) / kp`입니다. 두 자세 사이의 경로는 quintic이고 멈춘 채 시작해서 멈춘 채 끝나는 곡선입니다.

</details>

## 만들기

```python
# hand at B, (0.15, 0.50) -> joint angles (0.42, 1.72) rad
def ik(p):
    x, y = p
    c2 = (x * x + y * y - L[0] ** 2 - L[1] ** 2) / (2 * L[0] * L[1])
    if abs(c2) > 1:
        raise ValueError(f"unreachable: {p}")
    s2 = np.sqrt(1 - c2 * c2)
    return np.array([np.arctan2(y, x) - np.arctan2(L[1] * s2, L[0] + L[1] * c2), np.arctan2(s2, c2)])

# at B -> 6.11 Nm at the shoulder, -1.06 at the elbow
def gravity(q):
    t2 = P["m2"] * P["lc2"] * G * np.cos(q[0] + q[1])
    return np.array([(P["m1"] * P["lc1"] + P["m2"] * P["l1"]) * G * np.cos(q[0]) + t2, t2])

# in run(), every millisecond: feedforward + spring + brake. ff 1.0 -> 0.00 mm off, ff 0.0 -> 20.24 mm
q, v = step(q, v, ff * gravity(qd) + kp * (qd - q) + kd * (vd - v))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/16-capstones/01-arm-pick-and-place-sim -q
python3 phases/16-capstones/01-arm-pick-and-place-sim/code/main.py
```

## 실제 도구로 보기

MuJoCo 같은 시뮬레이터가 팔의 움직임을 대신 계산해 줍니다.

출처: [MuJoCo mjData 레퍼런스](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html), 2026년 11월 9일 확인.

## 결과물

`outputs/skill-pick-place-miss-triage.md`는 B에서 빗나간 원인을 단계별로 좁히는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. feedforward가 없을 때 `kp` 150이면 공이 2 cm 벗어납니다. 300으로 올리면 얼마나 벗어날까요?
2. 2 cm를 5 mm로 줄이려면 `kp`가 얼마여야 할까요?
3. `code/main.py`에서 `1e-3, 150.0`을 `1e-3, 600.0`으로 바꾸세요. 이제 `ff=0.0` 줄이 통과할까요? 그래도 좋은 해결이 아닌 까닭은 무엇일까요?

<details><summary>정답</summary>

1. 절반인 약 1 cm입니다. `run()`은 9.95 mm를 냅니다.
2. 네 배 뻣뻣한 600입니다.
3. 4.93 mm로 겨우 통과합니다. 하지만 팔은 여전히 처지고 실제 팔에서는 스프링이 아주 뻣뻣하면 떨립니다.

사이트 미션: 0.9는 2.03 mm로 통과하고 0.5는 10.14 mm로 실패합니다.

</details>
