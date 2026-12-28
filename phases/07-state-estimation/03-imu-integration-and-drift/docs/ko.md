# IMU 적분과 Drift

> 작은 센서 오차를 계속 더하는 로봇이 가만히 서 있는데도 굴러간다고 믿는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

로봇이 가만히 있는데 gyro가 있지도 않은 작은 회전을 읽어요. 그 값을 더해 가면 로봇은 자기가 기울고 있다고 생각해요.

가속도계는 중력도 느껴서 로봇은 자기 기울기로 중력을 빼요. 기울기가 틀리면 옆으로 미는 가짜 힘이 남아요. 그것을 두 번 더하면 로봇은 자기가 굴러가고 있다고 생각해요.

## 핵심 용어

- **Gyro**: 얼마나 빨리 도는지를 재는 센서입니다.
- **Accelerometer**: 미는 힘(가속도)을 재는 센서입니다. 중력도 느낍니다.
- **IMU**: gyro와 가속도계로 이루어진 움직임 센서입니다.
- **Bias**: 늘 붙어 있는 작고 일정한 오차입니다.
- **Integrate**: 읽은 값을 시간이 흐르는 동안 더하는 일입니다. 회전 속도는 각도로, 가속도는 속도로 바뀝니다.
- **Drift**: 편향된 값을 적분해서 서서히 커지는 오차입니다.

## 문제

로봇이 가만히 서 있는데 추정값은 돌았고 멀어졌다고 말합니다. 센서에 작고 일정한 오차가 있고 로봇이 그것을 진짜인 것처럼 더하기 때문입니다.

## 개념

로봇이 10초 동안 가만히 서 있습니다. 두 센서는 각각 조금씩 크게 읽습니다.

```text
gyro, 0.01 rad/s 크게 읽음:
  기울기 오차 = 0.01 x 10 = 0.1 rad

가속도계, 0.05 m/s^2 크게 읽음:
  속도 오차 = 0.05 x 10 = 0.5 m/s
  평균 속도 = 0.25 m/s
  위치 오차 = 0.25 x 10 = 2.5 m
```

gyro의 오차는 한 번 더해서 곧은 선으로 커집니다. 가속도계의 오차는 두 번 더하므로 시간이 두 배이면 오차가 네 배입니다.

![Drift 차수](../assets/diagram-drift-orders.png)

*노랑은 작고 일정한 오차(bias)입니다. 보라는 한 번(Add up once)과 두 번(Add up twice) 더하는 것이고 빨강은 그 결과입니다.*

![잡음 있는 실행](../assets/fig-imu-drift.png)

*가는 선 하나가 무작위 잡음까지 넣은 실행 한 번입니다. 왼쪽은 기울기 오차(angle error, 주황)이고 오른쪽은 위치 오차(position error, 파랑)입니다. 점선은 위의 계산입니다.*

더 나쁜 일은 둘이 섞이는 것입니다. 로봇은 틀린 기울기로 중력을 뺍니다.

```text
기울기 오차 0.1 rad
남는 중력: 9.81 x 0.1 = 0.98 m/s^2
```

옆으로 미는 가짜 힘이 가속도계 자신의 오차보다 20배쯤 큽니다.

![중력 누수](../assets/diagram-gravity-leak.png)

*번호를 따라가세요. 노랑은 gyro의 오차입니다. 보라는 틀린 기울기(Tilt guess off)와 거기서 나온 가짜 미는 힘(Fake push)입니다. 빨강은 가장 빨리 커지는 위치 오차(Position)입니다.*

[![가만히 있는데 미끄러지는 로봇](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록은 가만히 서 있는 진짜 로봇이고 호박색은 로봇이 자기가 있다고 믿는 곳입니다. 빨간 화살표는 가짜 미는 힘입니다. 기울기는 과장해서 그렸습니다.*

![빠른 곡선이 느린 곡선을 앞지름](../assets/fig-gravity-leak.png)

*파랑은 가속도계의 오차만 있을 때(accel bias)이고 주황은 gyro의 오차가 중력을 거쳐 온 것(gyro bias)입니다. 오른쪽은 같은 내용을 눈금을 늘려 그린 것이고 약 1.5초에 두 선이 만납니다.*

<details><summary>The math (optional)</summary>

gyro bias `b`는 기울기 오차 `b t`를 만듭니다. 가속도계 bias `a`는 `a t^2 / 2`를 만듭니다. 새어 든 중력 `g sin(b t)`는 약 `g b t`이고 두 번 더하면 `g b t^3 / 6`입니다. 10초 뒤에는 16.4 m입니다. 무작위 잡음은 더 천천히 커집니다. 값 `n`개를 더하면 오차 하나의 `sqrt(n)`배입니다.

</details>

## 만들기

```python
# still robot, bias 0.01, no noise, 1000 steps of 0.01 s -> the angle ends at 0.1 rad
def gyro_angle(omega_true, bias, sigma, dt, rng, runs=1):
    omega_true = np.asarray(omega_true, float)[:, None]
    meas = omega_true + bias + sigma * rng.standard_normal((len(omega_true), runs))
    return np.cumsum(meas, axis=0) * dt                     # add up once

# still robot, bias 0.05, no noise, 10 s -> speed 0.5 m/s, position 2.5 m
def accel_position(a_true, bias, sigma, dt, rng, runs=1):
    a_true = np.asarray(a_true, float)[:, None]
    v = np.cumsum(a_true + bias + sigma * rng.standard_normal((len(a_true), runs)), axis=0) * dt
    return v, np.cumsum(v, axis=0) * dt                     # add up twice

# leaked_position(0.01, 1000, 0.01) -> ends at 16.4 m
def leaked_position(bias_g, steps, dt):
    t = dt * np.arange(1, steps + 1)
    fake_a = G * np.sin(bias_g * t)                         # the wrong tilt lets gravity in
    return np.cumsum(np.cumsum(fake_a) * dt) * dt
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/03-imu-integration-and-drift -q
python3 phases/07-state-estimation/03-imu-integration-and-drift/code/main.py
```

## 실제 도구로 보기

IMU 데이터용 로봇 소프트웨어 패키지 `imu_tools`의 `imu_filter_madgwick`은 gyro와 가속도계 값을 합칩니다.

출처: imu_tools README, https://github.com/CCNYRoboticsLab/imu_tools (2026년 11월 9일 확인).

## 결과물

`outputs/skill-imu-drift-check.md`는 IMU만으로 낸 추정이 얼마나 오래 쓸 만한지 계산하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. gyro가 0.002 rad/s 크게 읽습니다. 60초 뒤 기울기 오차는 얼마일까요?
2. 가속도계가 0.1 m/s^2 크게 읽습니다. 위치는 4초 뒤와 8초 뒤에 각각 몇 m 틀릴까요?
3. `code/main.py`에서 `dt, n = 0.01, 1000`을 `dt, n = 0.01, 2000`으로 바꿔서 20초를 돌리세요. 오차는 각각 몇 배가 될까요?

<details><summary>정답</summary>

1. 0.002 x 60 = 0.12 rad입니다.
2. 속도가 0.4 m/s가 되고 평균은 0.2이므로 0.2 x 4 = 0.8 m입니다. 8초 뒤에는 평균 속도가 0.4 m/s이므로 0.4 x 8 = 3.2 m이고 네 배입니다.
3. 각도는 두 배인 0.2 rad가 됩니다. 위치는 2.5에서 10 m로 4배, 새어 든 중력은 16.4에서 131 m로 8배가 됩니다.

사이트 미션: 0.02 x 10 = 0.2 rad이고 두 배입니다.

</details>
