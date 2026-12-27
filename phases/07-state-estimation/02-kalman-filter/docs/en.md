# Kalman Filter

> Learn how to blend a noisy sensor with a motion prediction into a steadier estimate.

**Type:** Build   **Prerequisites:** 07/01 Bayes Filter   **Time:** ~15 minutes

## In Plain Words

A car's position sensor is off by a couple of metres. You also roughly know its speed. If the sensor is very jumpy (noisy), move your estimate only a little toward its report. If your prediction is shakier, move more.

## Key Terms

- **State (`x`)**: the numbers the filter tracks, here position and velocity.
- **Covariance (`P`)**: how unsure the estimate is: the spread squared. A reading shrinks it by an amount the noise sizes set, not the number read.
- **Kalman gain (`K`)**: how far the estimate moves toward a new reading, from 0 (ignore it) to 1 (trust it fully).
- **Process noise (`Q`)**: doubt added each step because the real motion may differ from the rule the filter uses to predict.
- **Measurement noise (`R`)**: how jumpy the sensor is, as the spread of its error squared.
- **Innovation**: the surprise, the reading minus what the filter expected.

## The Problem

A robot's position sensor is off by about 2 m on every reading, so on a plot the robot jitters. Averaging removes the jitter but shows every turn late.

## The Concept

A robot needs a position it can trust more than any single sensor reading.

![One Kalman cycle](../assets/diagram-kalman-loop.png)

*Predict with the model, then correct with the reading.*

A Kalman filter keeps its best guess and how unsure it is. Each cycle it predicts where the robot should be, using its model (a rule for how the robot moves), which adds doubt. Then it moves the guess toward the sensor reading by an amount called the gain. For a position sensor the gain is `P / (P + R)`. An honest (consistent) filter reports about as much error as it really has. An over-confident one reports less. After each correction the filter is less unsure.

[![Same reading, two roads](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue road: noisy sensor, the estimate (the pin) barely moves. Green road: it moves halfway.*

![The gain is a trust dial](../assets/diagram-kalman-trust.png)

*Noisy sensor: small gain. Shaky model: large gain.*

![Estimate and measured error](../assets/fig-kalman-band.png)

*Left: the estimate stays inside its uncertainty band. Right: over many runs the error settles near half the raw error.*

<details><summary>The math (optional)</summary>

The state `x` is `[position, velocity]`, and 2 m of doubt is `P = 4`. Predict: `x = F x` and `P = F P F^T + Q` (`F` is one step of motion). A reading `z = H x + noise` sees only the position. Correct: `x = x + K (z - H x)`, with the best `K = P H^T (H P H^T + R)^-1`, and `P = (I - K H) P`. For position alone, `K = P / (P + R)`. From 0 with `P = 4` and a reading of 3 m, `R = 4` gives `K = 0.5`: the estimate moves 1.5 m and `P` falls to 2. A sensor with 6 m of noise has `R = 36`, so `K = 4 / 40 = 0.1` and it moves only 0.3 m. Over 4000 runs the error settles near 1.0 m, not 2.0 m, and 95% of errors fall inside 2 sigma.

</details>

## Build It

```python
def gain(P, H, R):
    return P @ H.T @ np.linalg.inv(H @ P @ H.T + R)

x, P = F @ x, F @ P @ F.T + Q        # predict
K = gain(P, H, R)
x = x + K @ (z[None, :] - H @ x)     # update
P = (np.eye(2) - K @ H) @ P
```

Tests check that no other gain leaves less doubt and that 95% of errors fall within two claimed spreads (2 sigma).

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/02-kalman-filter -q
```

## Use It

`robot_localization`, a robot-software package, ships `ekf_localization_node`, an extended Kalman filter.

Sources: robot_localization state estimation nodes, https://docs.ros.org/en/melodic/api/robot_localization/html/state_estimation_nodes.html (2026-11-09).

## Ship It

`outputs/skill-kalman-filter-check.md` reviews a filter for mistakes in `Q`, `R` and `P`.

## Exercises

1. Double the sensor noise and predict whether the settled uncertainty rises or falls.
2. Make the filter think the sensor is ten times better than it is: use `kalman(zs, r=0.2)`.
3. Set the motion noise to zero and watch the gain shrink.
