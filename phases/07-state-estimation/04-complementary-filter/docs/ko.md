# 상보 필터 (Complementary Filter)

> 매끄럽지만 틀어지는 센서와 떨리지만 평균은 맞는 센서를 합쳐 기울기를 추적하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 07/03 IMU 적분과 Drift   **시간:** 약 15분

## 쉽게 말하면

평평한 판에 기울기 센서가 붙어 있어요. gyro 값을 더해 가면 빠른 기울기는 매끄럽게 따라가지만 서서히 틀어져요. 가속도계는 중력으로 기울기를 바로 알려 주지만 떨려요.

complementary filter는 빠른 변화는 gyro에서 가져오고 느린 평균은 가속도계에서 가져와요.

## 핵심 용어

- **Gyro**: 회전 속도를 잽니다. 값을 더하면 매끄럽지만 틀어지는 각도가 나옵니다.
- **Accelerometer**: 중력을 느껴서 기울기를 바로 알려 주지만 떨립니다.
- **Time constant (`tau`)**: 가속도계가 넘겨받기 전까지 gyro를 믿는 시간입니다.
- **Crossover**: 변화의 빠르기를 초당 진동 수(Hz)로 나타냈을 때 gyro와 가속도계의 비중이 같아지는 지점입니다.
- **Bias**: 작고 일정한 센서 오차입니다.

## 문제

로봇이 똑바로 균형을 잡아야 합니다. 가속도계만 쓴 기울기는 떨려서 균형 제어 코드가 흔들립니다. 적분한 gyro는 매끄럽지만 서서히 어긋나서 똑바로 서 있는데도 기울었다고 생각하게 됩니다.

## 개념

지난 기울기는 0.10 rad이고 0.01초가 지났습니다. gyro는 0.5 rad/s라고 하고 가속도계는 기울기가 0.20이라고 합니다. `tau`가 0.4초라면 이렇게 섞습니다.

```text
gyro의 몫 = 0.4 / (0.4 + 0.01) = 0.976
가속도계의 몫 = 1 - 0.976 = 0.024

gyro 쪽 = 0.10 + 0.5 x 0.01 = 0.105
새 기울기 = 0.976 x 0.105 + 0.024 x 0.20
          = 0.107
```

한 걸음에서는 거의 gyro를 따릅니다. 가속도계가 조금씩 당기는 힘은 여러 걸음 동안 쌓여서 어긋남을 막습니다.

![센서 두 개](../assets/diagram-comp-split.png)

*노랑은 두 센서입니다. 보라는 gyro의 빠른 변화(High-pass: fast changes)와 가속도계의 느린 평균(Low-pass: slow average)입니다. 초록은 합친 기울기(Tilt estimate)입니다.*

gyro를 얼마나 오래 믿어야 할까요? gyro의 일정한 오차가 0.01 rad/s, 가속도계의 떨림이 0.05 rad, 한 걸음이 0.01초라고 하겠습니다. gyro 오차는 기울어짐을 남기고 떨림은 흔들림을 남깁니다(단위 rad).

```text
tau       기울어짐  흔들림
0.05초    0.0005    0.015
0.4초     0.004     0.0056
2초       0.02      0.0025
```

가운데가 가장 좋습니다.

![tau 튜닝](../assets/diagram-comp-tau.png)

*빨강에서 tau가 작으면 판이 흔들리고(Board shakes) 크면 기울어집니다(Board leans). 초록은 그 사이이고 거의 수평입니다(Board nearly level).*

[![필터 세 개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*왼쪽 파랑은 `tau`가 너무 작아서 흔들리고 오른쪽 파랑은 너무 커서 기울어집니다. 초록은 가장 좋은 값입니다. 오차는 과장해서 그렸습니다.*

![tau에 따른 오차](../assets/fig-tau-tradeoff.png)

*파랑은 계산한 오차이고 0.40초(best tau, 초록)에서 가장 작습니다. 주황 점은 시뮬레이션(simulation)입니다.*

![추정과 crossover](../assets/fig-tilt-estimates.png)

*왼쪽은 가속도계만(accelerometer only, 주황), gyro만(gyro only, 파랑), 둘을 합친 것(complementary, 초록), 참값(truth, 점선)입니다. 오른쪽은 느린 변화와 빠른 변화에서 각 센서의 몫이고 0.40 Hz에서 만납니다(crossover).*

<details><summary>The math (optional)</summary>

한 걸음은 `theta = a (theta + gyro dt) + (1 - a) acc`이고 `a = tau / (tau + dt)`입니다. 두 몫의 합은 늘 1이므로 진짜 기울기는 그대로 지나갑니다. 두 몫은 `1 / (2 pi tau)` Hz에서 같습니다. 기울어짐은 `tau b`입니다. bias가 `b`이고 떨림이 `s`이면 가장 좋은 값은 `tau^3 = s^2 dt / (4 b^2)`입니다.

</details>

## 만들기

```python
# alpha(0.4, 0.01) -> 0.976       the gyro's share. The accelerometer gets the rest, 0.024
def alpha(tau, dt):
    return tau / (tau + dt)

# last tilt 0.10, gyro 0.5 rad/s, accelerometer 0.20, tau 0.4 -> 0.107
def complementary(gyro, acc, dt, tau, theta0=0.0):
    a, theta, out = alpha(tau, dt), np.full(gyro.shape[1], theta0, float), []
    for g, z in zip(gyro, acc):
        theta = a * (theta + g * dt) + (1 - a) * z
        out.append(theta)
    return np.array(out)

# lean and shake together: predicted_rmse(0.4, 0.01, 0.01, 0.05) -> 0.0068 rad
def predicted_rmse(tau, dt, bias, sig_a):
    a = alpha(tau, dt)
    return np.sqrt((tau * bias) ** 2 + sig_a**2 * (1 - a) / (1 + a))

# best_tau(0.01, 0.01, 0.05) -> 0.40 s
def best_tau(dt, bias, sig_a):
    return (sig_a**2 * dt / (4 * bias**2)) ** (1 / 3)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/04-complementary-filter -q
python3 phases/07-state-estimation/04-complementary-filter/code/main.py
```

## 실제 도구로 보기

IMU 데이터용 로봇 소프트웨어 패키지 `imu_tools`의 `imu_complementary_filter`는 gyro와 가속도계 값을 합치고 원하면 자기 센서 값도 더합니다.

출처: imu_tools README, https://raw.githubusercontent.com/CCNYRoboticsLab/imu_tools/humble/README.md (2026년 11월 9일 확인).

## 결과물

`outputs/skill-complementary-filter-check.md`는 time constant가 잰 bias와 잡음에 맞는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. `tau`가 0.09초이고 한 걸음이 0.01초입니다. gyro의 몫은 얼마일까요?
2. gyro의 일정한 오차가 0.02 rad/s이고 `tau`가 0.5초입니다. 기울어짐은 얼마일까요? `tau`를 절반으로 줄이면 어떨까요?
3. 아래 명령은 떨림이 `0.05` rad일 때 가장 좋은 `tau`를 출력합니다. `0.1`로 바꿔 보세요.

```bash
(cd phases/07-state-estimation/04-complementary-filter/code && python3 -c "from main import *; print(round(best_tau(0.01, 0.01, 0.05), 2))")
```

<details><summary>정답</summary>

1. 0.09 / 0.10 = 0.9입니다.
2. 0.5 x 0.02 = 0.01 rad이고 절반이면 0.005입니다. 대신 판이 더 흔들립니다.
3. 0.4에서 0.63초로 늘어납니다. 더 떨리는 가속도계는 덜 믿어야 합니다.

사이트 미션: 아닙니다. 떨림이 더 많이 새어 들어서 오차가 0.0068에서 0.0151 rad로 커집니다.

</details>
