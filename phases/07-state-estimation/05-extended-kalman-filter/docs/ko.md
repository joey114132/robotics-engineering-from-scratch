# 확장 칼만 필터 (Extended Kalman Filter)

> 곡선으로 달리는 로봇이 위치를 추적하는 법과 잘못된 출발이 어떻게 확신에 찬 오류가 되는지 배웁니다.

**유형:** 만들기   **선수 지식:** 07/02 칼만 필터   **시간:** 약 15분

## 쉽게 말하면

로봇이 굽은 길을 달리면서 기둥이 얼마나 멀리 있는지 재요.

필터는 로봇이 어디 있는지 추적하는 프로그램이고 그 곡선의 짧은 한 토막이 곧은 것처럼 가정해요. 이 가정은 로봇이 실제로 있는 곳 근처에서만 맞아요. 멀어지면 필터는 여전히 거의 확실하다고 말하는데 실제 오차는 커져요.

## 핵심 용어

- **EKF**: extended Kalman filter로 로봇이 어디 있는지 추적하며 현재 추정값에서 직선 규칙을 쓰는 프로그램입니다.
- **Linearise**: 곡선을 한 점에서의 직선 근사로 바꾸는 일입니다.
- **Heading**: 로봇이 바라보는 방향입니다.
- **Jacobian (`F`, `H`)**: 기울기 표(matrix)입니다. 로봇의 위치와 방향이 조금 변할 때 필터의 예측이 얼마나 변하는지 알려 줍니다.
- **Landmark**: 로봇이 재는 위치를 아는 기둥입니다. 기둥 방향(bearing)의 차이는 -180°에서 180° 안으로 wrap해서 359°는 -1°로 봅니다.
- **NEES**: 필터의 불확실성이 실제 오차와 맞는지 보는 점수입니다. 정직한 필터는 추적하는 값의 개수만큼, 여기서는 약 3을 받습니다.

## 문제

로봇이 굽은 길을 달리면서 기둥 하나를 landmark로 삼아 자기 위치를 추적합니다. heading 추측이 틀린 채 출발하면 필터는 거의 확실하다고 말하면서 멀어집니다.

## 개념

로봇이 heading h로 1 m를 달립니다. 옆으로는 sin(h) m만큼 가고 이것은 곡선입니다. Kalman filter(레슨 45)는 직선만 쓸 수 있으므로 h = 0에서 곡선에 닿는 직선을 씁니다.

```text
참값: sin(h)      직선: h

heading 0.1 rad:  참 0.0998 m, 직선 0.1 m
                  괜찮음
heading 1 rad:    참 0.84 m, 직선 1 m
                  0.16 m 틀림
```

직선은 그린 점 근처에서만 맞습니다. EKF는 걸음마다 자기 추측에서 직선을 새로 그리므로 추측이 나쁘면 직선도 나쁩니다.

![EKF 한 주기](../assets/diagram-ekf-loop.png)

*파랑은 추측(Estimate)입니다. 보라는 추측에서 기울기를 새로 구하고(Jacobian F at estimate) 예측하는 것(Predict)입니다. 초록은 기둥으로 바로잡는 것(Correct with the landmark)입니다.*

![나쁜 선형화가 스스로를 키움](../assets/diagram-ekf-spiral.png)

*빨강은 틀린 heading(Heading off by a lot)이 추측을 더 나쁘게 만드는 것(Estimate gets worse)이고 되풀이됩니다(repeat). 노랑은 필터가 여전히 확신하는 것(P stays small, too sure)입니다.*

필터는 정직할까요? 실제 오차를 필터가 말하는 오차와 비교합니다.

```text
점수 = (실제 오차 / 말한 오차)^2

실제 0.2 m, 말한 0.2 m:  1 x 1 = 1, 정직함
실제 1 m,   말한 0.2 m:  5 x 5 = 25, 과신
```

이것이 NEES입니다. 정직한 필터는 추적하는 값 하나마다 평균 1을 받습니다. 여기서는 x, y, heading이므로 3입니다.

[![기둥 하나, 기둥 넷](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*회색은 진짜 로봇입니다. 파랑은 기둥 하나를 본 추측이고 초록은 기둥 넷을 본 추측입니다. 흰 고리는 불확실성이고 호박색 선은 지금 재고 있는 것(거리와 방향)입니다. 둘 다 틀린 heading으로 출발합니다. 파랑은 멀리 벗어납니다.*

![heading 오차에 따른 NEES](../assets/fig-ekf-run.png)

*왼쪽은 참값(truth, 회색), EKF(파랑), 바퀴만 쓴 것(dead reckoning, 주황 점선)입니다. 오른쪽에서 기둥이 하나(1 landmark, 주황)이면 점수가 치솟고 넷(4 landmarks, 파랑)이면 3 근처에 머뭅니다.*

<details><summary>The math (optional)</summary>

움직임은 `f(x, u)`이고 측정은 `h(x)`입니다. 추측에서 구한 두 기울기가 Jacobian `F`와 `H`입니다. 나머지는 Kalman filter와 같습니다. `P = F P F^T + Q`이고 `K = P H^T (H P H^T + R)^-1`입니다. 전체 점수는 `e^T P^-1 e`입니다.

</details>

## 만들기

```python
def wrap(a):                                        # 359 degrees -> -1 degree (in rad)
    return (a + np.pi) % (2 * np.pi) - np.pi

# robot (0, 0) facing 0, post at (4, 0) -> distance 4, direction 0
def h(x, lm):
    d = lm - x[:2]
    return np.array([np.hypot(*d), wrap(np.arctan2(d[1], d[0]) - x[2])])

# the same robot and post -> slopes [[-1, 0, 0], [0, -0.25, -1]]
def jac_h(x, lm):
    dx, dy = lm - x[:2]
    q = dx * dx + dy * dy
    r = np.sqrt(q)
    return np.array([[-dx / r, -dy / r, 0.0], [dy / q, -dx / q, -1.0]])

def predict(x, P, u, dt=DT):                        # move the guess, add doubt
    G = np.array([[dt * np.cos(x[2]), 0], [dt * np.sin(x[2]), 0], [0, dt]])
    F = jac_f(x, u, dt)                             # slopes at the guess
    return f(x, u, dt), F @ P @ F.T + G @ np.diag([SV**2, SW**2]) @ G.T

def update(x, P, z, lm, R=R):                       # correct with one post
    H = jac_h(x, lm)                                # slopes at the guess
    K = P @ H.T @ np.linalg.inv(H @ P @ H.T + R)
    y = z - h(x, lm)
    y[1] = wrap(y[1])
    I_KH = np.eye(3) - K @ H
    return x + K @ y, I_KH @ P @ I_KH.T + K @ R @ K.T
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/05-extended-kalman-filter -q
python3 phases/07-state-estimation/05-extended-kalman-filter/code/main.py
```

## 실제 도구로 보기

로봇 소프트웨어 패키지 `robot_localization`은 `ekf_node`를 제공합니다.

출처: robot_localization state estimation nodes, https://docs.ros.org/en/melodic/api/robot_localization/html/state_estimation_nodes.html (2026년 11월 9일 확인)과 패키지의 `CMakeLists.txt`에 있는 `ekf_node` 타깃, https://github.com/cra-ros-pkg/robot_localization (2026년 11월 10일 확인).

## 결과물

`outputs/skill-ekf-consistency-check.md`는 EKF가 자기를 지나치게 믿는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. heading이 0.3 rad이고 sin(0.3) = 0.296입니다. 1 m를 간 뒤 직선은 몇 m 틀릴까요?
2. 필터는 오차가 0.1 m라고 말하지만 실제로는 0.3 m입니다. 이 값 하나의 점수는 얼마일까요?
3. `code/main.py`에서 `+ G @`를 `+ 4 * G @`로 바꿔서 필터가 불확실성을 필요보다 많이 더하게 하세요. 기둥이 넷일 때 점수는 어디로 갈까요?

<details><summary>정답</summary>

1. 0.3 - 0.296 = 0.004 m이고 4 mm뿐입니다.
2. 3 x 3 = 9이고 과신입니다.
3. 3 아래로 갑니다. heading이 맞을 때 3.0에서 2.4가 됩니다. 이제 필터가 지나치게 겸손합니다.

사이트 미션: heading offset 0.6에서 기둥이 둘이면 3.0에 머물고 하나이면 25.2로 치솟습니다. 여기서는 기둥 하나만 더 있어도 충분합니다.

</details>
