# Turning a Point

> Learn how to turn a point around the origin by an angle, first with plain math, then with a small table of numbers.

**Type:** Learn   **Prerequisites:** 00/04 Joints and Links   **Time:** ~15 minutes

## In Plain Words

Lay a pen flat on a table with one end under your fingertip, then spin it. Every point on the pen travels along a circle around your fingertip. Its distance from the fingertip never changes.

Turning a point works the same way. Your fingertip is the origin, the spot everything turns around. The point swings around it by some angle and stays just as far away.

## Key Terms

- **Origin**: the spot (0, 0) that places are measured from. Here everything also turns around it.
- **Rotate**: turn a point around the origin by an angle.
- **Counter-clockwise**: turning against the hands of a clock. A positive angle turns this way, and a minus sign turns the other way.
- **Rotation matrix**: a table of four numbers, made from an angle, that turns a point when you multiply the two.
- **At sign (`@`)**: the symbol that multiplies a table by a point in numpy, a Python add-on for tables of numbers.

## The Problem

A drone spins in place to face a new way. A marker in front of its nose must spin with it. Where is the marker after the turn?

## The Concept

Drones, arm joints and turning cameras all use this one move.

![Turning a point](../assets/diagram-turn-point.png)

*Blue: the point before. Purple: a quarter turn. Green: the point after, straight up.*

The recipe needs only cos and sin of the angle, from lesson 4. Write them as a table.

```text
any angle      90 degrees (cos 0, sin 1)
cos  -sin      0  -1
sin   cos      1   0
```

Each row makes one new number: multiply, then add.

```text
turn (1, 0) by 90 degrees
across: 0 x 1 + -1 x 0 = 0
up:     1 x 1 +  0 x 0 = 1
new point: (0, 1)

turn (2, 1) by 90 degrees
across: 0 x 2 + -1 x 1 = -1
up:     1 x 2 +  0 x 1 = 2
new point: (-1, 2)
```

![The recipe as a table](../assets/diagram-turn-table.png)

*The angle (blue) makes the table (purple). Table `@` point (purple) gives the turned point (green).*

The distance from the origin stays the same.

```text
squares, as in lesson 2
(2, 1):   4 + 1 = 5
(-1, 2):  1 + 4 = 5
```

![A point swings around a circle at constant distance](../assets/fig-turn-circle.png)

*Left: the start (blue) and the same point after bigger turns (orange). Right: the flat line is the distance, always 1.*

Turns add up: 20 degrees, then 55, is one turn of 75.

[![Drone turning](../assets/clip.jpg)](../assets/clip.mp4)

*The amber ball stays in front of the turning drone's nose. The faint ball marks the start.*

<details><summary>The math (optional)</summary>

A point (`x`, `y`) turned by angle `a` lands at (`x cos a - y sin a`, `x sin a + y cos a`).

</details>

## Build It

New to Python? Skip the code; the quiz does not need it.

```python
import math

import numpy as np

def rotate(point, angle):   # rotate((2, 1), math.radians(90)) gives about (-1, 2)
    x, y = point
    c, s = math.cos(angle), math.sin(angle)
    return x * c - y * s, x * s + y * c

def rotation_table(angle):   # 90 degrees (in radians) gives about [[0, -1], [1, 0]]
    c, s = math.cos(angle), math.sin(angle)
    return np.array([[c, -s], [s, c]])

def rotate_with_table(point, angle):   # the same answer as rotate, with the table doing the work
    return tuple(rotation_table(angle) @ np.asarray(point, dtype=float))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/05-turning-a-point -q
python3 phases/00-start-here/05-turning-a-point/code/main.py
```

This program needs numpy; lesson 7 installs it.

## Use It

numpy's `@` does every multiply and add, so `table @ point` is one line.

Sources: https://numpy.org/doc/stable/reference/generated/numpy.matmul.html (the `@` operator only).

## Ship It

`outputs/skill-rotation-check.md` is a checklist for checking a rotation.

## Exercises

1. Turn (0, 1) by 90 degrees with the table. Where does it land?
2. Turn (2, 1) by 90 degrees four times. Write down every stop.
3. For -90 degrees, cos is 0 and sin is -1. Write the table and turn (1, 0).

<details><summary>Answers</summary>

1. (-1, 0). Across: 0 x 0 + -1 x 1 = -1. Up: 1 x 0 + 0 x 1 = 0.
2. (-1, 2), (-2, -1), (1, -2), (2, 1). Four quarter turns make one full turn, so it is back at the start.
3. The rows are 0, 1 and -1, 0. The point lands at (0, -1), straight down: a minus angle turns clockwise.

To check one, change `90` (line 25) and `(1.0, 0.0)` (lines 26 and 27) in `code/main.py`, then put them back.

Site mission: (-1, 0), straight across on the other side.

</details>
