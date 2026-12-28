# Executors and Callbacks

> Learn why one slow task can freeze a robot's other tasks even when the processor is idle.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A toy car drives only while a timer keeps ticking (its heartbeat). If a tick is late, a watchdog stops the car. The car's program has one thread, a worker that does one job at a time, so a long image job makes the heartbeat wait.

## Key Terms

- **Callback**: a function ROS 2 runs when a message arrives or a timer fires.
- **Thread**: one worker inside a program, doing one job at a time.
- **Executor**: the part of ROS 2 that decides which ready callback runs next, and on which thread.
- **Callback group**: a set of callbacks with one shared rule about running together, such as never at the same time.
- **Starvation**: a callback waits too long because another one holds the thread.
- **Watchdog**: a guard that stops the robot when a heartbeat is late.

## The Problem

A toy car stops suddenly. Its heartbeat stutters while another callback does a long stretch of image work, so the watchdog stops it though the processor is mostly idle.

## The Concept

The slow image job starts at 0 ms and takes 60 ms. The heartbeat is ready at 1 ms:

```text
one thread:   busy until 60 ms
              heartbeat waits 60 - 1 = 59 ms
two threads:  the second is free at 1 ms
              heartbeat waits 0 ms
```

If the watchdog allows 25 ms, a wait of 59 stops the car.

![One thread, one slow callback](../assets/diagram-executor-starve.png)

*Blue: the heartbeat, ready every 10 ms. Yellow: the slow job. Purple: the one thread. Red: the long wait.*

A second thread alone is not enough. Two callbacks in one mutually exclusive ("never together") group take turns, which protects data they share.

```text
2 threads, one group:   59 ms, nothing gained
2 threads, two groups:   0 ms
```

![Threads and groups](../assets/diagram-callback-groups.png)

*Red: one group, the timer still waits. Green: separate groups, on time.*

[![Two cars, two threads each](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Each roof lamp is a thread, amber when it works. Blue has one group: its second lamp stays dark and it keeps stopping. Green has two.*

![Timeline of both setups](../assets/fig-executor-timeline.png)

*Orange: the slow job. Hollow triangle: the timer is ready. Blue dot: it starts. Top: one thread, late dots. Bottom: two threads, separate groups.*

<details><summary>The math (optional)</summary>

With one thread the worst wait is the slow job's length minus the time the timer became ready after it began: `60 - 1`. The model is first come, first served. ROS 2 takes ready work in turns, so read its "Scheduling semantics" before comparing numbers.

</details>

## Build It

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

## Use It

Callbacks without a group share one default group, so give the slow callback its own before adding threads.

Sources: ROS 2 Jazzy, "Executors" (https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Executors.html), read 2026-11-09.

## Ship It

`outputs/skill-executor-starvation-check.md` finds the callback that starves the others and names the fix.

## Exercises

1. The slow job takes 40 ms and there is one thread. How long does the heartbeat that is ready at 1 ms wait?
2. The 60 ms job is cut into 10 ms pieces, and the heartbeat may run between two pieces. How long does it wait now?
3. In `code/main.py` change `60, "slow", 0)` to `60, "fast", 0)`, so both share one group. What do the two lines print?

<details><summary>Answers</summary>

1. 40 - 1 = 39 ms, still too long for a 25 ms watchdog.
2. The first piece ends at 10 ms, so 10 - 1 = 9 ms.
3. 59 ms on both lines. The second thread has nothing it may do.

Site mission: 29 ms with one thread, 30 - 1. With two it stays 0.

</details>
