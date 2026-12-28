# Control Loop Jitter

> Learn why a control loop with a perfect average timing can still make a robot arm twitch.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A control loop gives an arm a new target on every cycle, like the beats of a metronome. If each cycle waits one period after the last move, the cycles drift later and later. Cycles fixed on the clock stay on schedule. Rarely, another program keeps the processor busy, one wake-up comes late, and the arm twitches.

## Key Terms

- **Control loop**: code that repeats at a fixed rate to read sensors, compute and command the motors.
- **Period (`T`)**: the planned time between two cycles of the loop.
- **Jitter**: how far a cycle's real timing is from the plan.
- **Deadline**: the time by which a cycle must finish.
- **p99**: the delay that 99% of cycles stay under.
- **Preemption**: the operating system pausing your program to run another one.

## The Problem

A robot arm twitches every few seconds, yet its control loop reports a perfect average timing. One bad cycle barely moves the average but causes the twitch.

## The Concept

A loop should start a cycle every 1 ms. One wake-up comes 0.5 ms late:

```text
starts:   0    1    2.5    3    4 ms
gaps:       1   1.5    0.5    1

average gap = 4 / 4   = 1 ms, perfect
worst gap   = 1.5 - 1 = 0.5 ms off
```

The long gap and the short one cancel, so the average hides the bad cycle.

![Mean versus worst](../assets/diagram-average-hides.png)

*Green: the average looks healthy. Red: the worst cycle twitches the motor.*

A cycle must also finish before the next one is due. Now a wake-up comes 1.5 ms late, and the work takes 0.2 ms:

```text
finished:            1.5 + 0.2 = 1.7 ms
next cycle was due:              1 ms
too late by:         1.7 - 1   = 0.7 ms
```

That is a missed deadline, and the next cycle starts 0.7 ms late too.

![One turn of the loop](../assets/diagram-loop-anatomy.png)

*Grey: sleep. Yellow: wake a little late. Blue: work. Purple: done in time? Red: deadline missed.*

[![Arm behind its target](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: where the hand should be. The arm lags once, by 1.5 ms, then jumps. Played 450 times slower.*

![Jitter histogram and timeline](../assets/fig-jitter.png)

*5000 cycles, in microseconds (1000 = 1 ms). Left: how far each gap (blue) is off; dashed: the average, 0; orange: the worst, 1498. Right: orange triangles mark the 5 missed deadlines.*

<details><summary>The math (optional)</summary>

Sleeping until `i * T` keeps the mean gap at `T`, because one late start does not move the later ones. Sleeping `T` after the work gives a gap of `T + work + lateness`, so the loop drifts. In this run p99 is 113 microseconds.

</details>

## Build It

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

The very late wake-ups are made up, not measured.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/03-control-loop-jitter -q
python3 phases/05-robot-software/03-control-loop-jitter/code/main.py
```

## Use It

On Linux, `clock_nanosleep` with `TIMER_ABSTIME` sleeps until a fixed time on the clock.

Sources: clock_nanosleep(2) (https://man7.org/linux/man-pages/man2/clock_nanosleep.2.html) and ROS 2 Jazzy "Understanding real-time programming" (https://docs.ros.org/en/jazzy/Tutorials/Demos/Real-Time-Programming.html), both read 2026-11-09.

## Ship It

`outputs/skill-loop-jitter-report.md` turns loop timestamps into a timing report.

## Exercises

1. The gaps are 1, 1.8, 0.2 and 1 ms. What are the average and the worst jitter?
2. A loop works 0.2 ms, then sleeps 1 ms. How late is it after 1000 cycles?
3. In `code/main.py` change `spike_p=0.003` to `spike_p=0.01`. Which numbers change most?

<details><summary>Answers</summary>

1. The average gap is 1 ms, so it looks perfect. The worst jitter is 0.8 ms.
2. Each cycle takes 1.2 ms, so 1000 x 0.2 = 200 ms late. That is why a loop sleeps until a fixed time.
3. `mean_period` stays 1000. p99 goes from 112.6 to 800.0 and `misses` from 5 to 29.

Site mission: `mean_period` stays 1000. `worst` falls from 1498.5 to 173.5 and `misses` from 5 to 0.

</details>
