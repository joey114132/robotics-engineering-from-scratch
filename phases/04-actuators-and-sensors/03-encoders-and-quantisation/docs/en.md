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

![Angle to velocity](../assets/diagram-encoder-pipeline.png)

*Smooth shaft, stepped counts, spiky speed.*

An encoder only reports whole counts, so the angle goes up in small steps. Subtracting the last count to get speed turns each step into a spike. At slow speed most readings show no change and a few show a big jump.

The smallest speed one reading can report is one count over the sample time, `2*pi / (CPR * dt)`. A shorter `dt` makes that jump bigger.

![Window trade-off](../assets/diagram-window-tradeoff.png)

*Longer window: less noise, older answer.*

Comparing counts further apart, a longer window, cuts the noise but describes an older moment, so the speed arrives late.

[![Two dials](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*A joint speeding up, read by a very fine encoder. Blue (one reading apart) follows the true speed; green (many apart) trails.*

![Noise and delay](../assets/fig-encoder-velocity.png)

*Left: checking often gives rare tall spikes, checking less often small steps. Right: longer windows cut noise but add delay.*

<details><summary>The math (optional)</summary>

One count is `2*pi / CPR` radians. Dividing by the sample time `dt` gives the smallest speed one sample can report, `2*pi / (CPR * dt)`: 1.53 rad/s for `CPR = 4096` and `dt = 1 ms`. A joint at 0.1 rad/s makes a count about every 15 ms, so 14 of 15 readings are zero and the rest read 1.53. A window of `n` samples divides the step by `n` and delays a changing signal by `n*dt/2`. With speed rising at 2 rad/s^2, `n = 20` and `dt = 1 ms`, the estimate is 10 ms old and reads `2 * 0.01 = 0.02` rad/s too low. In the figure, 1 kHz means 1000 readings a second and 100 Hz means 100.

</details>

## Build It

```python
def min_velocity_step(cpr, dt):
    return TWO_PI / cpr / dt

def window_velocity(c, cpr, dt, n):
    return (c[n:] - c[:-n]) * TWO_PI / cpr / (n * dt)

def window_lag(n, dt):
    return n * dt / 2
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/04-actuators-and-sensors/03-encoders-and-quantisation -q
python3 phases/04-actuators-and-sensors/03-encoders-and-quantisation/code/figure.py
```

## Use It

Drives count edges per window or time the gap between edges.

Sources: [maxon, encoder selection part three](https://www.maxongroup.com/en-us/knowledge-and-support/blog/encoder-selection-part-three-speed-control-25728), accessed 2026-11-09.

## Ship It

`outputs/skill-encoder-velocity-check.md` computes the velocity step and picks a window for a joint.

## Exercises

1. Time the gap between counts instead and compare the noise at slow speed.
2. Above which speed is one count jump (1.53 rad/s here) under 10% of the speed?
3. Change the ramp speed and watch the dip in the right plot of "Noise and delay" move.
