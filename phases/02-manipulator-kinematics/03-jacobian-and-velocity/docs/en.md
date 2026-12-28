# The Jacobian: Joint Speeds, Tip Speeds and Forces

> Learn how joint speeds set the hand's speed, and how a force applied by the hand turns into motor torque.

**Type:** Build   **Prerequisites:** 02/01 DH vs URDF Origins, 02/02 Inverse Kinematics   **Time:** ~15 minutes

## In Plain Words

Turn a desk arm's shoulder steadily and the tip swings around it, faster the farther out it is. So the tip's speed and direction depend on the pose.

The Jacobian is a table for the current pose: joint speeds in, tip motion out. Flipped on its side, it turns a force applied by the tip into the twist each motor must supply.

## Key Terms

- **Jacobian (`J`)**: a table of numbers that turns joint speeds into the tip's speed and direction for the current pose.
- **Tip**: the end of the arm, where the hand or tool sits.
- **Torque (`tau`)**: a twisting force, such as a motor's push on a joint.
- **Transpose (`J^T`)**: the same table with its rows and columns swapped.
- **Finite difference**: estimating a slope by nudging an input a small step and watching the output.

## The Problem

You want an arm's hand to move straight, and to know how hard each motor must push when the hand presses. Testing positions alone misses a wrong sign.

## The Concept

Links of 0.5 m and 0.4 m, shoulder 0, elbow 90 degrees. At 1 radian per second, a tip (across, up) from the joint moves at (-up, across).

```text
from the shoulder the tip is (0.5, 0.4)
it moves at (-0.4, 0.5) m/s
from the elbow the tip is (0, 0.4)
it moves at (-0.4, 0) m/s

          shoulder  elbow
tip x      -0.4     -0.4
tip y       0.5      0
```

Speeds go along rows, forces down columns.

```text
speeds: shoulder 1, elbow -1
x: -0.4 x 1 + -0.4 x -1 = 0
y:  0.5 x 1 +  0   x -1 = 0.5 m/s, up

force: push up with 10 N
shoulder: -0.4 x 0 + 0.5 x 10 = 5 N m
elbow:    -0.4 x 0 + 0   x 10 = 0
```

![One matrix, used twice](../assets/diagram-bridge.png)

*Blue: what goes in. Purple: the table, then the flipped table. Green: what comes out.*

[![Torque while stretching](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Red: the push. Amber bars: the torques. Stretching raises the shoulder's.*

Or build the table by nudging each joint and watching the tip.

![Two ways to build J](../assets/diagram-two-ways.png)

*Purple: build twice. Green: they agree. Red: a bug.*

![Step size, and easy hand motions](../assets/fig-jacobian.png)

*Left: a step too tiny (1e-12) drowns in rounding noise, one too big follows the curve. Right, dashed: a bent arm (blue) moves its tip every way, a nearly straight one (orange) hardly along itself.*

<details><summary>The math (optional)</summary>

`v = J qd` and `tau = J^T F` (Craig, ch. 5). The tip's power `F . v` equals the joints' power `tau . qd`. In the clip the block is 2 kg: `F = 2 x 9.81 = 19.62` N, so stretched flat the shoulder needs 19.62 x 0.9 = 17.7 N m.

</details>

## Build It

```python
def jacobian(q, L):   # jacobian([0, np.pi / 2], (0.5, 0.4)) gives [[-0.4, -0.4], [0.5, 0]]
    (l1, l2), (q1, q2) = L, q
    s1, c1, s12, c12 = np.sin(q1), np.cos(q1), np.sin(q1 + q2), np.cos(q1 + q2)
    return np.array([[-l1 * s1 - l2 * s12, -l2 * s12], [l1 * c1 + l2 * c12, l2 * c12]])

def jacobian_fd(q, L, eps=1e-6):   # the same table by nudging; main.py finds a gap of about 3e-11, rounding noise
    q = np.asarray(q, float)
    cols = []
    for j in range(len(q)):
        dq = np.zeros_like(q)
        dq[j] = eps
        cols.append((fk(q + dq, L) - fk(q - dq, L)) / (2 * eps))   # how far the tip moved, per radian
    return np.column_stack(cols)

def J_times(J, qd):   # joint speeds (1, -1) give tip speed (0, 0.5)
    return J @ np.asarray(qd, float)

def joint_torque(J, F):   # a push of (0, 10) N gives torques (5, 0) N m
    return J.T @ np.asarray(F, float)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/03-jacobian-and-velocity -q
python3 phases/02-manipulator-kinematics/03-jacobian-and-velocity/code/main.py
```

## Use It

Compare a physics engine's Jacobian with a nudged table at several random poses. At a tidy pose a wrong sign can hide.

## Ship It

`outputs/skill-jacobian-check.md` checks a Jacobian by nudging and by power.

## Exercises

1. Same pose, both joints at 1 radian per second. How does the tip move?
2. Same pose, a 20 N push up. What are the two torques?
3. The arm is straight: the tip is (0.9, 0) from the shoulder and (0.4, 0) from the elbow. Write the table. Then change `[0.3, 0.8]` to `[0.0, 0.0]` in `code/main.py`. What do 0.5 and -0.2 radians per second give?

<details><summary>Answers</summary>

1. x: -0.4 - 0.4 = -0.8. y: 0.5 + 0 = 0.5 m/s.
2. 0.5 x 20 = 10 N m at the shoulder, 0 at the elbow.
3. The x row is 0, 0 and the y row is 0.9, 0.4. So x is 0 and y is 0.45 - 0.08 = 0.37 m/s. Put the numbers back afterwards.

Site mission: bigger, about 1.1e-05. The larger step follows more of the curve.

</details>
