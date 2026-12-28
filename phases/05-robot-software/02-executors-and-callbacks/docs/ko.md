# Executor와 Callback

> 느린 작업 하나가 프로세서가 놀고 있는데도 로봇의 다른 작업을 멈춰 세우는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

장난감 자동차는 timer가 계속 울리는 동안에만 달려요(그 울림이 heartbeat예요). 울림이 늦으면 watchdog이 차를 세워요.

차의 프로그램에는 한 번에 한 가지 일만 하는 일꾼인 thread가 하나뿐이라서 긴 이미지 작업이 heartbeat를 기다리게 해요.

## 핵심 용어

- **Callback**: 메시지가 도착하거나 timer가 울릴 때 ROS 2가 실행하는 함수입니다.
- **Thread**: 프로그램 안의 일꾼 하나입니다. 한 번에 한 가지 일만 합니다.
- **Executor**: 준비된 callback 중 무엇을 어느 thread에서 실행할지 정하는 ROS 2의 부분입니다.
- **Callback group**: 함께 실행되는 방식을 정하는 규칙 하나를 공유하는 callback 묶음입니다. 예를 들면 서로 동시에 실행하지 않는다는 규칙입니다.
- **Starvation**: 다른 callback이 thread를 쥐고 있어서 어떤 callback이 너무 오래 기다리는 일입니다.
- **Watchdog**: heartbeat가 늦으면 로봇을 세우는 감시 장치입니다.

## 문제

장난감 자동차가 갑자기 멈춥니다. 다른 callback이 이미지 작업을 오래 하는 동안 heartbeat가 끊기고 watchdog이 차를 세웁니다. 프로세서는 대부분 놀고 있는데도 그렇습니다.

## 개념

느린 이미지 작업은 0 ms에 시작해서 60 ms가 걸립니다. heartbeat는 1 ms에 준비됩니다.

```text
thread 1개:  60 ms까지 바쁨
             heartbeat가 60 - 1 = 59 ms 기다림
thread 2개:  두 번째 thread가 1 ms에 비어 있음
             heartbeat가 0 ms 기다림
```

watchdog이 25 ms까지만 참는다면 59 ms를 기다리는 동안 차가 멈춥니다.

![스레드 하나와 느린 callback 하나](../assets/diagram-executor-starve.png)

*파랑은 10 ms마다 준비되는 heartbeat timer입니다. 노랑은 60 ms 걸리는 느린 callback이고 보라는 한 번에 한 가지 일만 하는 thread 하나(One thread, one job at a time)입니다. 빨강은 최대 59 ms를 기다리는 것(Heartbeat waits)입니다.*

thread만 늘려서는 모자랍니다. mutually exclusive("동시에 실행하지 않음") group 하나에 든 두 callback은 thread가 남아도 번갈아 실행됩니다. 함께 쓰는 데이터를 지키려는 규칙입니다.

```text
thread 2개, group 1개:  59 ms, 그대로
thread 2개, group 2개:   0 ms
```

![스레드와 group](../assets/diagram-callback-groups.png)

*빨강은 두 callback이 같은 group(same group)에 있어서 timer가 여전히 기다리는 경우(Timer still waits)입니다. 초록은 group이 따로(own groups)라서 동시에 실행되고(run in parallel) timer가 제때 울리는 경우(Timer on time)입니다.*

[![자동차 두 대와 각 thread 두 개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*지붕의 램프 하나가 thread 하나이고 일하면 호박색으로 켜집니다. 파란 차는 group이 하나라서 두 번째 램프가 꺼진 채 자꾸 멈춥니다. 초록 차는 group이 둘이라서 멈추지 않습니다.*

![두 구성의 타임라인](../assets/fig-executor-timeline.png)

*주황 막대는 느린 작업(slow)입니다. 속이 빈 삼각형은 timer가 준비된 때(timer ready)이고 파란 점은 timer가 시작한 때(timer starts)입니다. 위는 thread가 하나라서 점이 늦게 찍힙니다. 아래는 thread가 둘이고 group이 따로입니다(separate groups).*

<details><summary>The math (optional)</summary>

thread가 하나일 때 최악의 대기는 느린 작업의 길이에서 그 작업이 시작된 뒤 timer가 준비될 때까지의 시간을 뺀 `60 - 1`입니다. 이 모델은 먼저 온 일을 먼저 합니다. ROS 2는 준비된 일을 돌아가며 가져가므로 숫자를 비교하기 전에 "Scheduling semantics"를 읽으세요.

</details>

## 만들기

```python
# (name, period, duration, group, first time ready), all in ms
# simulate([("timer", 10, 1, "fast", 1), ("slow", 100, 60, "slow", 0)], 1, 12)
#   -> [("slow", 0, 0, 60)]          one thread: the timer, ready at 1 and 11, is still waiting
def simulate(callbacks, threads, horizon):
    pending, running, log = [], [], []
    for t in range(horizon):                                        # one step is 1 ms
        for name, period, dur, group, first in callbacks:
            if t >= first and (t - first) % period == 0:
                pending.append((name, t, dur, group or "default"))  # ready: joins the line
        running = [r for r in running if r[0] > t]                  # finished jobs leave
        while len(running) < threads:                               # a thread is free
            busy = {g for _, g in running}
            job = next((j for j in pending if j[3] not in busy), None)   # oldest job whose group is free
            if job is None:
                break
            pending.remove(job)
            running.append((t + job[2], job[3]))
            log.append((job[0], job[1], t, t + job[2]))             # name, ready, start, end
    return log

# latencies([("slow", 0, 0, 60), ("timer", 1, 60, 61)], "timer") -> [59]
def latencies(log, name):
    return [s - r for n, r, s, _ in log if n == name]
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/02-executors-and-callbacks -q
python3 phases/05-robot-software/02-executors-and-callbacks/code/main.py
```

## 실제 도구로 보기

group 없이 만든 callback은 기본 group 하나를 함께 쓰므로 thread를 늘리기 전에 느린 callback에 자기 group을 주세요.

출처: ROS 2 Jazzy, "Executors" (https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Executors.html), 2026년 11월 9일 확인.

## 결과물

`outputs/skill-executor-starvation-check.md`는 다른 callback을 굶기는 callback을 찾고 고칠 방법을 정하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 느린 작업이 40 ms 걸리고 thread는 1개입니다. 1 ms에 준비된 heartbeat는 얼마나 기다릴까요?
2. 60 ms 작업을 10 ms 조각으로 나누었고 heartbeat는 조각 사이에 실행될 수 있습니다. 이제 얼마나 기다릴까요?
3. `code/main.py`에서 `60, "slow", 0)`을 `60, "fast", 0)`으로 바꿔서 두 callback을 한 group에 넣으세요. 두 줄에 무엇이 나올까요?

<details><summary>정답</summary>

1. 40 - 1 = 39 ms입니다. 25 ms까지 참는 watchdog에는 아직 너무 깁니다.
2. 첫 조각이 10 ms에 끝나므로 10 - 1 = 9 ms입니다.
3. 두 줄 모두 59 ms입니다. 두 번째 thread가 할 수 있는 일이 없습니다.

사이트 미션: thread가 1개이면 30 - 1 = 29 ms입니다. 2개이면 그대로 0입니다.

</details>
