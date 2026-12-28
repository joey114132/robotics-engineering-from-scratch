# 지연 예산 (Latency Budget)

> bench에서는 매끄럽던 controller가 실제 로봇에서 떨리는 이유와 지연을 얼마나 견딜 수 있는지를 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

로봇 팔이 몇 ms 전에 잰 각도를 보고 손을 목표 쪽으로 끌어당겨요. 그 사이 손은 이미 움직였으니 끌어당기는 힘이 늦게 도착하고 목표를 지나쳐요. 센서에서 모터까지 모든 단계가 지연을 더해요.

## 핵심 용어

- **Latency**: 무언가를 잰 뒤 모터가 그것에 반응하기까지 걸리는 지연입니다.
- **PD loop**: 목표 쪽으로 끌어당기고 속도에 비례해 제동하는 제어 코드(controller)입니다.
- **Damping gain (`kd`)**: 속도 한 단위당 제동하는 힘입니다.
- **Delay margin**: loop가 흔들리기 시작하기 전까지 견딜 수 있는 가장 긴 지연입니다.

## 문제

관절이 bench에서는 매끄럽습니다. 같은 설정으로 실제 로봇에 올리면 떨기 시작합니다. 달라진 것은 명령이 drive에 닿는 데 이제 몇 ms가 걸린다는 것뿐입니다.

## 개념

먼저 지연을 더합니다. 단위는 ms입니다.

```text
센서 0.5 + 필터 2 + 통신 1       = 3.5
계산 0.5 + drive 1 + 유지 0.5    = 2
합계                               5.5 ms
```

유지(hold)는 명령 하나가 1 ms 동안 그대로 있어서 생깁니다. 평균으로 그 절반만큼 오래된 명령입니다.

![지연 예산](../assets/diagram-latency-budget.png)

*번호를 따라가세요. 노랑은 센서 읽기(Sensor read)부터 drive가 명령을 받는 것(Drive latch)까지의 단계입니다. 보라는 반 주기 유지(Hold half a period)이고 빨강은 합계(Total)입니다. 지어낸 숫자(Made-up numbers)입니다.*

다음으로 loop가 얼마나 기다릴 수 있는지 계산합니다. 각도로 잰 여유를 반응하는 빠르기로 나눕니다.

```text
약한 브레이크, kd = 2:
  0.827 / 54.4 = 0.0152초 = 15.2 ms
  15.2 - 5.5 = 9.7 ms 남음
센 브레이크, kd = 30:
  1.565 / 600 = 0.0026초 = 2.6 ms
  5.5 ms는 너무 길어서 팔이 흔들림
```

센 브레이크는 여유가 더 크지만 loop가 11배 빠르게 반응해서 여유를 더 빨리 써 버립니다.

![지연이 margin을 소모한다](../assets/diagram-delay-margin.png)

*초록은 처음의 여유(margin PM)입니다. 빨강은 지연이 가져가는 몫(Delay T adds lag)과 여유가 0이 되어 팔이 진동하는 것(the arm oscillates)입니다. 보라는 남은 여유(Margin left)이고 파랑은 고치는 법(Fix: lower kd)입니다.*

[![같은 지연, 다른 kd](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*두 팔 모두 지연이 5.5 ms입니다. `kd`가 2인 초록 팔은 호박색 목표에 멈춥니다. `kd`가 30인 파란 팔은 점점 크게 흔들립니다.*

![kd에 따른 margin](../assets/fig-latency-margin.png)

*왼쪽 파랑은 loop가 기다릴 수 있는 시간(delay margin)이고 주황 점선은 실제 지연(loop delay) 5.5 ms입니다. 색칠한 곳은 브레이크가 너무 약하거나(too little kd) 너무 세서 실패하는 곳입니다. 오른쪽은 지연이 없을 때(회색), delay margin의 0.6배일 때(파랑), 1.5배일 때(주황)입니다.*

<details><summary>The math (optional)</summary>

반응하는 빠르기는 crossover `wc`이고 `J^2 wc^4 = kd^2 wc^2 + kp^2`를 풀면 나옵니다. 여유는 phase margin `PM = atan(kd*wc/kp)`입니다. 지연 `T`는 신호의 크기는 그대로 두고 여유를 `PM - wc*T`로 줄이므로 delay margin은 `PM / wc`입니다. 여기서는 `J = 0.05`, `kp = 100`입니다.

</details>

## 만들기

```python
# total_latency({"sensor": 0.0005, "filter": 0.002}, 0.001) -> 0.003   the 0.0005 extra is half a hold
def total_latency(stages, period):
    return sum(stages.values()) + period / 2

# crossover(100, 2, 0.05) -> 54.4      how fast the loop reacts, in rad/s
def crossover(kp, kd, J):
    return np.sqrt((kd**2 + np.sqrt(kd**4 + 4 * J**2 * kp**2)) / (2 * J**2))

# phase_margin(100, 2, 0.05) -> 0.827  room left, in rad. A delay eats some of it
def phase_margin(kp, kd, J, delay=0.0):
    wc = crossover(kp, kd, J)
    return np.arctan(kd * wc / kp) - wc * delay

# delay_margin(100, 2, 0.05) -> 0.0152   (100, 30, 0.05) -> 0.0026     seconds
def delay_margin(kp, kd, J):
    return phase_margin(kp, kd, J) / crossover(kp, kd, J)

# kd_max(0.0055, 100, 0.05) -> 14.0    the strongest brake that still works with 5.5 ms
def kd_max(delay, kp, J):
    kds = np.geomspace(0.01, 1000, 20001)
    ok = [k for k in kds if delay_margin(kp, k, J) >= delay]
    return max(ok) if ok else None
```

`simulate()`는 지연이 있는 loop를 돌립니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/04-actuators-and-sensors/04-latency-budget -q
python3 phases/04-actuators-and-sensors/04-latency-budget/code/main.py
```

## 실제 도구로 보기

같은 loop를 제어 설계 도구에 넣고 그 도구가 보고하는 delay margin을 내 값과 비교해 보세요.

## 결과물

`outputs/skill-latency-budget-check.md`는 loop의 지연을 더하고 안전한 가장 큰 `kd`를 구하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 필터의 지연이 2 ms에서 0.5 ms로 줄었습니다. 합계는 얼마이고 이제 `kd` 30을 써도 될까요?
2. loop의 여유가 0.9 rad이고 60 rad/s로 반응합니다. 얼마나 기다릴 수 있을까요?
3. 아래 명령은 지연이 `0.0055`초일 때 안전한 가장 큰 `kd`를 출력합니다. `0.004`로 바꿔 보세요.

```bash
(cd phases/04-actuators-and-sensors/04-latency-budget/code && python3 -c "from main import *; print(round(float(kd_max(0.0055, 100, 0.05)), 1))")
```

<details><summary>정답</summary>

1. 4 ms입니다. `kd` 30은 2.6 ms만 기다릴 수 있으니 아직 안 됩니다.
2. 0.9 / 60 = 0.015초, 곧 15 ms입니다.
3. 14.0에서 19.5로 커집니다. 지연이 짧으면 더 센 브레이크를 쓸 수 있습니다.

사이트 미션: 15.2, 15.3, 5.5, 2.6 ms입니다. `kd` = 4가 2보다 조금 더 많이 남깁니다. 그보다 세게 제동하면 나빠집니다.

</details>
