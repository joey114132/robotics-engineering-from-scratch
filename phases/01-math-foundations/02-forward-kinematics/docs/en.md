# Forward Kinematics

> Learn how to turn a robot arm's joint angles into the position of its hand.

**Type:** Build   **Prerequisites:** 01/01 Rotations and SE(3)   **Time:** ~15 minutes

## In Plain Words

A desk arm has motors at the shoulder and the elbow. Forward kinematics follows the turns from base to hand. Each link points in a direction set by all the joint angles before it. Step along each link that way, add the steps, and you know where the tip lands.

## Key Terms

- **Link**: the rigid bar between two joints.
- **Joint angle (`q`)**: how far a joint is turned from the position where its angle is 0.
- **Forward kinematics (FK)**: finding where the tip is from the joint angles.
- **Tip pose**: where the end of the arm is and which way it points.
- **Workspace**: every place the tip can reach.

## The Problem

You tell a robot arm to put its hand at one spot, but its motors only know joint angles. Your code must work out where the hand ends up for a given set of angles.

## The Concept

A robot must know where its own hand is. Start at the base, turn by each joint's angle, step along each link.

![Turn, then step](../assets/diagram-fk-walk.png)

*Gray: the base. Purple: turn (Rz), step (Tx), turn, step. Green: the tip.*

Links of 1 m and 0.5 m; shoulder 90 degrees up, elbow 90 degrees back:

```text
link 1 points at 90 degrees, straight up
x: 1 x 0 = 0      y: 1 x 1 = 1

link 2 points at 90 - 90 = 0 degrees
x: 0.5 x 1 = 0.5  y: 0.5 x 0 = 0

tip: (0 + 0.5, 1 + 0) = (0.5, 1)
```

A common slip: forgetting the shoulder's turn.

```text
link 2 at -90 degrees, straight down
x: 0.5 x 0 = 0    y: 0.5 x -1 = -0.5
tip: (0, 1 - 0.5) = (0, 0.5)  wrong
```

[![An arm turns its shoulder, then its elbow](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*The amber ball is the right tip, (0.5, 1). The red ball is the slip, (0, 0.5).*

The hand is farthest when the arm is straight, nearest when it folds back.

```text
links 3 and 1:  farthest 3 + 1 = 4
                nearest  3 - 1 = 2
links 1 and 1:  farthest 1 + 1 = 2
                nearest  1 - 1 = 0
```

![When can the tip return to the base](../assets/diagram-reach-bounds.png)

*Blue: the links. Purple: nearest and farthest. Green: a full disc. Red: one long link leaves a hole.*

![Workspace samples](../assets/fig-workspace.png)

*Blue dots: 3,000 places each hand reached. Orange rings: nearest and farthest.*

<details><summary>The math (optional)</summary>

The tip pose is the product `Rz(q1) Tx(l1) Rz(q2) Tx(l2)`: `Rz` turns about z and `Tx` slides along the link's own x axis. The nearest reach is `max(0, 2*longest - sum)`.

</details>

## Build It

Two functions find the tip in different ways. They rarely share a bug, so a test checks that they agree.

```python
def fk_planar(lengths, angles):   # fk_planar([1.0, 0.5], [np.pi / 2, -np.pi / 2]) gives about (0.5, 1.0, 0.0)
    heading = np.cumsum(angles)   # adds the angles as it goes: [90, -90] degrees gives [90, 0]
    x = float(np.sum(np.asarray(lengths) * np.cos(heading)))
    y = float(np.sum(np.asarray(lengths) * np.sin(heading)))
    return x, y, float(heading[-1])

def fk_chain(angles, lengths) -> np.ndarray:   # the same answer from lesson 11's tables: turn, step, turn, step
    T = np.eye(4)
    for q, l in zip(angles, lengths):
        T = T @ _rz(q) @ _tx(l)
    return T

def reach_bounds(lengths):   # reach_bounds([3.0, 1.0]) gives (2.0, 4.0): nearest, farthest
    hi = float(sum(lengths))
    lo = max(0.0, 2 * max(lengths) - hi)
    return lo, hi
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/02-forward-kinematics -q
python3 phases/01-math-foundations/02-forward-kinematics/code/main.py
```

## Use It

Real arms list their links in a URDF file (lesson 9). If every answer is off by the same amount, check its offsets and units.

Sources: Craig, *Introduction to Robotics*, 3rd ed., ch. 3.

## Ship It

`outputs/skill-fk-check.md` cross-checks FK code against a second version.

## Exercises

1. Same arm, shoulder at 0 and elbow at 90 degrees. Where is the tip?
2. An arm has links of 3, 1 and 1 m. How near and how far can its hand get?
3. In `code/main.py`, change `[np.pi / 2, -np.pi / 2]` to `[np.pi / 2, np.pi / 2]`. Where is the tip?

<details><summary>Answers</summary>

1. Link 1 gives (1, 0). Link 2 points at 90 degrees and adds (0, 0.5). Tip: (1, 0.5).
2. Farthest 3 + 1 + 1 = 5 m. Nearest 3 - 2 = 1 m.
3. Link 2 points at 90 + 90 = 180 degrees, straight back: (-0.5, 1). The third printed number, 3.14, is that direction in radians. Put the minus back afterwards.

Site mission: nearest 0.5 m, farthest 3.5 m.

</details>
