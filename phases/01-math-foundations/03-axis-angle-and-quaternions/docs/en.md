# Axis-Angle and Quaternions

> Learn why a robot wrist can spin a whole turn the long way round, and the one-line check that stops it.

**Type:** Build   **Prerequisites:** 01/01 Rotations and SE(3)   **Time:** ~15 minutes

## In Plain Words

A robot wrist is told to turn a tiny bit left. Almost a full circle to the right ends up facing the same way. A quaternion is four numbers naming an orientation. Flip the sign of all four and it names the same orientation. So the code may flip the sign of the goal orientation to keep the turn short.

## Key Terms

- **Orientation**: which way something faces.
- **Axis-angle**: a turn written as the line to turn about (the axis) and how far to turn.
- **Quaternion**: four numbers that name an orientation. Their squares add up to 1.
- **Dot product**: multiply the matching numbers of two quaternions and add the results.
- **Slerp**: a smooth, even-speed turn from one orientation to another.

## The Problem

A robot wrist, told to correct a tiny error, spins almost a full turn the long way round. The target arrived with a flipped sign and the code trusted it.

## The Concept

A quaternion holds half the angle: first its cos, then its sin along the axis. Here is a 0.1 radian turn (5.7 degrees) about z, and the same turn plus a full turn.

```text
order: (w, x, y, z)

0.1 rad: half is 0.05
cos 0.05 = 0.999   sin 0.05 = 0.050
q = (0.999, 0, 0, 0.050)

0.1 + 6.283 = 6.383 rad: half is 3.192
cos 3.192 = -0.999  sin 3.192 = -0.050
q = (-0.999, 0, 0, -0.050)
```

![q and -q](../assets/diagram-double-cover.png)

*Two sets of numbers (blue), one pose (green).*

[![Two wrists, one pose](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue turned 0.1 radian. Green turned a full circle more. The amber needles show the half angles, which end up opposite.*

Slerp takes the long way when the dot product is negative. So check it first.

```text
start  = (1, 0, 0, 0)
target = (-0.999, 0, 0, -0.050)
dot: 1 x -0.999 + 0 + 0 + 0 = -0.999
negative, so flip the target

target = (0.999, 0, 0, 0.050)
dot: 0.999, positive

no flip: 360 - 5.7 = 354.3 degrees
flipped: 5.7 degrees
```

![Slerp sign check](../assets/diagram-slerp-sign-fix.png)

*Yellow: the check. Purple: flip if negative. Green: the short turn.*

![Swept angle](../assets/fig-slerp-long-way.png)

*Orange: no check, almost a full turn. Blue: with the check, 5.7 degrees.*

Two traps: SciPy, a Python add-on, writes (x, y, z, w), and the wrong order gives another valid turn with no error. Rodrigues' formula makes a rotation matrix from an axis and angle, not a quaternion.

<details><summary>The math (optional)</summary>

A turn `t` about axis `k` is `(cos(t/2), sin(t/2) k)`. Adding `2 pi` to `t` adds `pi` to the half angle, which flips every sign.

Rodrigues: `R = I + sin(t) K + (1 - cos(t)) K^2`, where `K` is a table made from the axis.

</details>

## Build It

```python
def quat_from_axis_angle(axis, angle):   # ([0, 0, 1], 0.1) gives about [0.999, 0, 0, 0.050]
    return np.concatenate([[np.cos(angle / 2)], np.sin(angle / 2) * _unit(axis)])

def slerp(q0, q1, t, fix=True):   # t = 0 gives q0, t = 1 gives q1 (or -q1, the same pose), t = 0.5 is halfway
    d = float(q0 @ q1)   # the dot product
    if fix and d < 0:
        q1, d = -q1, -d   # negative: flip the target's signs, so the turn is short
    om = np.arccos(min(d, 1.0))
    if om < 1e-9:
        return q0
    return (np.sin((1 - t) * om) * q0 + np.sin(t * om) * q1) / np.sin(om)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/03-axis-angle-and-quaternions -q
python3 phases/01-math-foundations/03-axis-angle-and-quaternions/code/main.py
```

## Use It

SciPy has `Rotation.from_quat` and `Slerp`.

Sources: Craig, *Introduction to Robotics*, 3rd ed., ch. 2 (Euler parameters; section number not verified).

## Ship It

`outputs/skill-quaternion-sign-check.md` reviews code that turns between orientations.

## Exercises

1. Write the quaternion for a half turn (180 degrees) about z.
2. The target is (-0.71, 0, 0, -0.71), a quarter turn with flipped signs. What is its dot product with (1, 0, 0, 0)? How far does the wrist turn with the flip, and without?
3. Write (0.999, 0, 0, 0.050) in SciPy's order.

<details><summary>Answers</summary>

1. Half of 180 is 90 degrees: cos is 0 and sin is 1, so (0, 0, 0, 1).
2. -0.71. With the flip 90 degrees, without it 360 - 90 = 270.
3. (0, 0, 0.050, 0.999).

Site mission: 5.28 radians without the flip (6.28 - 1) and 1.0 with it.

</details>
