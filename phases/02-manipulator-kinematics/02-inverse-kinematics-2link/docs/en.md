# Inverse Kinematics of a Two-Link Arm

> Learn how to find the joint angles that put an arm's hand on a point, or learn that it cannot reach.

**Type:** Build   **Prerequisites:** 01/02 Forward Kinematics, 02/01 DH vs URDF Origins   **Time:** ~15 minutes

## In Plain Words

A desk arm has two links, and its hand must touch a ball. Base, elbow and ball form a triangle. The elbow can sit on either side, so there are two ways to reach.

Past full stretch nothing reaches. Inverse kinematics (IK) finds joint angles for a target; forward kinematics (FK) checks them.

## Key Terms

- **Inverse kinematics (IK)**: finding joint angles that put the hand on a target.
- **Elbow down / elbow up**: the two arm shapes that reach the same target.
- **Law of cosines**: a rule that gives a triangle's angle from its three side lengths.
- **Reach band**: the ring of targets the arm can touch: no closer than the difference of the two link lengths and no farther than their sum.
- **Not-a-number (`nan`)**: what a calculation gives when it has no answer, such as asking for the angle whose cosine is 2.
- **Tolerance**: a tiny allowed error, so rounding noise is not treated as a failure.

## The Problem

You ask a robot arm to touch a point, and the math fails with `nan`, or the arm folds the wrong way. A solver that hides an out-of-reach target sends the arm to the wrong place.

## The Concept

The triangle's sides are two links and the distance to the ball. The law of cosines turns them into the elbow angle, 0 when straight.

Both links 1 m, ball at (1, 1):

```text
distance squared: 1 x 1 + 1 x 1 = 2

cos(elbow) = (2 - 1 x 1 - 1 x 1)
             / (2 x 1 x 1)
           = 0 / 2 = 0
elbow = 90 or -90 degrees
```

![IK as a triangle](../assets/diagram-triangle.png)

*Follow the numbers. Blue: the ball. Purple: the calculations. Yellow: two answers.*

Walk along both arms to check:

```text
elbow down: shoulder 0, elbow 90
(1, 0) + (0, 1) = (1, 1)

elbow up: shoulder 90, elbow -90
(0, 1) + (1, 0) = (1, 1)
```

[![Elbows follow a circling target](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: elbow down. Green: elbow up. The distance (black) stays the same, so the elbow angles do too.*

The reach band, checked first:

```text
links 0.5 and 0.4
farthest: 0.5 + 0.4 = 0.9
nearest:  0.5 - 0.4 = 0.1
```

![Reach check and FK check](../assets/diagram-decision.png)

*Yellow: the reach check. Red: refuse. Purple: two answers. Green: FK must land on the ball.*

![Two elbows and the reach limit](../assets/fig-two-elbows.png)

*Blue: elbow down. Orange: elbow up. Right: as the target slides outward both answers merge. Gray: out of reach.*

<details><summary>The math (optional)</summary>

`cos q2 = (r² - L1² - L2²) / (2 L1 L2)` (Craig, ch. 4). `q1` is the direction to the ball minus the triangle's angle at the base. For links 0.5 and 0.4 m and target (0.6, 0.3) m, `cos q2 = 0.1` and `q2 = ±1.47` rad (84°).

</details>

## Build It

The heart of `ik()`: links `l1` and `l2`, ball `(x, y)`.

```python
c2 = (x * x + y * y - l1 * l1 - l2 * l2) / (2 * l1 * l2)  # links 1 and 1, ball (1, 1): (2 - 1 - 1) / 2 = 0
if abs(c2) > 1 + tol:                                     # tol: a tiny allowance for rounding, 1e-9
    raise ValueError(f"unreachable: |p| = {np.hypot(x, y):.4f} m, reachable band is {abs(l1 - l2):.4f} to {l1 + l2:.4f} m")
c2 = np.clip(c2, -1.0, 1.0)                               # 1.0000000001 becomes 1
s2 = np.sqrt(1 - c2 * c2) * (1 if elbow == "down" else -1)   # the sign picks the elbow: 1 or -1
q2 = np.arctan2(s2, c2)                                   # 90 or -90 degrees, in radians
q1 = np.arctan2(y, x) - np.arctan2(l2 * s2, l1 + l2 * c2)    # down: 45 - 45 = 0.  up: 45 + 45 = 90 degrees
```

A test sends 200 targets through IK and back through FK, for both elbows.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/02-inverse-kinematics-2link -q
python3 phases/02-manipulator-kinematics/02-inverse-kinematics-2link/code/main.py
```

## Use It

Bigger arms use numerical solvers (lesson 20). Check one against this formula.

## Ship It

`outputs/skill-ik-answer-check.md` checks every IK answer before it moves the arm.

## Exercises

1. Links of 3 m and 4 m, ball 5 m away. What is the elbow angle?
2. Links of 3 m and 1 m. Can the hand touch a ball 1 m away? And one 4 m away?
3. In `code/main.py`, change `(0.6, 0.3)` to `(0.5, 0.4)`. What are the shoulder and elbow angles with the elbow down?

<details><summary>Answers</summary>

1. (25 - 9 - 16) / 24 = 0, so 90 or -90 degrees.
2. 1 m: no, the nearest is 3 - 1 = 2 m. 4 m: yes, at full stretch, with one answer.
3. The first link lies along x and the second points up: 0 and 90 degrees, printed as [0. 1.5708] in radians. Put the target back afterwards.

Site mission: both give 0 and 0. At full stretch the two elbows merge into one straight arm. A -0. is also 0.

</details>
