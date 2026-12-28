# 제어 Loop Jitter

> 평균 타이밍이 완벽한 제어 loop도 로봇 팔을 움찔하게 만들 수 있는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

control loop는 한 번 돌 때마다(cycle) 로봇 팔에 새 목표를 줘요. 메트로놈의 박자와 비슷해요. 이전 동작 뒤에 한 주기를 쉬고 다음 cycle을 시작하면 cycle이 갈수록 늦어져요.

시계의 정해진 시각에 cycle을 고정하면 제 시각을 지켜요. 그래도 아주 가끔 다른 프로그램이 processor를 계속 차지하면 한 번 늦게 깨어나고 팔이 움찔해요.

## 핵심 용어

- **Control loop**: 센서를 읽고 계산해서 모터에 명령하는 일을 일정한 빠르기로 되풀이하는 코드입니다.
- **Period (`T`)**: loop가 한 번 도는 데 계획한 시간입니다.
- **Jitter**: 한 cycle의 실제 타이밍이 계획에서 벗어난 정도입니다.
- **Deadline**: 한 cycle이 끝나야 하는 시각입니다.
- **p99**: cycle의 99%가 넘지 않는 지연 값입니다.
- **Preemption**: 운영체제가 내 프로그램을 멈추고 다른 프로그램을 실행하는 일입니다.

## 문제

로봇 팔이 몇 초마다 움찔하는데 control loop는 평균 타이밍이 완벽하다고 보고합니다. 나쁜 cycle 하나는 평균을 거의 움직이지 못하지만 움찔하는 것은 그 하나 때문입니다.

## 개념

loop는 1 ms마다 cycle을 시작해야 합니다. 한 번은 0.5 ms 늦게 깨어납니다.

```text
시작:  0    1    2.5    3    4 ms
간격:    1   1.5    0.5    1

평균 간격 = 4 / 4   = 1 ms, 완벽함
최악 간격 = 1.5 - 1 = 0.5 ms 벗어남
```

긴 간격과 짧은 간격이 서로 지워져서 평균은 나쁜 cycle을 숨깁니다.

![평균과 최악](../assets/diagram-average-hides.png)

*초록은 평균 지터(Mean jitter)가 0이라 건강해 보인다(Looks healthy)는 뜻입니다. 빨강은 1.5 ms 늦은 최악의 cycle(Worst cycle)이고 모터를 움찔하게(Motor twitches) 합니다.*

cycle은 다음 cycle이 시작할 시각 전에 끝나야 합니다. 이번에는 1.5 ms 늦게 깨어나고 일은 0.2 ms 걸립니다.

```text
일이 끝난 때:        1.5 + 0.2 = 1.7 ms
다음 cycle의 시각:               1 ms
늦은 시간:           1.7 - 1   = 0.7 ms
```

deadline을 놓쳤습니다. 다음 cycle도 0.7 ms 늦게 시작합니다.

![loop 한 바퀴](../assets/diagram-loop-anatomy.png)

*번호를 따라가세요. 회색은 정해진 시각까지 자는 것(Sleep until i x T)입니다. 노랑은 조금 늦게 깨는 것(Wake a little late)이고 파랑은 일(Work)입니다. 보라는 다음 deadline 전에 끝났는지(Done before next deadline?) 묻고 빨강은 deadline을 놓친 것(Deadline missed)입니다.*

[![목표에 뒤처진 팔](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 공은 손이 있어야 할 자리입니다. 팔은 한 번 1.5 ms 뒤처졌다가 껑충 따라잡습니다. 450배 느리게 보여 줍니다.*

![지터 히스토그램과 타임라인](../assets/fig-jitter.png)

*cycle 5000번이고 단위는 마이크로초(us, 1000이 1 ms)입니다. 왼쪽 파랑은 간격이 계획에서 벗어난 정도입니다. 점선은 평균(mean) 0이고 주황 선은 최악(worst) 1498입니다. 오른쪽 주황 삼각형은 놓친 deadline(deadline miss) 5개입니다.*

<details><summary>The math (optional)</summary>

`i * T`까지 자면 한 번 늦어도 뒤의 시작 시각이 밀리지 않아서 평균 간격이 `T`로 남습니다. 일을 끝낸 뒤 `T`만큼 자면 간격이 `T + 일 + 늦은 시간`이 되어 loop가 갈수록 밀립니다. 이 실행의 p99는 113마이크로초입니다.

</details>

## 만들기

```python
# simulate(3, lat_scale=0, spike_p=0) -> starts [0, 0.001, 0.002], ends [0.0002, 0.0012, 0.0022]
def simulate(n, T=1e-3, work=2e-4, lat_scale=2e-5, spike_p=0.002, relative=False, seed=0):
    rng = np.random.default_rng(seed)
    lat = rng.exponential(lat_scale, n)             # every wake-up is a little late
    spike = rng.random(n) < spike_p                 # a few are very late
    lat[spike] += rng.uniform(0.5 * T, 1.5 * T, spike.sum())
    s, d = np.empty(n), np.empty(n)
    done = 0.0
    for i in range(n):
        wake = (done + T if relative else i * T) + lat[i]   # sleep T after the work, or until i * T
        s[i] = max(wake, done)                      # can't start before the last cycle is done
        d[i] = done = s[i] + work
    return s, d                                     # start and end times

# starts 0, 1, 2.5, 3, 4 ms -> mean_period 1 ms, worst 0.5 ms
def stats(s, d, T):
    jit = np.diff(s) - T                            # gap between two starts, minus the plan
    return dict(mean_period=float(np.mean(np.diff(s))), mean_jitter=float(jit.mean()), std=float(jit.std()),
                p99=float(np.percentile(np.abs(jit), 99)), worst=float(np.abs(jit).max()),
                misses=int(np.sum(d[:-1] > (np.arange(len(d) - 1) + 1) * T)))
```

아주 늦은 깨어남은 지어낸 것이고 잰 값이 아닙니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/03-control-loop-jitter -q
python3 phases/05-robot-software/03-control-loop-jitter/code/main.py
```

## 실제 도구로 보기

Linux에서 `TIMER_ABSTIME`을 준 `clock_nanosleep`은 시계의 정해진 시각까지 잡니다.

출처: clock_nanosleep(2) (https://man7.org/linux/man-pages/man2/clock_nanosleep.2.html)와 ROS 2 Jazzy "Understanding real-time programming" (https://docs.ros.org/en/jazzy/Tutorials/Demos/Real-Time-Programming.html), 둘 다 2026년 11월 9일 확인.

## 결과물

`outputs/skill-loop-jitter-report.md`는 loop의 시각 기록을 타이밍 보고서로 바꾸는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 간격이 1, 1.8, 0.2, 1 ms입니다. 평균 간격과 최악의 jitter는 얼마일까요?
2. loop가 0.2 ms 일하고 1 ms를 잡니다. cycle 1000번 뒤에는 얼마나 늦을까요?
3. `code/main.py`에서 `spike_p=0.003`을 `spike_p=0.01`로 바꾸세요. 어떤 숫자가 가장 많이 바뀔까요?

<details><summary>정답</summary>

1. 평균 간격은 1 ms라서 완벽해 보입니다. 최악의 jitter는 0.8 ms입니다.
2. cycle마다 1.2 ms가 걸리므로 1000 x 0.2 = 200 ms 늦습니다. 그래서 loop는 정해진 시각까지 잡니다.
3. `mean_period`는 1000 그대로입니다. p99는 112.6에서 800.0으로, `misses`는 5에서 29로 늘어납니다.

사이트 미션: `mean_period`는 1000 그대로입니다. `worst`는 1498.5에서 173.5로, `misses`는 5에서 0으로 줄어듭니다.

</details>
