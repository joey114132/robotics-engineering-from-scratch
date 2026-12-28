# 궤적 프로파일 (Trajectory Profiles)

> 매끄러워 보이는 움직임인데도 로봇 팔이 출발할 때 덜컥하는 이유와 더 부드럽게 계획하는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

탁상 로봇 팔이 한 자세에서 다른 자세로 움직이다가 멈춰요. 모터는 속도를 바꾸려고 팔을 밀어요. 속도가 빨리 바뀌어야 할수록 더 세게 밀어요. 이 속도의 변화율이 가속도(acceleration)예요.

가속도가 한순간에 큰 값으로 뛰면 모터가 미는 힘도 같이 뛰어서 팔이 덜컥해요. quintic 프로파일은 가속도가 없는 상태에서 시작해서 가속도가 없는 상태로 끝나요. 그래서 가속에 필요한 힘이 서서히 커져요.

## 핵심 용어

- **Trajectory profile**: 두 자세 사이에서 관절의 위치가 시간에 따라 어떻게 바뀔지 정한 계획입니다.
- **Acceleration**: 속도가 얼마나 빨리 바뀌는지입니다. 관절의 속도를 바꾸려면 모터가 추가로 힘을 내야 합니다.
- **Jerk**: 가속도가 얼마나 빨리 바뀌는지입니다. 가속도가 뛰면 jerk가 뾰족해집니다.
- **Quintic**: 양 끝의 위치, 속도, 가속도가 모두 정해진 가장 간단한 곡선입니다.
- **Torque**: 모터가 관절에 가하는 회전력입니다.
- **Control tick**: 모터를 움직이는 프로그램이 한 번 계산하는 간격입니다. 여기서는 0.002초입니다.

## 문제

로봇 팔이 부드러워 보이는 곡선을 따라 두 자세 사이를 움직인다고 상상해 보세요. 목표에 정지 상태로 도착하는데도 출발할 때 덜컥합니다.

## 개념

관절이 2 s 동안 1 rad를 돌아야 합니다. 가장 간단한 계획은 0.5 s 동안 빨라지고 일정하게 가다가 0.5 s 동안 느려집니다.

```text
일정한 속도:  1 / (2 - 0.5) = 0.6667 rad/s
가속도:       0.6667 / 0.5  = 1.333 rad/s^2
```

출발하기 전에는 가속도가 0이었습니다. 프로그램이 한 번 계산하는 0.002 s 뒤에는 1.33입니다. 이렇게 뛰는 것이 덜컥하는 충격입니다.

```text
trapezoid의 jerk:  1.333 / 0.002 = 667
quintic의 jerk:    60 x 1 / 2^3 = 7.5
```

Quintic은 가속도를 천천히 키웁니다.

![한 번의 팔 움직임을 cubic, quintic, trapezoid로 계획한 세 가지](../assets/diagram-profile-choice.png)

*파랑은 세 가지 계획입니다. 빨강은 가속도가 뛰는 것(jumps at the ends, steps four times)이고 초록은 가속도가 0에서 시작해 0으로 끝나는 것(starts and ends at 0)입니다.*

![정지에서 정지까지 cubic, quintic, trapezoid 프로파일 비교](../assets/fig-profiles.png)

*주황은 cubic, 초록은 quintic, 회색 점선은 trapezoid입니다. 왼쪽부터 위치(position), 속도(velocity), 가속도(acceleration)입니다. 가속도가 0에서 시작하는 것은 초록뿐입니다.*

[![팔 두 개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*빨간 화살표는 가속도입니다. 파란 팔은 trapezoid라서 화살표가 갑자기 나타나고 사라집니다. 초록 팔은 quintic이라서 서서히 자라고 줄어듭니다.*

![jerk의 연쇄](../assets/diagram-jerk-chain.png)

*빨강과 노랑은 cubic의 가속도가 뛰어서(steps) 모터 힘이 뛰고 팔이 덜컥하는(Arm knocks) 과정입니다. 초록은 뛰지 않는 quintic입니다.*

![샘플 주기에 따른 세 프로파일의 최대 jerk](../assets/fig-jerk-vs-dt.png)

*가로축은 계산 간격(sample period)입니다. 간격이 짧은 왼쪽으로 갈수록 뛰는 계획의 jerk가 커집니다. 초록 quintic은 그대로입니다.*

<details><summary>The math (optional)</summary>

`s = t / T`이고 거리가 `d`일 때 quintic은 `q0 + d (10 s^3 - 15 s^4 + 6 s^5)`입니다. 숫자 여섯 개로 양 끝의 위치, 속도, 가속도를 정합니다. Cubic은 숫자가 네 개뿐이라 가속도를 정하지 못합니다. Quintic의 최대 jerk는 `60 d / T^3`입니다.

</details>

## 만들기

```python
# 0 to 1 rad in 2 s -> 0, 0, 0, 1.25, -0.9375, 0.1875
def quintic(q0, qf, T):
    d = qf - q0
    return np.array([q0, 0.0, 0.0, 10 * d / T**3, -15 * d / T**4, 6 * d / T**5])

# trapezoid(0, 1, 2, 0.5)(0.25) -> position 0.04, speed 0.33, acceleration 1.33
def trapezoid(q0, qf, T, ta):
    d = qf - q0
    vm = d / (T - ta)       # cruising speed
    a = vm / ta             # acceleration while speeding up

    def f(t):
        t = np.asarray(t, float)
        up, down = t < ta, t > T - ta
        acc = np.where(up, a, np.where(down, -a, 0.0))
        vel = np.where(up, a * t, np.where(down, a * (T - t), vm))
        pos = np.where(up, q0 + 0.5 * a * t**2, np.where(down, qf - 0.5 * a * (T - t) ** 2, q0 + vm * (t - ta / 2)))
        return pos, vel, acc

    return f

# a cubic starts at once with 1.5: checked every 0.002 s -> 750
def peak_jerk(acc, dt):
    return float(np.abs(np.diff(np.concatenate([[0.0], acc, [0.0]]))).max() / dt)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/09-motion-planning/01-trajectory-profiles -q
python3 phases/09-motion-planning/01-trajectory-profiles/code/main.py
```

## 실제 도구로 보기

Python 수학 라이브러리인 SciPy는 같은 quintic을 만들 수 있고 마지막 테스트가 둘을 비교합니다.

출처: Craig, *Introduction to Robotics*, 3판, 7장.

## 결과물

`outputs/skill-trajectory-profile-check.md`는 관절에 보내기 전에 계획의 양 끝 조건과 jerk를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. Trapezoid가 같은 시간에 2 rad를 돕니다. 일정한 속도와 가속도는 얼마일까요?
2. 프로그램이 두 배 자주, 0.001 s마다 계산합니다. trapezoid와 quintic의 jerk는 얼마일까요?
3. `code/main.py`에서 `T, dt = 2.0, 0.002`를 `T, dt = 4.0, 0.002`로 바꾸세요. Quintic의 최대 가속도는 어떻게 될까요?

<details><summary>정답</summary>

1. 1.33 rad/s와 2.67 rad/s^2이고 둘 다 두 배입니다.
2. Trapezoid는 1.333 / 0.001 = 1333으로 두 배입니다. Quintic은 뛰는 곳이 없어서 그대로 7.5입니다.
3. 1.44에서 0.36으로 줄어 4분의 1이 됩니다. 시간이 두 배이면 가속도는 4분의 1입니다.

사이트 미션: 59.6이고 여덟 배쯤입니다. 시간을 세제곱하기 때문이고 2^3 = 8입니다.

</details>
