# Grasp Quality

> Learn how to tell whether a robot hand's grip will hold, and how much margin it has.

**Type:** Build   **Prerequisites:** 11/01 Contact Models   **Time:** ~15 minutes

## In Plain Words

Grasp quality asks whether fingertips can resist both a push and a twist. Pinch a small box between opposite fingertips. Slide one finger up, and the inward pushes now twist the box, no matter how hard you squeeze.

Friction, the grip between surfaces, lets a fingertip also push sideways, within a limit. If the pushes cannot cancel every outside push or twist, the grasp lacks force closure.

## Key Terms

- **Wrench**: a push and a twist packed together. In 2-D that is three numbers: push left-right, push up-down and twist.
- **Friction cone**: all the forces a fingertip can apply without slipping.
- **Convex hull**: the tight wrapping around a set of points.
- **Force closure**: the contacts can resist any outside push or twist.
- **Epsilon**: how far the grasp is from failing; zero means it fails.


## The Problem

Picture two fingers pinching a box. Slide one finger up and the box twists out, though both still grip.

## The Concept

Two fingers squeeze a box 2 wide with 10 N each. The right finger sits 0.4 higher, so the squeeze twists the box. Friction (0.3) twists back:

```text
twist from the squeeze:  10 x 0.4 = 4
friction, each finger:   0.3 x 10 = 3 N
its twist, 1 from the middle, two fingers:
                         2 x 3 x 1 = 6
4 is less than 6: it holds
```

At 0.8 higher the twist is 8, more than 6, and the box turns. Squeezing harder does not help: with 20 N it is 16 against 12.

[![Rising jaw](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: the gripper. Red: the twist on the box. The pale amber mark is the limit, 0.6; past it the box turns.*

For any grip, the program wraps all pushes and twists the fingers can make. If zero lies inside, they can cancel any load.

![From fingertip contacts to a closure test, step by step](../assets/diagram-closure-pipeline.png)

*Blue: the fingertip. Yellow: its extreme pushes. Purple: with their twists. Grey: the wrapping. Red: is zero inside? Green: it holds.*

![Without friction two fingertips cannot resist a twist](../assets/diagram-friction-needed.png)

*Red: no friction, a twist wins. Green: friction holds push and twist.*

![Gallery of grips; blue ones hold, orange ones do not](../assets/fig-grasp-gallery.png)

*Blue grips hold, orange ones do not. Wedges: the allowed pushes.*

![Grasp quality falls to zero as jaw offset grows](../assets/fig-epsilon-vs-offset.png)

*Orange, blue, grey: friction 0.2, 0.4, 0.6. The margin, epsilon, reaches zero at the dotted lines.*

<details><summary>The math (optional)</summary>

For a box of width `w` the grip holds while `offset < mu w`, here 0.3 x 2 = 0.6. Epsilon is the distance from zero to the nearest face of the convex hull, with each push scaled to 1.

</details>

## Build It

```python
# finger at (1, 0.4) pushing left, mu 0.3 -> its two extreme pushes: (-1, 0.3, 0.7) and (-1, -0.3, 0.1)
def contact_wrenches(points, normals, mu, rho=1.0):
    W = []
    for p, n in zip(np.asarray(points, float), np.asarray(normals, float)):
        n = n / np.linalg.norm(n)
        t = np.array([-n[1], n[0]])
        for s in (-1, 1):
            f = n + s * mu * t                                      # push in, plus friction one way or the other
            W.append([f[0], f[1], (p[0] * f[1] - p[1] * f[0]) / rho])  # left-right, up-down, twist
    return np.array(W)

# right finger 0.4 higher -> 0.067, 0.8 higher -> 0
def epsilon(W, tol=1e-9):
    W = np.asarray(W, float)
    if np.linalg.matrix_rank(W - W[0]) < 3:          # flat wrapping: nothing inside
        return 0.0
    h = []
    for i, j, k in itertools.combinations(range(len(W)), 3):
        n = np.cross(W[j] - W[i], W[k] - W[i])       # a plane through three of the points
        if np.linalg.norm(n) < tol:
            continue
        n = n / np.linalg.norm(n)
        d = n @ W[i]
        side = W @ n - d
        if np.all(side <= tol):                      # all points on one side: it is a face of the wrapping
            h.append(d)
        elif np.all(side >= -tol):
            h.append(-d)
    return float(max(min(h), 0.0)) if h else 0.0     # distance from zero to the nearest face
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/03-grasp-quality -q
python3 phases/11-contact-and-manipulation/03-grasp-quality/code/main.py
```

## Use It

With SciPy, run the same closure test another way and compare.

Sources: Lynch and Park, *Modern Robotics*, 2017, Sec. 12.2.3 (opened 2026-11-09).

## Ship It

`outputs/skill-grasp-closure-check.md` checks a grasp for closure and margin.

## Exercises

1. The friction is 0.5 and the finger sits 0.9 higher. Does the box, 2 wide, hold?
2. A box 4 wide has friction 0.3. How much higher may one finger sit?
3. In `code/main.py` change `(0.0, 0.4, 0.8)` to `(0.5, 0.6, 0.7)`. Which grips hold?

<details><summary>Answers</summary>

1. Yes. The limit is 0.5 x 2 = 1.0.
2. Less than 0.3 x 4 = 1.2. A wider box gives friction a longer lever.
3. Only 0.5, with epsilon 0.033. At 0.6 it is exactly 0.

Site mission: all three. The limit is now 1.2, and the margins are 0.39, 0.25 and 0.12.

</details>
