# Python Env and numpy

> See how a wrong unit or array shape quietly gives a wrong answer, and how to catch it.

**Type:** Build   **Prerequisites:** 00/06 Time Steps   **Time:** ~15 minutes

## In Plain Words

An arm's sensor reports the elbow angle as ninety. In degrees that is a quarter turn; in radians it is over fourteen turns. numpy, a Python add-on for grids of numbers, reads sin and cos angles as radians and never asks. So a wrong unit or array shape still runs. Only a check on the numbers as they arrive catches it.

## Key Terms

- **Radian**: an angle unit. One full turn is about 6.28.
- **Array shape**: how many rows and columns a grid of numbers has. Five points with x, y and z make 5 rows by 3 columns.
- **Rotation matrix**: the small table from lesson 5 that turns a point.
- **Transpose (`.T`)**: swap the rows and columns of a table, so its first row becomes its first column.
- **Guard**: a check on numbers as they arrive that stops bad ones with a clear error.
- **venv**: a private folder holding the Python add-ons for one project.

## The Problem

A robot arm's sensor says the elbow is at 90 degrees, and your code treats that number as radians. The hand ends up in the wrong place, with no error.

## The Concept

A robot does whatever its numbers say, so a wrong unit sends a real arm astray.

```text
the sensor says 90 (degrees)
the code reads 90 radians

one full turn = 6.283 radians
90 / 6.283 = 14 full turns and a bit
90 - 14 x 6.283 = 2.04 radians left
2.04 / 3.14 x 180 = 117 degrees

the arm should point at 90 degrees
the code says 117: 27 degrees off
```

![Degrees bug](../assets/diagram-degrees-bug.png)

*Yellow: the sensor (encoder). Left, no guard: a wrong number (red), silently. Right (green): the guard stops it first.*

![Wrong unit](../assets/fig-degrees-vs-radians.png)

*How far across a 0.4 m link's tip is. Left: right unit (blue), wrong unit (orange). Right: the gap, up to almost 80 cm.*

The guard's rule: a number above one full turn, 6.28, is probably degrees. A joint that spins freely needs a higher limit.

```text
[90, 45]    biggest 90    stopped
[1.5, 0.8]  biggest 1.5   allowed
```

Arrays have a trap too. numpy keeps each point as a row, so transpose the table first. Then multiply the point into each column and add.

```text
quarter turn R    transposed R.T
0  -1              0  1
1   0             -1  0

(1, 0) @ R
1 x 0 + 0 x 1  = 0
1 x -1 + 0 x 0 = -1    (0, -1) wrong way
(1, 0) @ R.T
1 x 0 + 0 x -1 = 0
1 x 1 + 0 x 0  = 1     (0, 1)  right
```

![Points are rows](../assets/diagram-shape-flow.png)

*In 3D. Green: the right way. Red: backward. Neither gives an error.*

[![Two arms turn](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green reaches the post with the amber ball. Blue skipped the transpose and swings away.*

<details><summary>The math (optional)</summary>

Turning one point is `R @ p`. For points stored as rows, the same turn is `points @ R.T`.

Shapes (3,) and (3, 1) combine into (3, 3) with no error: numpy stretches a length of 1 to match the other array (broadcasting).

</details>

## Build It

First time? Set up once, then skip `cd` in the pytest box.

```bash
# Install Python 3.10 or newer (python.org) and Git (git-scm.com) first.
git clone https://github.com/joey114132/robotics-engineering-from-scratch
cd robotics-engineering-from-scratch
python3 -m venv .venv          # a private folder for add-ons
. .venv/bin/activate           # turn it on again in every new terminal
pip install -r requirements.txt
# Windows: python -m venv .venv, then .venv\Scripts\activate, and type python for python3.
```

Two guards (`np` is numpy):

```python
def check_shape(x, shape, name="array") -> np.ndarray:   # check_shape([1, 2], (3,)) stops: expected shape (3), got 2
    a = np.asarray(x, dtype=float)
    if a.ndim != len(shape) or any(s is not None and s != n for s, n in zip(shape, a.shape)):
        want = ", ".join("N" if s is None else str(s) for s in shape)
        raise ValueError(f"{name}: expected shape ({want}), got {', '.join(map(str, a.shape))}")
    return a

def looks_like_degrees(q, limit: float = 2 * np.pi) -> bool:   # [90, 45] gives True, [1.5, 0.8] gives False
    return bool(np.max(np.abs(np.asarray(q, dtype=float))) > limit)
```

`joint_angles` runs both guards.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/07-python-env-and-numpy -q
python3 phases/00-start-here/07-python-env-and-numpy/code/main.py
```

## Use It

Put the unit in the name, such as `angle_rad`.

Sources: https://docs.python.org/3/library/venv.html (venv only), https://numpy.org/doc/stable/user/basics.broadcasting.html (broadcasting only).

## Ship It

`outputs/skill-numpy-robot-guards.md` reviews a robot script for missing guards.

## Exercises

1. The angles [30, 5, 2] are degrees. Does the guard stop them? What about [6, 5, 2], also degrees?
2. Work out (0, 1) @ R.T by hand.
3. In `code/main.py`, change `return p @ R.T` to `return p @ R`. What does the last printed line become?

<details><summary>Answers</summary>

1. It stops the first: 30 is above 6.28. It misses the second: 6 is below. The guard is a rule of thumb, so convert units where data enters.
2. 0 x 0 + 1 x -1 = -1 and 0 x 1 + 1 x 0 = 0, so (-1, 0).
3. The 1 becomes -1: the point turned the wrong way, with no error. Put `.T` back. (`6.12e-17` means almost 0.)

Site mission: [90, 45] stops with "q looks like degrees". [1.5, 0.8] prints `[1.5 0.8]`, since 1.5 is below 6.28.

</details>
