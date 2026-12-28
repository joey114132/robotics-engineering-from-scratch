# Complementary Filter

> Learn how to combine a smooth-but-drifting sensor with a jittery one that is right on average to track tilt.

**Type:** Build   **Prerequisites:** 07/03 IMU Integration and Drift   **Time:** ~15 minutes

## In Plain Words

A flat board carries a tilt sensor. Adding up the gyro's readings follows quick tilts smoothly but drifts. The accelerometer gives the tilt from gravity but jitters. A complementary filter takes quick changes from the gyro and the slow average from the accelerometer.

## Key Terms

- **Gyro**: measures turning speed. Adding its readings up gives a smooth angle that drifts.
- **Accelerometer**: feels gravity, so it gives tilt directly, but jitters.
- **Time constant (`tau`)**: how long the gyro is trusted before the accelerometer takes over.
- **Crossover**: the speed of change, in cycles per second (Hz), where gyro and accelerometer count equally.
- **Bias**: a small steady sensor error.

## The Problem

A robot must balance upright. Tilt from its accelerometer alone jitters, so the balance code shakes. The integrated gyro is smooth but creeps off until the robot thinks it leans while standing straight.

## The Concept

The last tilt was 0.10 rad. Now 0.01 s has passed. The gyro says 0.5 rad/s, the accelerometer says the tilt is 0.20. With `tau` = 0.4 s:

```text
gyro's share = 0.4 / (0.4 + 0.01) = 0.976
accelerometer's share = 1 - 0.976 = 0.024

gyro path = 0.10 + 0.5 x 0.01 = 0.105
new tilt = 0.976 x 0.105 + 0.024 x 0.20
         = 0.107
```

Each step mostly follows the gyro. The accelerometer's small pulls add up and stop the drift.

![Two sensors](../assets/diagram-comp-split.png)

*Yellow: the sensors. Purple: the gyro's fast changes and the accelerometer's slow average. Green: the tilt.*

How long to trust the gyro? Gyro error 0.01 rad/s leaves a lean, jitter 0.05 rad a shake (rad, 0.01 s steps):

```text
tau       lean     shake
0.05 s    0.0005   0.015
0.4 s     0.004    0.0056
2 s       0.02     0.0025
```

The middle is best.

![Tuning tau](../assets/diagram-comp-tau.png)

*Red: too small shakes, too large leans. Green: in between.*

[![Three filters](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue, left: `tau` too small, the board shakes. Blue, right: too large, it leans. Green: the best one. Errors are exaggerated.*

![Error against tau](../assets/fig-tau-tradeoff.png)

*Blue: the calculated error, lowest at 0.40 s (green). Orange dots: the simulation.*

![Estimates and crossover](../assets/fig-tilt-estimates.png)

*Left: accelerometer (orange), gyro (blue), both together (green), truth (dashed). Right: each sensor's share for slow and fast changes; they cross at 0.40 Hz.*

<details><summary>The math (optional)</summary>

Each step is `theta = a (theta + gyro dt) + (1 - a) acc` with `a = tau / (tau + dt)`. The two shares always add up to 1, so a true tilt passes unchanged. They are equal at `1 / (2 pi tau)` Hz. The lean is `tau b`. The best value is `tau^3 = s^2 dt / (4 b^2)`, with bias `b` and jitter `s`.

</details>

## Build It

```python
# alpha(0.4, 0.01) -> 0.976       the gyro's share. The accelerometer gets the rest, 0.024
def alpha(tau, dt):
    return tau / (tau + dt)

# last tilt 0.10, gyro 0.5 rad/s, accelerometer 0.20, tau 0.4 -> 0.107
def complementary(gyro, acc, dt, tau, theta0=0.0):
    a, theta, out = alpha(tau, dt), np.full(gyro.shape[1], theta0, float), []
    for g, z in zip(gyro, acc):
        theta = a * (theta + g * dt) + (1 - a) * z
        out.append(theta)
    return np.array(out)

# lean and shake together: predicted_rmse(0.4, 0.01, 0.01, 0.05) -> 0.0068 rad
def predicted_rmse(tau, dt, bias, sig_a):
    a = alpha(tau, dt)
    return np.sqrt((tau * bias) ** 2 + sig_a**2 * (1 - a) / (1 + a))

# best_tau(0.01, 0.01, 0.05) -> 0.40 s
def best_tau(dt, bias, sig_a):
    return (sig_a**2 * dt / (4 * bias**2)) ** (1 / 3)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/04-complementary-filter -q
python3 phases/07-state-estimation/04-complementary-filter/code/main.py
```

## Use It

`imu_complementary_filter`, from `imu_tools` (a robot-software package for IMU data), combines gyro, accelerometer and optional magnetic readings.

Sources: imu_tools README, https://raw.githubusercontent.com/CCNYRoboticsLab/imu_tools/humble/README.md (2026-11-09).

## Ship It

`outputs/skill-complementary-filter-check.md` checks the time constant against the measured bias and noise.

## Exercises

1. `tau` is 0.09 s and a step is 0.01 s. What is the gyro's share?
2. The gyro's steady error is 0.02 rad/s and `tau` is 0.5 s. How large is the lean? What if you halve `tau`?
3. This prints the best `tau` for a jitter of `0.05` rad. Change it to `0.1`.

```bash
(cd phases/07-state-estimation/04-complementary-filter/code && python3 -c "from main import *; print(round(best_tau(0.01, 0.01, 0.05), 2))")
```

<details><summary>Answers</summary>

1. 0.09 / 0.10 = 0.9.
2. 0.5 x 0.02 = 0.01 rad, then 0.005. But the board shakes more.
3. From 0.4 to 0.63 s. A shakier accelerometer gets less trust.

Site mission: no. The error rises from 0.0068 to 0.0151 rad, because more jitter gets through.

</details>
