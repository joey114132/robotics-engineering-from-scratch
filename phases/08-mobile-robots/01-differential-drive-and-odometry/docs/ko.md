# 차동 구동과 Odometry (Differential Drive and Odometry)

> 로봇이 출발점에 돌아왔다고 말하는데 사실은 아닌 이유와 그 원인을 알아봅니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

사각형으로 걷는데 모서리마다 [90도](https://mathworld.wolfram.com/RightAngle.html)보다 조금 덜 돈다고 해 보세요.
공책에는 매번 [90도](https://mathworld.wolfram.com/RightAngle.html)로 적으면 공책 속 사각형은 닫히는데 나는 출발점에 돌아오지 못해요.

바퀴 크기가 틀린 로봇도 똑같아요.
공책도 같은 틀린 값을 쓰니까 기록 속 경로는 닫혀요.

## 핵심 용어

- **Differential drive**: 두 바퀴를 서로 다른 속도로 돌려서 방향을 바꾸는 로봇입니다.
- **Odometry**: 바퀴가 돈 만큼을 더해서 얻는 위치 추정값입니다.
- **Wheel radius (`r`)**: 바퀴 중심에서 가장자리까지의 거리입니다.
- **Track width (`b`)**: 두 바퀴 사이의 거리입니다.

- **rad/s**: 초당 radian으로 나타낸 회전 속도입니다. 한 바퀴는 약 6.28 radian입니다.

## 문제

로봇이 사각형을 따라 달렸다고 상상해 보세요. 로봇의 기록은 출발점으로 돌아왔다고 하지만 줄자로 재면 18 cm입니다. 바퀴는 명령대로 돌았으므로 설정이 틀린 것입니다. 바퀴 반지름(wheel radius)과 track width입니다.

## 개념

바퀴의 반지름은 0.05 m이고 두 바퀴는 0.3 m 떨어져 있습니다. 왼쪽은 10 rad/s, 오른쪽은 14 rad/s로 돕니다.

```text
왼쪽:    0.05 x 10 = 0.5 m/s
오른쪽:  0.05 x 14 = 0.7 m/s

앞으로:  (0.5 + 0.7) / 2   = 0.6 m/s
회전:    (0.7 - 0.5) / 0.3 = 0.67 rad/s
```

그래서 로봇은 왼쪽으로 휩니다. 이것을 걸음마다 더하면 odometry가 됩니다.

![바퀴 속도에서 자세까지](../assets/diagram-wheels-to-pose.png)

*번호를 따라가세요. 파랑은 두 바퀴의 속도(Left and right wheel speed)입니다. 보라는 위의 계산을 하고 더해 가는 것이고 초록은 위치와 방향(Pose estimate)입니다.*

[![로버 둘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑은 두 바퀴가 같아서 곧게 갑니다. 초록은 오른쪽 바퀴가 더 빨라서 왼쪽으로 휩니다.*

이제 설정 하나가 틀렸다고 하겠습니다. 바퀴 간격이 프로그램이 아는 것보다 실제로 2% 더 넓습니다.

```text
실제 회전:  90 / 1.02 = 88.2도
모자란 각:  모서리마다 1.8도
```

한 변이 2 m인 사각형을 돌고 나면 로봇은 출발점에서 0.18 m 떨어져 있습니다. 로봇의 기록은 같은 틀린 숫자를 쓰므로 이것을 보여 주지 못합니다. 줄자로 재야만 알 수 있습니다.

![보이지 않는 어긋남](../assets/diagram-two-errors.png)

*노랑은 1% 틀린 설정(is 1% off)입니다. 빨강은 그 결과이고 실제 로봇은 출발점에서 0.089 m 떨어져 멈춥니다(Real robot ends 0.089 m from start).*

![odometry 어긋남](../assets/fig-odometry-drift.png)

*왼쪽의 회색 점선은 로봇이 믿는 길(odometry estimate)이고 주황은 실제로 간 길(real robot)입니다. 오른쪽은 오차가 클수록 틈이 커지는 모습입니다. 바퀴 간격(track width error, 파랑)과 반지름(wheel radius error, 주황)이 거의 같습니다.*

<details><summary>The math (optional)</summary>

앞으로 가는 속도는 `v = r (wr + wl) / 2`이고 회전 속도는 `w = r (wr - wl) / b`입니다. 휘는 원의 반지름은 `v / w`이고 여기서는 0.9 m입니다. 한 변이 `L`이고 회전각이 `a`이면 틈은 `L |1 + e^(ia) + e^(2ia) + e^(3ia)|`이고 90도일 때 0입니다.

</details>

## 만들기

```python
# wheels_to_twist(10, 14, 0.05, 0.3) -> (0.6, 0.67)       forward m/s, turn rad/s
def wheels_to_twist(wl, wr, r, b):
    return r * (wr + wl) / 2, r * (wr - wl) / b

# twist_to_wheels(0.6, 0, 0.05, 0.3) -> (12, 12)          the other way round
def twist_to_wheels(v, w, r, b):
    return (v - w * b / 2) / r, (v + w * b / 2) / r

# 100 steps of 0.01 s at 12 rad/s on both wheels -> ends at (0.6, 0), heading 0
def dead_reckon(wl, wr, dt, r, b, pose0=(0.0, 0.0, 0.0)):
    v, w = wheels_to_twist(np.asarray(wl, float), np.asarray(wr, float), r, b)
    dth = w * dt
    step = v * dt * np.sinc(dth / (2 * np.pi))      # straight distance across a small curve
    th = pose0[2] + np.cumsum(dth) - dth / 2        # heading in the middle of each step
    xy = np.array(pose0[:2]) + np.cumsum(np.stack([step * np.cos(th), step * np.sin(th)], 1), axis=0)
    return np.vstack([pose0, np.column_stack([xy, pose0[2] + np.cumsum(dth)])])

# how far from the start a closed loop ends with these r and b
def closure_error(wl, wr, dt, r, b):
    return float(np.linalg.norm(dead_reckon(wl, wr, dt, r, b)[-1, :2]))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/01-differential-drive-and-odometry -q
python3 phases/08-mobile-robots/01-differential-drive-and-odometry/code/main.py
```

## 실제 도구로 보기

ROS 2는 로봇 소프트웨어 도구 모음인데 바퀴 달린 로봇용 드라이버가 이미 들어 있습니다. 이 드라이버는 바퀴 간격과 크기를 값으로 받습니다. 간격이 틀리면 커브에서 제대로 움직이지 않습니다.

출처: control.ros.org, diff_drive_controller 사용자 문서(jazzy), 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-odometry-calibration-check.md`는 잰 틈에서 의심되는 설정을 찾아 주는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 이 로봇의 두 바퀴가 모두 12 rad/s로 돕니다. 얼마나 빨리 가고 얼마나 빨리 돌까요?
2. 다른 로봇은 바퀴 간격이 0.4 m입니다. 10과 14 rad/s이면 속도와 회전은 얼마일까요?
3. `code/main.py`에서 `R * 1.01`을 `R * 1.02`로 바꾸세요. radius 줄의 틈은 얼마가 될까요?

<details><summary>정답</summary>

1. 0.05 x 12 = 0.6 m/s이고 돌지 않습니다.
2. 속도는 그대로 0.6 m/s이고 회전은 0.2 / 0.4 = 0.5 rad/s입니다. 바퀴 간격은 회전만 바꿉니다.
3. 0.178 m이고 전에 나온 0.089 m의 두 배입니다.

사이트 미션: 0.177 m이고 역시 두 배쯤입니다. 오차가 두 배이면 틈도 두 배입니다.

</details>
