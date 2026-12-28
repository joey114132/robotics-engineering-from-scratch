# Extended Kalman Filter

> Learn how a robot that drives in curves tracks its position, and why a wrong start can leave it confidently wrong.

**Type:** Build   **Prerequisites:** 07/02 Kalman Filter   **Time:** ~15 minutes

## In Plain Words

A robot drives along a curved path and measures how far a post is. A filter, the program that tracks where the robot is, pretends a short piece of that curve is straight. This works only near where the robot really is. Far off, the filter still says it is nearly sure while its real error grows.

## Key Terms

- **EKF**: extended Kalman filter, a program that tracks where the robot is, using a straight-line rule at its current guess.
- **Linearise**: replace a curve by its straight-line approximation at one point.
- **Heading**: the direction the robot faces.
- **Jacobian (`F`, `H`)**: a table of slopes. It says how much the filter's prediction changes when the robot's position and heading change a little.
- **Landmark**: a post at a known place that the robot measures. A bearing (direction) difference is wrapped into -180° to 180°, so 359° means -1°.
- **NEES**: a score for whether the filter's doubt matches its real error. An honest filter scores about 3 here, one per value it tracks.

## The Problem

A robot on a curved path tracks itself with one post as a landmark. Its heading guess starts wrong, and the filter drifts away while saying it is nearly sure.

## The Concept

A robot drives 1 m with heading h and ends sin(h) metres to the side, a curve. A Kalman filter (lesson 45) needs a straight line, so take the one that touches at h = 0:

```text
true: sin(h)      straight line: h

heading 0.1 rad:  true 0.0998 m, line 0.1 m
                  fine
heading 1 rad:    true 0.84 m, line 1 m
                  0.16 m wrong
```

The line is good only near that point. The EKF draws a new one at its guess every step, so a bad guess gives a bad line.

![One EKF cycle](../assets/diagram-ekf-loop.png)

*Blue: the guess. Purple: slopes, then predict. Green: correct.*

![Bad linearisation feeds itself](../assets/diagram-ekf-spiral.png)

*Red: a wrong heading makes the guess ever worse. Yellow: yet the filter feels sure.*

Is the filter honest?

```text
score = (real error / claimed error)^2

real 0.2 m, claimed 0.2 m: 1 x 1 = 1, honest
real 1 m, claimed 0.2 m:   5 x 5 = 25, unsafe
```

This is NEES. An honest filter averages 1 per tracked value, so 3 here.

[![One post, four posts](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Grey: the real robot. Blue: one post, green: four. White ring: doubt. Amber: measurements. Both start wrong; blue ends far off.*

![NEES against heading error](../assets/fig-ekf-run.png)

*Left: truth (grey), EKF (blue), wheels only (orange). Right: the score with one post (orange) and four (blue).*

<details><summary>The math (optional)</summary>

The motion is `f(x, u)` and the measurement `h(x)`. Their slopes at the guess are the Jacobians `F` and `H`. Then it is the Kalman filter again: `P = F P F^T + Q`, `K = P H^T (H P H^T + R)^-1`. The full score is `e^T P^-1 e`.

</details>

## Build It

```python
def wrap(a):                                        # 359 degrees -> -1 degree (in rad)
    return (a + np.pi) % (2 * np.pi) - np.pi

# robot (0, 0) facing 0, post at (4, 0) -> distance 4, direction 0
def h(x, lm):
    d = lm - x[:2]
    return np.array([np.hypot(*d), wrap(np.arctan2(d[1], d[0]) - x[2])])

# the same robot and post -> slopes [[-1, 0, 0], [0, -0.25, -1]]
def jac_h(x, lm):
    dx, dy = lm - x[:2]
    q = dx * dx + dy * dy
    r = np.sqrt(q)
    return np.array([[-dx / r, -dy / r, 0.0], [dy / q, -dx / q, -1.0]])

def predict(x, P, u, dt=DT):                        # move the guess, add doubt
    G = np.array([[dt * np.cos(x[2]), 0], [dt * np.sin(x[2]), 0], [0, dt]])
    F = jac_f(x, u, dt)                             # slopes at the guess
    return f(x, u, dt), F @ P @ F.T + G @ np.diag([SV**2, SW**2]) @ G.T

def update(x, P, z, lm, R=R):                       # correct with one post
    H = jac_h(x, lm)                                # slopes at the guess
    K = P @ H.T @ np.linalg.inv(H @ P @ H.T + R)
    y = z - h(x, lm)
    y[1] = wrap(y[1])
    I_KH = np.eye(3) - K @ H
    return x + K @ y, I_KH @ P @ I_KH.T + K @ R @ K.T
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/05-extended-kalman-filter -q
python3 phases/07-state-estimation/05-extended-kalman-filter/code/main.py
```

## Use It

`robot_localization`, a robot-software package, ships `ekf_node`.

Sources: robot_localization state estimation nodes, https://docs.ros.org/en/melodic/api/robot_localization/html/state_estimation_nodes.html (2026-11-09), and the `ekf_node` target in its `CMakeLists.txt`, https://github.com/cra-ros-pkg/robot_localization (2026-11-10).

## Ship It

`outputs/skill-ekf-consistency-check.md` reviews an EKF for overconfidence.

## Exercises

1. The heading is 0.3 rad, sin(0.3) = 0.296. How wrong is the line?
2. A filter claims 0.1 m of error, but it is 0.3 m. What is the score?
3. In `code/main.py` change `+ G @` to `+ 4 * G @`, which adds too much doubt. What is the four-post score?

<details><summary>Answers</summary>

1. 0.3 - 0.296 = 0.004 m, only 4 mm.
2. 3 x 3 = 9, too sure.
3. Below 3: from 3.0 to 2.4 with a right heading. The filter is now too modest.

Site mission: at heading offset 0.6 two posts stay at 3.0 and one climbs to 25.2. A second post is enough here.

</details>
