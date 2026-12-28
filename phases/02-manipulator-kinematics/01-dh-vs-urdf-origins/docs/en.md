# DH Tables vs URDF Origins

> Learn why a robot-arm table copied from a book can give wrong positions with no warning.

**Type:** Build   **Prerequisites:** 01/02 Forward Kinematics   **Time:** ~15 minutes

## In Plain Words

A DH table lists how each link of a desk arm sits on the one before it. There are two rules for reading it, called conventions: slide then turn, or turn then slide.

With the elbow straight both put the hand in the same place. Bend it and the hands part, with no error message.

## Key Terms

- **DH table**: a Denavit-Hartenberg table, one row of four numbers (two lengths and two angles) per joint, describing an arm.
- **Convention**: an agreed rule for reading a table. Two conventions can read the same numbers differently.
- **Twist (`alpha`)**: how far the line the next joint turns about is tilted compared with this one's.
- **Forward kinematics (FK)**: computing where the hand is from the joint angles.
- **Joint offset (URDF origin)**: in the robot description file, how far a joint sits from the part before it and how much it is turned.
- **Zero pose**: the arm with every joint angle at 0.

## The Problem

You copy a robot arm's DH table from a textbook. The zero pose looks right. Later the arm misses its target at most other poses, with no error.

## The Concept

A 0.4 m link with a 0.3 m tool on the end:

```text
row   a (slide)  alpha  d  theta (turn)
1     0          0      0  shoulder
2     0.4        0      0  elbow

Craig's way:  row i holds a(i-1), alpha(i-1),
              the link before joint i
standard way: row i holds a(i), alpha(i),
              the link after joint i
this table is written Craig's way
```

Shoulder 0, elbow bent 90 degrees, straight up. Follow row 2, then the tool.

```text
slide, then turn (Craig)
slide 0.4 along x      (0.4, 0)
turn to face up        (0.4, 0)
tool 0.3 upward        (0.4, 0.3)  right

turn, then slide (standard)
turn to face up        (0, 0)
slide 0.4 upward       (0, 0.4)
tool 0.3 upward        (0, 0.7)    wrong
```

[![Shoulder turn, then elbow bend](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green reads the table correctly, blue wrongly. The amber ball is the right spot.*

![Silent failure path](../assets/diagram-silent-wrong.png)

*Blue: the table. Purple: the wrong reader. Yellow: no error. Green: the zero pose matches. Red: a bent elbow misses.*

![Wrong convention against right](../assets/fig-wrong-convention.png)

*Left: right reading (blue), wrong reading (dashed orange). Right: the error is 0 at the zero pose, then grows.*

A URDF file needs no such rule: each joint has a position (xyz) and a turn (rpy) from its parent, then the axis it turns about.

![One arm, three descriptions](../assets/diagram-three-ways.png)

*Blue: one arm. Purple: three ways to write it. Green: one hand position.*

<details><summary>The math (optional)</summary>

Craig's way is in ch. 3, sec. 3.4. `d` slides along the joint's own axis.

</details>

## Build It

The same four moves in a different order.

```python
def dh_craig(a, alpha, d, th):   # slide a, then turn th. dh_craig(0.4, 0, 0, np.pi / 2) ends at (0.4, 0)
    return rx(alpha) @ tr(a, 0, 0) @ rz(th) @ tr(0, 0, d)

def dh_standard(a, alpha, d, th):   # turn th, then slide a. The same numbers end at (0, 0.4)
    return rz(th) @ tr(0, 0, d) @ tr(a, 0, 0) @ rx(alpha)

def fk_dh(rows, q, convention, base=None, tool=None):   # walks the table row by row and returns the hand's pose
    step = {"craig": dh_craig, "standard": dh_standard}[convention]   # you choose; nothing checks the choice
    T = np.eye(4) if base is None else base
    for (a, al, d, th), qi in zip(rows, q):
        T = T @ step(a, al, d, th + qi)
    return T if tool is None else T @ tool
```

`craig_to_standard()` and `craig_to_urdf()` in the same file convert a Craig table.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/01-dh-vs-urdf-origins -q
python3 phases/02-manipulator-kinematics/01-dh-vs-urdf-origins/code/main.py
```

## Use It

Compare a datasheet's DH table with the URDF file at five random poses.

## Ship It

`outputs/skill-dh-convention-check.md` checks any DH table you did not derive.

## Exercises

1. Shoulder at 90 degrees, elbow at 0. Where does each reader put the hand?
2. A real arm has its shoulder at 0 and its elbow at -90 degrees, straight down. Its hand is at (0.4, -0.3). Which reader is right?
3. In `code/main.py`, change `q = [0.5, 0.8]` to `q = [0.0, np.pi]`. The elbow folds right back. Where are the two hands?

<details><summary>Answers</summary>

1. Both say (0, 0.7). The shoulder alone never shows the mistake.
2. Slide, then turn: (0.4, 0) and 0.3 down. The other reader says (0, -0.7).
3. `craig`: 0.4 - 0.3 gives (0.1, 0). `wrong`: -0.4 - 0.3 gives (-0.7, 0). Read a number like 3.7e-17 as 0. Put the line back afterwards.

Site mission: no. With both angles at 0, all three lines print [0.7 0. ].

</details>
