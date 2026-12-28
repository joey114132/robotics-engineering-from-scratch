# Hand-Eye Calibration

> Learn how to find where a camera is mounted on a robot's hand, and why the arm must turn about different axes.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A camera is bolted to a robot arm's hand. The arm must know where the camera sits on the hand, called X. Turn the hand about more than one line (axis). With one axis, a camera slid along that line sees the same thing, so part of its place stays unknown.

## Key Terms

- **Hand-eye calibration**: finding where a camera sits on the robot's hand (its gripper).
- **Rotation axis**: the line a rotation spins about.
- **Translation**: a straight-line shift, as opposed to a turn.
- **Transform (`X`)**: how the camera is turned and shifted relative to the gripper.
- **Spread**: how far apart the motions' axes point. Its warning number, second singular value over first, nears zero when axes are parallel.

## The Problem

A camera on a robot's hand sees a cup ahead, yet the gripper misses it, because where the camera sits is unknown.

## The Concept

Watch the camera as the hand turns. That tells where it sits, but one kind of turn is not enough:

```text
the camera is 0.05 m out from the turning axis
a quarter turn about that upright axis:
  at height 0.08:  (0.05, 0) to (0, 0.05)
  at height 0.18:  (0.05, 0) to (0, 0.05)
```

The same move, so the height stays hidden. Now a quarter turn about the level axis toward the camera:

```text
height 0.08:  0.08 m sideways, 0.08 m down
height 0.18:  0.18 m sideways, 0.18 m down
```

Now they differ. So turn about two axes or more.

[![Arm spinning, two cameras](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Black: the real camera. Blue: one 0.1 m higher. About the upright axis both draw the same circle.*

![How the hand's motion and the camera's motion are linked](../assets/diagram-handeye-setup.png)

*Blue: the hand's move, from the joints. Yellow: the same move, from the camera. Red: the unknown place `X`. Purple: the rule that links them.*

![Rotation first, then shift](../assets/diagram-handeye-solve.png)

*Blue: the turning axes. Purple: line them up for the camera's turn. Green: then its place. Red: with parallel axes, part of both stays hidden.*

![Error against axis spread](../assets/fig-handeye-spread.png)

*Left: error in turn (blue, degrees) and place (orange, mm). Both fall as the axes spread apart. Right: a warning number near zero shows the problem beforehand.*

<details><summary>The math (optional)</summary>

The rule is `A X = X B`. Turn: `log(R_A) = R_X log(R_B)`, solved with an SVD, which lines up two sets of axes. Place: `(R_A - I) t_X = R_X t_B - t_A`. If every axis is `z`, then `R_A - I` sends `z` to zero, so moving `t_X` along `z` changes no equation.

</details>

## Build It

```python
# a quarter turn about z -> [0, 0, 1.57]      axis times angle, in rad
def log_rot(R):
    th = np.arccos(np.clip((np.trace(R) - 1) / 2, -1, 1))
    if th < 1e-12:
        return np.zeros(3)
    return th / (2 * np.sin(th)) * np.array([R[2, 1] - R[1, 2], R[0, 2] - R[2, 0], R[1, 0] - R[0, 1]])

# As: how the hand moved, Bs: how the camera moved -> X, and the warning numbers s
def solve_hand_eye(As, Bs):
    if len(As) < 2:
        raise ValueError("need at least 2 motions")
    alpha = np.array([log_rot(A[:3, :3]) for A in As])      # turn axes, seen by the joints
    beta = np.array([log_rot(B[:3, :3]) for B in Bs])       # the same axes, seen by the camera
    U, s, Vt = np.linalg.svd(alpha.T @ beta)                # line them up: the camera's turn
    R = U @ np.diag([1, 1, np.linalg.det(U @ Vt)]) @ Vt
    M = np.vstack([A[:3, :3] - np.eye(3) for A in As])      # then its place, by least squares
    y = np.concatenate([R @ B[:3, 3] - A[:3, 3] for A, B in zip(As, Bs)])
    return make_T(R, np.linalg.lstsq(M, y, rcond=None)[0]), s
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/06-perception-and-calibration/04-hand-eye-calibration -q
python3 phases/06-perception-and-calibration/04-hand-eye-calibration/code/main.py
```

## Use It

`cv2.calibrateHandEye`, from the computer-vision library OpenCV, offers five methods and wants many more than 3 poses.

Sources: [OpenCV calibration module](https://docs.opencv.org/5.0/main_modules/calib.html) and [OpenCV 3.4.20 calib3d reference](https://docs.opencv.org/3.4.20/d9/d0c/group__calib3d.html), found by search 2026-11-09 (fetch returned HTTP 403).

## Ship It

`outputs/skill-hand-eye-check.md` checks motions for axis variety.

## Exercises

1. A camera sits 0.1 m out from an axis. The hand makes a half turn about it. How far does the camera move? Does its height matter?
2. You made 10 turns about one axis. Do 10 more about the same axis help?
3. In `code/main.py` change `spread, 0.2, 0.001` to `spread, 0.0, 0.0`, so nothing is noisy. Which row stays wrong?

<details><summary>Answers</summary>

1. 0.2 m, straight across the circle. The height does not matter, which is why it stays hidden.
2. No. They repeat the same clue. One turn about another axis helps more.
3. The first, spread 0: still 136 degrees and 121 mm off. The other two become exact.

Site mission: 3.78 degrees and 18.4 mm at spread 5. At 2 it is 9.36 degrees and 74.6 mm, already far better than 136 at 0.

</details>
