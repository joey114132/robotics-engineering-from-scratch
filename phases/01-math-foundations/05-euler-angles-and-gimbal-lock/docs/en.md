# Euler Angles and Gimbal Lock

> Learn why roll, pitch and yaw numbers suddenly jump when a tool tilts straight down.

**Type:** Build   **Prerequisites:** 01/01 Rotations and SE(3), 01/03 Axis-Angle and Quaternions   **Time:** ~15 minutes

## In Plain Words

A camera sits in three nested rings (a gimbal, like a gyroscope toy). One ring turns it about the vertical, one tilts it, one rolls it about its viewing line. Straight down, two rings spin the view about one line, so a direction is gone.

There, two ring settings make the same view. Code picks one, so yaw and roll jump.

## Key Terms

- **Roll, pitch, yaw**: turns about the forward axis, the side axis and the vertical axis.
- **Euler angles**: an orientation written as three turns in a fixed order, such as roll, then pitch, then yaw.
- **Gimbal**: three nested rings that let something turn in any direction.
- **Gimbal lock**: a pose where two rings line up and one direction of turning is lost.
- **Euler rates**: how fast each ring is turning.

## The Problem

A robot's camera reports roll, pitch and yaw. As it tilts through straight down, two numbers suddenly jump, or the control program asks for impossibly fast spins.

## The Concept

Many robot sensors report these angles, and they stop making sense straight down, at pitch 90 degrees.

![Rings lose a direction](../assets/diagram-gimbal-rings.png)

*Blue, purple, green: outer, middle, inner ring. Red: at pitch 90 two rings line up (yellow: one line).*

There roll and yaw turn the view about the same line, in opposite directions. Only yaw - roll counts.

```text
straight down (radians)
roll   yaw    yaw - roll
0.4    0.9    0.5
0      0.5    0.5    same view
0.1    0.6    0.5    same view
0.4    0.6    0.2    another view

straight up: use yaw + roll
```

[![Two rigs, one pose](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Left, the roll ring turned; right, the yaw ring. The amber fins show the same view.*

The reader keeps pitch between -90 and 90, so past straight down it switches to the other setting.

```text
real tilt   pitch read   roll, yaw read
89          89           0, 0
91          89           180, 180
```

![Smooth turn, jump](../assets/diagram-angle-jump.png)

*Yellow: a smooth tilt. Blue: the reader switches. Red: the numbers jump. Green: store a matrix or quaternion instead.*

Near there the rings must race. For 1 radian per second about the lost line, the fastest needs 1 / cos(pitch):

```text
60 degrees     1 / 0.5    =   2
85 degrees     1 / 0.0872 =  11.5
89.9 degrees   1 / 0.00175 = about 570
```

![Jump and rate blow-up](../assets/fig-gimbal-lock.png)

*Left: pitch (gray) turns back while roll (orange) and yaw (dashed blue) jump. Right: the ring speeds (orange) shoot up like 1 / cos(pitch) (gray).*

<details><summary>The math (optional)</summary>

The table that turns ring speeds into camera speeds has determinant `cos(pitch)`. It is 0 at 90 degrees, where a direction is lost.

</details>

## Build It

```python
def euler_to_R(roll, pitch, yaw):   # three angles in radians to one rotation; roll is applied first
    return _rot(2, yaw) @ _rot(1, pitch) @ _rot(0, roll)

def R_to_euler(R, tol=1e-9):   # back to (roll, pitch, yaw, locked); straight down, roll 0.4 and yaw 0.9 come back as 0 and 0.5
    pitch = np.arcsin(np.clip(-R[2, 0], -1, 1))   # always between -90 and 90 degrees
    if abs(R[2, 0]) > 1 - tol:   # straight up or down: only one angle is left, so roll is set to 0
        return 0.0, pitch, np.arctan2(-R[0, 1], R[1, 1]), True
    return np.arctan2(R[2, 1], R[2, 2]), pitch, np.arctan2(R[1, 0], R[0, 0]), False
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/05-euler-angles-and-gimbal-lock -q
python3 phases/01-math-foundations/05-euler-angles-and-gimbal-lock/code/main.py
```

## Use It

SciPy, a Python add-on, has `as_euler`. It warns at the lock; compare rotations, not angles.

## Ship It

`outputs/skill-euler-angle-audit.md` finds Euler angles in control and logging code.

## Exercises

1. The camera looks straight down with roll 10 and yaw 30 degrees. With roll 0, which yaw gives the same view?
2. Same angles, but straight up. With roll 0, which yaw now?
3. The real tilt is 120 degrees, with roll and yaw 0. What does the reader report?

<details><summary>Answers</summary>

1. 30 - 10 = 20 degrees.
2. 30 + 10 = 40 degrees.
3. Pitch 180 - 120 = 60 degrees, with roll and yaw both 180. It is the same view, spelled the other way.

Site mission: yes. Both give yaw - roll = 0.5, so it prints 0.5 twice.

</details>
