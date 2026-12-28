# IMU Integration and Drift

> Learn why a robot that adds up tiny sensor errors thinks it is rolling away while standing still.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A robot sits still, but its gyro reads a tiny turn that is not there. Adding them up, it thinks it is tilting. Its accelerometer also feels gravity, which the robot subtracts using its tilt. With the wrong tilt, a fake sideways push is left. Adding that up twice, it thinks it is rolling away.

## Key Terms

- **Gyro**: a sensor that measures how fast something turns.
- **Accelerometer**: measures push (acceleration), and also feels gravity.
- **IMU**: a motion sensor made of a gyro and an accelerometer.
- **Bias**: a small steady error that is always there.
- **Integrate**: add readings up over time, turning turn speed into angle or acceleration into speed.
- **Drift**: the slowly growing error that integrating a biased reading produces.

## The Problem

A robot stands still, yet its estimate says it turned and drifted away. Its sensors have tiny steady errors, and the robot adds them up as if they were real.

## The Concept

The robot stands still for 10 s. Each sensor reads a little too much:

```text
gyro, 0.01 rad/s too much:
  tilt error = 0.01 x 10 = 0.1 rad

accelerometer, 0.05 m/s^2 too much:
  speed error    = 0.05 x 10 = 0.5 m/s
  average speed  = 0.25 m/s
  position error = 0.25 x 10 = 2.5 m
```

The gyro error is added up once and grows steadily. The accelerometer's is added up twice: twice the time, four times the error.

![Drift orders](../assets/diagram-drift-orders.png)

*Yellow: the small steady error. Purple: adding up. Red: the result.*

![Noisy runs](../assets/fig-imu-drift.png)

*Thin lines: runs with random noise. Left: tilt. Right: position. Dashed: the calculation above.*

Worse, the two mix. The robot subtracts gravity with its wrong tilt:

```text
tilt error 0.1 rad
gravity left over: 9.81 x 0.1 = 0.98 m/s^2
```

That fake sideways push is about 20 times the accelerometer's own error.

![Gravity leak](../assets/diagram-gravity-leak.png)

*Yellow: the gyro error. Purple: wrong tilt, then a fake push. Red: the position error.*

[![Still robot slides](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green: the real robot, standing still. Amber: where it thinks it is. Red arrow: the fake push. The tilt is exaggerated.*

![The fast curve overtakes the slower one](../assets/fig-gravity-leak.png)

*Blue: the accelerometer error alone. Orange: the gyro error through gravity. Right: on stretched axes, crossing after 1.5 s.*

<details><summary>The math (optional)</summary>

A gyro bias `b` gives a tilt error `b t`. An accelerometer bias `a` gives `a t^2 / 2`. The leak `g sin(b t)`, about `g b t`, added up twice gives `g b t^3 / 6`: 16.4 m after 10 s. Random noise grows more slowly: `n` readings add up to `sqrt(n)` times one error.

</details>

## Build It

```python
# still robot, bias 0.01, no noise, 1000 steps of 0.01 s -> the angle ends at 0.1 rad
def gyro_angle(omega_true, bias, sigma, dt, rng, runs=1):
    omega_true = np.asarray(omega_true, float)[:, None]
    meas = omega_true + bias + sigma * rng.standard_normal((len(omega_true), runs))
    return np.cumsum(meas, axis=0) * dt                     # add up once

# still robot, bias 0.05, no noise, 10 s -> speed 0.5 m/s, position 2.5 m
def accel_position(a_true, bias, sigma, dt, rng, runs=1):
    a_true = np.asarray(a_true, float)[:, None]
    v = np.cumsum(a_true + bias + sigma * rng.standard_normal((len(a_true), runs)), axis=0) * dt
    return v, np.cumsum(v, axis=0) * dt                     # add up twice

# leaked_position(0.01, 1000, 0.01) -> ends at 16.4 m
def leaked_position(bias_g, steps, dt):
    t = dt * np.arange(1, steps + 1)
    fake_a = G * np.sin(bias_g * t)                         # the wrong tilt lets gravity in
    return np.cumsum(np.cumsum(fake_a) * dt) * dt
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/03-imu-integration-and-drift -q
python3 phases/07-state-estimation/03-imu-integration-and-drift/code/main.py
```

## Use It

`imu_filter_madgwick`, from `imu_tools` (a robot-software package for IMU data), combines gyro and accelerometer readings.

Sources: imu_tools README, https://github.com/CCNYRoboticsLab/imu_tools (2026-11-09).

## Ship It

`outputs/skill-imu-drift-check.md` estimates how long an IMU-only estimate stays usable.

## Exercises

1. A gyro reads 0.002 rad/s too much. How large is the tilt error after 60 s?
2. An accelerometer reads 0.1 m/s^2 too much. How far off is the position after 4 s, and after 8 s?
3. In `code/main.py` change `dt, n = 0.01, 1000` to `dt, n = 0.01, 2000`, so it runs 20 s. How much does each error grow?

<details><summary>Answers</summary>

1. 0.002 x 60 = 0.12 rad.
2. The speed reaches 0.4 m/s, 0.2 on average, so 0.2 x 4 = 0.8 m. After 8 s the average speed is 0.4 m/s, so 0.4 x 8 = 3.2 m, four times as far.
3. The angle doubles to 0.2 rad, the position goes from 2.5 to 10 m (4 times) and the leak from 16.4 to 131 m (8 times).

Site mission: 0.02 x 10 = 0.2 rad, twice as much.

</details>
