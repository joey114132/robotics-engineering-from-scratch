# 칼만 필터 (Kalman Filter)

> 잡음 낀 센서와 움직임 예측을 섞어 더 안정적인 추정값을 만드는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 07/01 Bayes Filter   **시간:** 약 15분

## 쉽게 말하면

자동차의 위치 센서는 보고할 때마다 몇 미터씩 틀려요. 자동차의 속도도 대충 알아요.

센서 값이 심하게 흔들리면 추정값을 센서 값 쪽으로 조금만 옮기고 예측이 더 불확실하면 많이 옮겨요.

## 핵심 용어

- **State (`x`)**: 필터가 추적하는 숫자들입니다. 여기서는 위치와 속도입니다.
- **Covariance (`P`)**: 추정이 얼마나 불확실한지입니다. 숫자 하나라면 퍼짐을 제곱한 값입니다. 측정이 들어오면 줄어듭니다. 줄어드는 양은 읽은 숫자가 아니라 noise 크기가 정합니다.
- **Kalman gain (`K`)**: 새 센서 값 쪽으로 추정이 얼마나 움직일지입니다. 0이면 무시하고 1이면 전부 믿습니다.
- **Process noise (`Q`)**: 실제 움직임이 필터가 예측에 쓰는 규칙과 다를 수 있어서 한 단계마다 더하는 불확실성입니다.
- **Measurement noise (`R`)**: 센서가 얼마나 들쭉날쭉한지로, 센서 오차의 퍼짐을 제곱한 값입니다.
- **Innovation**: 놀라움입니다. 센서 값에서 필터가 기대한 값을 뺀 것입니다.

## 문제

로봇의 위치 센서는 읽을 때마다 약 2 m 틀려서 그래프에서 로봇이 떨립니다. 평균을 내면 떨림은 사라지지만 모든 회전이 늦게 나타납니다.

## 개념

자동차가 0 m에 있다고 추측하고 불확실성은 4(퍼짐 2 m의 제곱)입니다. 센서는 3 m라고 합니다. 추측을 얼마나 옮겨야 할까요?

```text
gain = 불확실성 / (불확실성 + 센서 노이즈)

좋은 센서, 노이즈 4 (2 m의 제곱):
  gain = 4 / (4 + 4) = 0.5
  새 추측 = 0 + 0.5 x 3 = 1.5 m
  새 불확실성 = (1 - 0.5) x 4 = 2

나쁜 센서, 노이즈 36 (6 m의 제곱):
  gain = 4 / (4 + 36) = 0.1
  새 추측 = 0 + 0.1 x 3 = 0.3 m
  새 불확실성 = (1 - 0.1) x 4 = 3.6
```

어느 쪽이든 불확실성이 줄어듭니다. 그다음 자동차가 계속 달리면 필터는 다음 자리를 예측하고 불확실성을 조금 더한 뒤 처음부터 다시 합니다.

![Kalman 한 주기](../assets/diagram-kalman-loop.png)

*파랑은 지난 추측(Last estimate)입니다. 보라는 예측(Predict)이고 불확실성이 커집니다(P grows by Q). 노랑은 센서 값(Position reading)이고 초록은 gain으로 바로잡는 것(Correct with gain K)입니다.*

[![같은 센서 값, 두 도로](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 핀은 두 도로에 똑같이 들어온 센서 값 3 m입니다. 파란 쪽은 나쁜 센서라서 추측이 거의 움직이지 않습니다. 초록 쪽은 좋은 센서라서 절반을 움직입니다. 길 위의 띠는 불확실성입니다.*

![gain은 신뢰 다이얼](../assets/diagram-kalman-trust.png)

*위는 노이즈가 큰 센서(Noisy sensor, 빨강)이고 gain이 0에 가깝습니다(K near 0). 아래는 확실하지 않은 모델(Unsure model, 파랑)이고 gain이 1에 가깝습니다(K near 1).*

![추정과 측정 오차](../assets/fig-kalman-band.png)

*왼쪽은 센서 값(measurement, 주황)과 추측(estimate, 파랑)과 참값(truth, 점선)입니다. 옅은 파란 띠는 불확실성입니다. 오른쪽은 센서의 오차 2 m(주황)와 필터의 실제 오차 약 1 m(파란 점)입니다. 필터가 스스로 말하는 오차(점선)도 똑같아서 정직합니다(consistent).*

<details><summary>The math (optional)</summary>

상태 `x`는 `[위치, 속도]`입니다. 예측은 `x = F x`와 `P = F P F^T + Q`입니다. 바로잡기는 `K = P H^T (H P H^T + R)^-1`, `x = x + K (z - H x)`, `P = (I - K H) P`입니다. 필터가 정직하면 오차의 95%가 퍼짐의 두 배 안에 듭니다.

</details>

## 만들기

```python
# model() -> how x moves (F), what the sensor sees (H), and the two noises (Q, R = [[4]])
def model(dt=DT, sa=SA, r=R_STD):
    F = np.array([[1.0, dt], [0.0, 1.0]])           # new position = position + speed x dt
    G = np.array([[dt**2 / 2], [dt]])
    return F, np.array([[1.0, 0.0]]), sa**2 * G @ G.T, np.array([[r**2]])

# position only: gain([[4]], [[1]], [[4]]) -> [[0.5]]      gain([[4]], [[1]], [[36]]) -> [[0.1]]
def gain(P, H, R):
    return P @ H.T @ np.linalg.inv(H @ P @ H.T + R)

# readings -> the guesses and the doubt after each reading
def kalman(zs, **kw):
    F, H, Q, R = model(**kw)
    x, P = np.tile(X0[:, None], (1, zs.shape[1])), P0
    xs, Ps = [], []
    for k, z in enumerate(zs):
        if k:
            x, P = F @ x, F @ P @ F.T + Q           # predict: move the guess, add doubt
        K = gain(P, H, R)
        x = x + K @ (z[None, :] - H @ x)            # correct: guess + K x surprise
        P = (np.eye(2) - K @ H) @ P                 # less doubt after a reading
        xs.append(x)
        Ps.append(P)
    return np.array(xs), np.array(Ps)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/02-kalman-filter -q
python3 phases/07-state-estimation/02-kalman-filter/code/main.py
```

## 실제 도구로 보기

로봇 소프트웨어 패키지 `robot_localization`은 확장 Kalman filter인 `ekf_localization_node`를 제공합니다.

출처: robot_localization state estimation nodes, https://docs.ros.org/en/melodic/api/robot_localization/html/state_estimation_nodes.html (2026년 11월 9일 확인).

## 결과물

`outputs/skill-kalman-filter-check.md`는 필터의 `Q`, `R`, `P`에 실수가 있는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 추측은 10 m이고 불확실성은 9입니다. 노이즈가 1인 센서가 12 m라고 합니다. gain과 새 추측과 새 불확실성은 얼마일까요?
2. 개념의 좋은 센서(노이즈 4)로 바로잡으면 불확실성이 2입니다. 그 뒤 계속 달려서 불확실성이 2 늘었습니다. 다음 센서 값에서 gain은 얼마일까요?
3. `code/main.py`에서 `kalman(zs)`를 `kalman(zs, r=0.2)`로 바꿔서 필터가 센서를 너무 믿게 하세요. 필터는 여전히 정직할까요?

<details><summary>정답</summary>

1. 9 / 10 = 0.9이고 10 + 0.9 x 2 = 11.8 m이고 0.1 x 9 = 0.9입니다.
2. 불확실성이 2 + 2 = 4이므로 gain은 다시 4 / 8 = 0.5입니다.
3. 아닙니다. 오차가 0.16 m라고 말하지만 실제 오차는 1.47 m입니다.

사이트 미션: rmse가 1.05에서 1.37 m로 나빠지고 필터가 말하는 오차 2.45 m는 너무 큽니다. 필터가 지나치게 겸손합니다.

</details>
