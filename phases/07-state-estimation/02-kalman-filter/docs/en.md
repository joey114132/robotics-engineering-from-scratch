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

You guess that the car is at 0 m, with doubt 4 (a spread of 2 m, squared). The sensor says 3 m. How far do you move?

```text
gain = doubt / (doubt + sensor noise)

good sensor, noise 4 (2 m squared):
  gain = 4 / (4 + 4) = 0.5
  new guess = 0 + 0.5 x 3 = 1.5 m
  new doubt = (1 - 0.5) x 4 = 2

poor sensor, noise 36 (6 m squared):
  gain = 4 / (4 + 36) = 0.1
  new guess = 0 + 0.1 x 3 = 0.3 m
  new doubt = (1 - 0.1) x 4 = 3.6
```

Either way the doubt gets smaller. Then the car drives on, the filter predicts the next place and adds some doubt, and repeats.

![One Kalman cycle](../assets/diagram-kalman-loop.png)

*Blue: the last guess. Purple: predict, doubt grows. Yellow: the reading. Green: correct with the gain.*

[![Same reading, two roads](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber pin: the same reading of 3 m on both roads. Blue: the poor sensor, the guess barely moves. Green: the good one, it moves halfway. The strip is the doubt.*

![The gain is a trust dial](../assets/diagram-kalman-trust.png)

*Top: a noisy sensor (red) gives a gain near 0. Bottom: an unsure model (blue) gives a gain near 1.*

![Estimate and measured error](../assets/fig-kalman-band.png)

*Left: readings (orange), guess (blue, with its doubt) and truth (dashed). Right: the raw error is 2 m (orange), the filter's about 1 m (blue dots), It claims the same (dashed): it is honest, or consistent.*

<details><summary>The math (optional)</summary>

The state `x` is `[position, velocity]`. Predict: `x = F x` and `P = F P F^T + Q`. Correct: `K = P H^T (H P H^T + R)^-1`, `x = x + K (z - H x)` and `P = (I - K H) P`. If the filter is honest, 95% of the errors stay inside two spreads.

</details>

## Build It

```python
# model() -> how x moves (F), what the sensor sees (H), and the two noises (Q, R = [[4]])
def model(dt=DT, sa=SA, r=R_STD):
    F = np.array([[1.0, dt], [0.0, 1.0]])           # new position = position + speed x dt
    G = np.array([[dt**2 / 2], [dt]])
    return F, np.array([[1.0, 0.0]]), sa**2 * G @ G.T, np.array([[r**2]])

# position only: gain([[4]], [[1]], [[4]]) -> [[0.5]]      gain([[4]], [[1]], [[36]]) -> [[0.1]]
def gain(P, H, R):
    return P @ H.T @ np.linalg.inv(H @ P @ H.T + R)

# readings -> the guesses and the doubt after each reading
def kalman(zs, **kw):
    F, H, Q, R = model(**kw)
    x, P = np.tile(X0[:, None], (1, zs.shape[1])), P0
    xs, Ps = [], []
    for k, z in enumerate(zs):
        if k:
            x, P = F @ x, F @ P @ F.T + Q           # predict: move the guess, add doubt
        K = gain(P, H, R)
        x = x + K @ (z[None, :] - H @ x)            # correct: guess + K x surprise
        P = (np.eye(2) - K @ H) @ P                 # less doubt after a reading
        xs.append(x)
        Ps.append(P)
    return np.array(xs), np.array(Ps)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/02-kalman-filter -q
python3 phases/07-state-estimation/02-kalman-filter/code/main.py
```

## Use It

`robot_localization`, a robot-software package, ships `ekf_localization_node`, an extended Kalman filter.

Sources: robot_localization state estimation nodes, https://docs.ros.org/en/melodic/api/robot_localization/html/state_estimation_nodes.html (2026-11-09).

## Ship It

`outputs/skill-kalman-filter-check.md` reviews a filter for mistakes in `Q`, `R` and `P`.

## Exercises

1. The guess is 10 m with doubt 9. A sensor with noise 1 says 12 m. What are the gain, the new guess and the new doubt?
2. After The Concept's good sensor (doubt 2, noise 4), driving on adds 2 to the doubt. What is the gain at the next reading?
3. In `code/main.py` change `kalman(zs)` to `kalman(zs, r=0.2)`, so the filter trusts the sensor too much. Is it still honest?

<details><summary>Answers</summary>

1. 9 / 10 = 0.9, then 10 + 0.9 x 2 = 11.8 m, and 0.1 x 9 = 0.9.
2. The doubt is 2 + 2 = 4, so the gain is 4 / 8 = 0.5 again.
3. No. It claims 0.16 m, but its real error is 1.47 m.

Site mission: the rmse gets worse, from 1.05 to 1.37 m, and the claim of 2.45 m is too large. The filter is too modest.

</details>
