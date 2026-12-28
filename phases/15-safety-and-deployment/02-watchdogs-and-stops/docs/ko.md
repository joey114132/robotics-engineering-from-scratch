# Watchdog과 정지 (Watchdogs and Stops)

> 제어 프로그램이 죽었을 때 로봇이 안전하게 멈추게 하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 15/01 고장 유형   **시간:** 약 15분

## 쉽게 말하면

watchdog은 작업대 위 로봇 팔을 조종하는 프로그램이 규칙적으로 보내는 "아직 살아 있다"는 신호를 듣고 있어요. 신호가 너무 오래 끊기면 정지를 명령해요. 그 기다림이 timeout이에요.

팔은 그 timeout 동안에도 계속 움직이고 제동에도 거리가 들어요. 전원을 끊는 것은 제동이 아니에요. 자전거 페달을 멈춰도 바퀴가 계속 돌듯 팔도 한동안 계속 움직여요.

## 핵심 용어

- **Watchdog**: 기다리던 메시지가 끊기면 정지를 명령하는 monitor입니다.
- **Heartbeat**: 관절에 명령을 보내는 프로그램이 규칙적으로 보내는 "아직 살아 있다"는 메시지입니다.
- **Timeout `T`**: watchdog이 작동하기 전까지 조용한 시간을 참아 주는 길이입니다.
- **Deceleration `a`**: 제동하는 동안 속도가 줄어드는 빠르기입니다.
- **Hard stop**: 관절의 움직임 끝을 막는 블록입니다.
- **Timing jitter**: 메시지 도착 시각이 흔들리는 정도입니다.

## 문제

팔이 움직이는 중에 제어 프로그램이 죽었는데 팔은 마지막 속도로 계속 갑니다. watchdog이 알아채지만 멈추는 데도 시간과 거리가 들어서 팔이 먼저 hard stop에 닿을 수 있습니다.

## 개념

팔이 2 rad/s로 돌고 프로그램이 죽는 순간 hard stop까지 0.5 rad가 남았습니다. 브레이크는 1초에 8 rad/s씩 속도를 줄입니다. watchdog은 얼마나 기다려도 될까요?

```text
제동 거리   2 x 2 / (2 x 8) = 0.25 rad
남는 거리   0.5 - 0.25      = 0.25 rad
timeout     0.25 / 2        = 0.125초
```

timeout 두 가지를 넣어 봅니다.

```text
0.05초   2 x 0.05 + 0.25 = 0.35   앞에서 멈춤
0.2초    2 x 0.2  + 0.25 = 0.65   부딪힘
```

너무 짧아도 안 됩니다. 메시지가 0.01초마다 올 때 하나가 늦으면 아주 짧은 timeout은 팔을 괜히 세웁니다.

![watchdog 흐름](../assets/diagram-watchdog-flow.png)

*파랑은 프로그램(Program)과 heartbeat입니다. 노랑은 팔(Arm joint), 보라는 watchdog이고 초록은 대신 나서는 브레이크(Stop action)입니다.*

![정지 거리 예산](../assets/diagram-stop-budget.png)

*번호를 따라가세요. 빨강은 프로그램이 죽는 순간(Program dies)입니다. 노랑은 기다리는 동안 간 거리(Timeout), 보라는 제동하며 간 거리(Braking)입니다. 초록은 stop 앞에서 멈춘 것(At rest)입니다.*

[![timeout 두 가지](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 램프는 watchdog이 작동했다는 표시입니다. 초록 팔은 0.05초를 기다리고 앞에서 멈춥니다. 파란 팔은 0.2초를 기다리고 검은 stop에 부딪힙니다.*

![차단과 ramp 비교](../assets/fig-cut-vs-ramp.png)

*주황은 전원을 끊은 팔(torque cut)이고 한계(joint limit, 검정)를 지나 계속 굴러갑니다. 파랑은 일정하게 제동한 팔(ramped stop)이고 제때 멈춥니다.*

![timeout 예산](../assets/fig-timeout-budget.png)

*파랑은 시뮬레이션에서 간 거리(simulated overrun)이고 점선은 위의 계산입니다. 검정은 남은 거리(room)이고 주황은 안전한 가장 긴 timeout(max timeout)입니다.*

<details><summary>The math (optional)</summary>

속도 `v`에서 감속 `a`로 제동하면 `v / a`초 동안 평균 속도 `v / 2`로 가므로 모두 `v^2 / (2a)`만큼 갑니다. 규칙은 `v T + v^2 / (2a) <= room`입니다. 마찰이 조금 도와서 시뮬레이션의 팔은 살짝 더 일찍 멈춥니다.

</details>

## 만들기

```python
# timeout 0.05, last message at 0.49 s -> not tripped at 0.53 s, tripped at 0.55 s
class Watchdog:
    def __init__(self, timeout):
        self.timeout, self.last = timeout, 0.0

    def beat(self, t):                          # a heartbeat arrived
        self.last = t

    def tripped(self, t):
        return t - self.last > self.timeout

# speed 2, braking 8 -> 0.25 rad
def stop_distance(v, a):
    return v * v / (2.0 * a)

# room 0.5, speed 2, braking 8 -> 0.125 s
def max_timeout(room, v, a):
    t = (room - stop_distance(v, a)) / v
    if t <= 0:                                  # even with no waiting it cannot stop in time
        raise ValueError(f"braking alone needs {stop_distance(v, a):.3f} but only {room:.3f} is free")
    return t
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/15-safety-and-deployment/02-watchdogs-and-stops -q
python3 phases/15-safety-and-deployment/02-watchdogs-and-stops/code/main.py
```

## 실제 도구로 보기

실제 drive의 문서에 적힌 brake 값을 `max_timeout`에 넣습니다.

## 결과물

`outputs/skill-watchdog-budget.md`는 timeout을 정지 거리와 heartbeat 주기에 맞춰 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 제동은 8 rad/s^2, 남은 거리는 0.5 rad이고 팔이 1 rad/s로 움직입니다. 가장 긴 timeout은 얼마일까요?
2. 2 rad/s에서 timeout이 0.1초이고 제동에는 0.25 rad가 필요합니다. 끝났을 때 0.5 rad 가운데 얼마가 남을까요?
3. `code/main.py`에서 `v0=2.0, a=8.0`을 `v0=2.0, a=4.0`으로 바꾸세요. 제동이 절반입니다. `ramp`는 여전히 제때 멈출까요?

<details><summary>정답</summary>

1. 제동 거리가 1 / 16 = 0.0625이므로 (0.5 - 0.0625) / 1 = 0.44초입니다. 속도가 절반이면 timeout은 3.5배입니다.
2. 0.5 - 0.2 - 0.25 = 0.05 rad입니다.
3. 아닙니다. `True`가 출력됩니다. 제동에만 4 / 8 = 0.5 rad가 필요해서 남은 거리를 다 씁니다.

사이트 미션: 어떤 timeout도 안 됩니다. `braking alone needs 1.000 but only 0.500 is free`가 출력됩니다.

</details>
