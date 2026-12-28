# Rotations and SE(3)

> Learn how to describe where something is and which way it faces, and why the order of two turns matters.

**Type:** Build   **Prerequisites:** 00/05, 00/07   **Time:** ~15 minutes

## In Plain Words

Hold a drone, nose to the door. Roll it a quarter turn about the line to the door, then spin it a quarter turn about the vertical: the nose points left. Spin first, then roll about that same line: the nose swings up to the ceiling.

A pose is which way something faces plus where it is. Combining poses in order tracks both, and the order matters.

## Key Terms

- **Rotation matrix**: a table of numbers that turns a point without stretching it, 3 rows by 3 columns in 3D.
- **Pose**: which way an object faces plus where it is.
- **Transform (`T`)**: a 4x4 table that holds one turn and one shift, so it can store a pose.
- **Frame**: x, y, z axes attached to something, such as the camera or the arm's base.
- **Inverse**: the transform that undoes another one.
- **Drift**: a slow error that builds up as rounded numbers are multiplied many times.

## The Problem

A camera on a mast sees a cup, and the arm needs the cup's position from its own base. You combine the two poses in the wrong order, and the arm reaches for empty air.

## The Concept

A robot must know where each part is and which way it faces. This table turns a quarter turn about z, then shifts by (1, 2, 0).

```text
turn        shift
0  -1  0    1
1   0  0    2
0   0  1    0
0   0  0    1   (always this last row)

put in the point (1, 0, 0)
x: 0 x 1 + -1 x 0 + 0 x 0 + 1 = 1
y: 1 x 1 +  0 x 0 + 0 x 0 + 2 = 3
z: 0 x 1 +  0 x 0 + 1 x 0 + 0 = 0
it lands on (1, 3, 0)
```

![A transform and its inverse](../assets/diagram-transform-chain.png)

*Blue: the cup seen by the camera. Purple: turn, then shift. Green: the cup seen by the base. The inverse goes back.*

Now swap the order, then undo a pose:

```text
turn, then shift
(1, 0, 0) to (0, 1, 0) to (1, 3, 0)

shift, then turn
(1, 0, 0) to (2, 2, 0) to (-2, 2, 0)

undo: shift back, then turn back
(1, 3, 0) to (0, 1, 0) to (1, 0, 0)
```

[![Two drones, opposite orders](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green turns, then moves, and reaches the gray target. Blue moves first, so its turn swings it around the start.*

![Two turn orders](../assets/diagram-rotation-order.png)

*The opening's drone: same start (blue), same turns (purple), but the nose ends left (green) or up (red).*

A true rotation has columns of length 1 at right angles and a determinant, one more number, of +1 (a mirror gives -1). Rounding slowly spoils this, so programs repair it.

![Drift with and without repair](../assets/fig-rotation-drift.png)

*Orange: no repair, the error grows. Blue: repaired every 100 turns, it stays tiny.*

<details><summary>The math (optional)</summary>

A pose turns a point by `R`, then shifts it by `p`: `R x + p`. Its inverse is `[R^T, -R^T p]`, where `R^T` is `R` with rows and columns swapped. In `A @ B` the right one acts first. All such poses together are called SE(3).

</details>

## Build It

The same file has `is_rotation` and `reorthonormalize` (the repair).

```python
def make_T(R: np.ndarray, p) -> np.ndarray:   # puts a turn R and a shift p into one 4x4 table
    T = np.eye(4)
    T[:3, :3] = R
    T[:3, 3] = p
    return T

def transform_point(T: np.ndarray, point) -> np.ndarray:   # turn first, then shift: [1, 0, 0] gives [1, 3, 0] with the pose above
    return T[:3, :3] @ np.asarray(point, dtype=float) + T[:3, 3]

def invert_T(T: np.ndarray) -> np.ndarray:   # the pose that undoes T: [1, 3, 0] gives [1, 0, 0] back
    R, p = T[:3, :3], T[:3, 3]
    return make_T(R.T, -R.T @ p)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/01-rotations-and-se3 -q
python3 phases/01-math-foundations/01-rotations-and-se3/code/main.py
```

## Use It

SciPy, a Python add-on, has `Rotation`.

Sources: Craig, *Introduction to Robotics*, 3rd ed., ch. 2.

## Ship It

`outputs/skill-transform-sanity.md` catches pose bugs before hardware.

## Exercises

1. Put (0, 1, 0) through the table above. Then shift first and turn second.
2. Undo the pose for the point (1, 4, 0).
3. The columns of a table are (1.01, 0, 0), (0, 1.01, 0) and (0, 0, 1.01). Is it a true rotation?

<details><summary>Answers</summary>

1. Turned it is (-1, 0, 0), then shifted (0, 2, 0). The other way: (1, 3, 0), then (-3, 1, 0).
2. Shift back: (0, 2, 0). Turn back: (2, 0, 0).
3. No. Each column has length 1.01, so it stretches every point by 1%.

Site mission: (0, 2, 0). A half turn sends (1, 0, 0) to (-1, 0, 0), and the shift adds (1, 2, 0).

</details>
