# Encoders and Quantisation

> Learn why a slow joint gives a jumpy speed reading, and why smoothing it makes it late.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A slotted disc turns slowly past a fixed reader. The reader can only say one more slot edge went by, one count. Speed is counts divided by the time you counted for.

Check often and you mostly see nothing, then one edge, so the speed jumps. Wait longer and it steadies, but each reading is older.

## Key Terms

- **Encoder**: a sensor that reports how far a shaft has turned, in whole steps.
- **Count**: one step an encoder reports, here one slot edge passing the reader.
- **CPR**: counts per revolution, the number of steps in one full turn.
- **Quantisation**: rounding a smooth value to whole steps, so small changes stay invisible.
- **Window**: how many readings apart the two counts are that you subtract to get a speed.
- **Damping term**: a brake that grows with speed, so a fast joint is braked harder.

## The Problem

A joint turns slowly and smoothly, yet its speed reading jumps between zero and a big value, and the damping term kicks it. A filter stops the kicks, but then the reading is late and the joint oscillates.

## The Concept

A joint turns at a steady 0.1 rad/s. Its encoder has 4096 counts per turn and is read every 0.001 s:

```text
one count = 6.28 / 4096 = 0.00153 rad

no new count:  0       / 0.001 = 0 rad/s
one new count: 0.00153 / 0.001 = 1.53 rad/s

a count comes every 0.00153 / 0.1 = 0.015 s
```

About 14 readings say 0, then one says 1.53. None says 0.1.

![Angle to velocity](../assets/diagram-encoder-pipeline.png)

*Yellow: the smooth disc. Purple: count, then subtract. Red: the jumps. Blue: the filter, late.*

A longer window helps. Compare counts 20 readings (0.02 s) apart:

```text
1 count:   0.00153 / 0.02 = 0.077 rad/s
2 counts:  0.00307 / 0.02 = 0.153 rad/s

age of the answer: 0.02 / 2 = 0.01 s
```

Both are near 0.1, but they describe 10 ms ago.

![Window trade-off](../assets/diagram-window-tradeoff.png)

*Yellow: a long window is calm but late. Red: a short one is fresh but jumpy.*

[![Two dials](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*The shaft speeds up. Amber: the true speed. Blue: one reading apart. Green: 20 apart, trailing. (A very fine encoder, so no jumps.)*

![Noise and delay](../assets/fig-encoder-velocity.png)

*Left: 1000 readings a second (orange) and 100 (blue). Dashed: the true speed. Right: a longer window has less noise (blue) and more delay (orange).*

<details><summary>The math (optional)</summary>

The smallest speed one reading can show is `2*pi / (CPR * dt)`. A window of `n` readings divides it by `n` and delays a changing speed by `n*dt/2`. If the speed rises by 2 rad/s every second, a 10 ms delay reads `2 * 0.01 = 0.02` rad/s too low.

</details>

## Build It

```python
TWO_PI = 2 * np.pi                       # one full turn, 6.28 rad

# counts([0, 0.001, 0.002], 4096) -> [0, 0, 1]    0.002 rad has passed one edge (0.00153)
def counts(theta, cpr):
    return np.floor(np.asarray(theta, float) / TWO_PI * cpr).astype(np.int64)

# min_velocity_step(4096, 0.001) -> 1.53          one count in one reading, in rad/s
def min_velocity_step(cpr, dt):
    return TWO_PI / cpr / dt

# counts 20 readings apart: one count more -> 0.077, two more -> 0.153
def window_velocity(c, cpr, dt, n):
    return (c[n:] - c[:-n]) * TWO_PI / cpr / (n * dt)

# window_lag(20, 0.001) -> 0.01                   the answer is 10 ms old
def window_lag(n, dt):
    return n * dt / 2
```

`main.py` prints window, mean speed, noise (std) and lag (s).

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/04-actuators-and-sensors/03-encoders-and-quantisation -q
python3 phases/04-actuators-and-sensors/03-encoders-and-quantisation/code/main.py
```

## Use It

Drives count edges per window or time the gap between edges.

Sources: [maxon, encoder selection part three](https://www.maxongroup.com/en-us/knowledge-and-support/blog/encoder-selection-part-three-speed-control-25728), accessed 2026-11-09.

## Ship It

`outputs/skill-encoder-velocity-check.md` computes the velocity step and picks a window for a joint.

## Exercises

1. An encoder has 8192 counts per turn, read every 0.001 s. What speed does one count show?
2. With 4096 counts and a window of 40 readings, what does one count show, and how old is the answer?
3. In `code/main.py` change `4096` to `8192`. Does the noise change? The lag?

<details><summary>Answers</summary>

1. 6.28 / 8192 / 0.001 = 0.77 rad/s, half of 1.53.
2. 0.00153 / 0.04 = 0.038 rad/s, and it is 0.02 s old.
3. The noise falls, from 0.378 to 0.258 for a window of 1 and from 0.035 to 0.019 for 20. The lag stays the same.

Site mission: std falls to 0.0077 and the lag grows to 0.05 s. The reading is calm but five times later than with 20.

</details>
