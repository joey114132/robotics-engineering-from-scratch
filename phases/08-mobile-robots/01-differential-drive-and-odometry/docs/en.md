# Differential Drive and Odometry

> Learn why a robot can say it came home when it did not, and what causes it.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Walk a square but turn a little less than [90°](https://mathworld.wolfram.com/RightAngle.html) at each corner. A notebook that logs every turn as [90°](https://mathworld.wolfram.com/RightAngle.html) draws a closed square, yet you miss the start.

A robot with a wrong wheel size does the same.
Its notebook uses the same wrong value, so the path closes on paper.

## Key Terms

- **Differential drive**: a robot that steers by spinning its two wheels at different speeds.
- **Odometry**: a position guess made by adding up how far the wheels turned.
- **Wheel radius (`r`)**: the distance from a wheel's center to its edge.
- **Track width (`b`)**: the distance between the two wheels.

- **rad/s**: radians per second, a spin speed. One full turn is about 6.28 radians.

## The Problem

A robot drives a square. Its record says it is back at the start, but a tape measure shows 18 cm. The wheels did what they were told, so the settings must be wrong: wheel radius and track width.

## The Concept

Wheels with a radius of 0.05 m stand 0.3 m apart. The left spins at 10 rad/s, the right at 14:

```text
left:     0.05 x 10 = 0.5 m/s
right:    0.05 x 14 = 0.7 m/s

forward:  (0.5 + 0.7) / 2   = 0.6 m/s
turn:     (0.7 - 0.5) / 0.3 = 0.67 rad/s
```

So the robot curves left. Add this up step by step and you have odometry.

![Wheel speeds to pose](../assets/diagram-wheels-to-pose.png)

*Blue: wheel speeds. Purple: the calculation, added up. Green: position and heading.*

[![Two rovers](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: equal wheel speeds. Green: a faster right wheel.*

Now the wheels really stand 2% farther apart than the program thinks:

```text
real turn:   90 / 1.02 = 88.2 degrees
too little:  1.8 degrees at every corner
```

After a 2 m square the robot stands 0.18 m from the start. Its own record uses the same wrong number, so only a tape measure shows it.

![One hidden gap](../assets/diagram-two-errors.png)

*Yellow: a setting 1% off. Red: the result, a gap of 0.089 m.*

![Odometry drift](../assets/fig-odometry-drift.png)

*Left: what the robot believes (grey dashes) and where it went (orange). Right: the gap for a wrong spacing (blue) and radius (orange).*

<details><summary>The math (optional)</summary>

Forward speed is `v = r (wr + wl) / 2`, turn rate `w = r (wr - wl) / b`. The curve has radius `v / w`, here 0.9 m. With side `L` and turn angle `a` the gap is `L |1 + e^(ia) + e^(2ia) + e^(3ia)|`, which is 0 for 90 degrees.

</details>

## Build It

```python
# wheels_to_twist(10, 14, 0.05, 0.3) -> (0.6, 0.67)       forward m/s, turn rad/s
def wheels_to_twist(wl, wr, r, b):
    return r * (wr + wl) / 2, r * (wr - wl) / b

# twist_to_wheels(0.6, 0, 0.05, 0.3) -> (12, 12)          the other way round
def twist_to_wheels(v, w, r, b):
    return (v - w * b / 2) / r, (v + w * b / 2) / r

# 100 steps of 0.01 s at 12 rad/s on both wheels -> ends at (0.6, 0), heading 0
def dead_reckon(wl, wr, dt, r, b, pose0=(0.0, 0.0, 0.0)):
    v, w = wheels_to_twist(np.asarray(wl, float), np.asarray(wr, float), r, b)
    dth = w * dt
    step = v * dt * np.sinc(dth / (2 * np.pi))      # straight distance across a small curve
    th = pose0[2] + np.cumsum(dth) - dth / 2        # heading in the middle of each step
    xy = np.array(pose0[:2]) + np.cumsum(np.stack([step * np.cos(th), step * np.sin(th)], 1), axis=0)
    return np.vstack([pose0, np.column_stack([xy, pose0[2] + np.cumsum(dth)])])

# how far from the start a closed loop ends with these r and b
def closure_error(wl, wr, dt, r, b):
    return float(np.linalg.norm(dead_reckon(wl, wr, dt, r, b)[-1, :2]))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/01-differential-drive-and-odometry -q
python3 phases/08-mobile-robots/01-differential-drive-and-odometry/code/main.py
```

## Use It

ROS 2, a robot software toolkit, has a ready-made wheeled-robot driver. It asks for the wheel spacing and size; a wrong spacing misbehaves in curves.

Sources: control.ros.org, diff_drive_controller user doc (jazzy), opened 2026-11-09.

## Ship It

`outputs/skill-odometry-calibration-check.md` turns a closure gap into a suspected setting.

## Exercises

1. Both wheels of this robot spin at 12 rad/s. What are its speed and turn?
2. The same with wheels 0.4 m apart, at 10 and 14 rad/s?
3. In `code/main.py` change `R * 1.01` to `R * 1.02`. How large is the gap in the radius row now?

<details><summary>Answers</summary>

1. 0.05 x 12 = 0.6 m/s, and it does not turn.
2. Still 0.6 m/s, but the turn is 0.2 / 0.4 = 0.5 rad/s. The spacing changes only the turn.
3. 0.178 m, twice the 0.089 m before.

Site mission: 0.177 m, also about twice as much. Twice the error, twice the gap.

</details>
