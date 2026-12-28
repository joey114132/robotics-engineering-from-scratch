# Transforms at a Time

> Learn why a turning robot's laser scan bends a straight wall, and how timestamps fix it.

**Type:** Build   **Prerequisites:** 05/04 Time Sync and Traces   **Time:** ~15 minutes

## In Plain Words

A rover turns while its laser scans a straight wall. The rover turned a little between points, so each point needs the rover's pose at its own time. A pose buffer stores past poses and fills the gaps. Use the newest pose for every point and the wall bends.

## Key Terms

- **Frame**: a coordinate system attached to a body, such as the rover or the laser.
- **Pose**: a body's position and direction at one moment.
- **Transform**: where one frame sits and which way it points, measured from another frame.
- **Time stamp**: the moment a measurement was taken.
- **Interpolate**: estimate a value between two known samples.
- **Extrapolate**: guess a value past the newest sample by continuing the last motion.

## The Problem

A rover's laser scans a straight wall while the rover turns. Using the newest pose for every point bends the wall.

## The Concept

A rover turns 1 rad every second. A wall point 2 m away was measured 0.1 s before the newest pose. What if the code uses the newest pose?

```text
turned since then:  0.1 s x 1 rad/s = 0.1 rad
point is off by:    0.1 rad x 2 m   = 0.2 m
```

Older points are off by more, so the wall bends.

![Which pose places a scan point](../assets/diagram-scan-stamps.png)

*Red: the newest pose for every point bends the wall. Green: the pose at each point's own time keeps it straight.*

The buffer stores a few poses and works out the ones between. It has 0 m, facing 0 rad, at 0 s, and 1.2 m, facing 1 rad, at 1 s:

```text
asked for 0.5 s
share of the way = (0.5 - 0) / (1 - 0) = 0.5
place  = 0.5 x 1.2 = 0.6 m
facing = 0.5 x 1   = 0.5 rad

asked for 1.5 s: 0.5 s too new, refused
```

An error is better than a silent guess.

![Three answers for one lookup](../assets/diagram-lookup-rules.png)

*Green: between two poses, blend. Yellow: just past the newest, guess only if you allowed it. Red: anything else is an error.*

[![Interpolated answer and a refusal](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Grey: the stored poses. Amber: the answer for 0.5 s. Blue: the rover. Red cross: 1.5 s, refused.*

![Smeared and stamped scans](../assets/fig-scan-smear.png)

*Blue: each point's own pose. Orange: the newest pose. Left: the wall from above. Right: the worst error against turning speed.*

<details><summary>The math (optional)</summary>

Position is blended along a straight line (lerp). Direction uses slerp from lesson 01/03, which turns at a steady rate along the shortest arc. Blending the four numbers of a quaternion would not. Past the newest pose the share is above 1, so the last motion simply goes on. A pose that arrives late is slotted in by its time.

</details>

## Build It

```python
# slerp(facing 0 rad, facing 1 rad, 0.5) -> facing 0.5 rad
def slerp(q0, q1, t):
    d = float(q0 @ q1)
    if d < 0:                                       # take the short way round
        q1, d = -q1, -d
    om = np.arccos(min(d, 1.0))
    if om < 1e-9:
        return q0
    return (np.sin((1 - t) * om) * q0 + np.sin(t * om) * q1) / np.sin(om)

# in class PoseBuffer, with 0 m at 0 s and 1.2 m at 1 s:
# lookup(0.5) -> 0.6 m, facing 0.5 rad     lookup(1.5) -> LookupError
def lookup(self, t):
    if not self.t:
        raise LookupError("empty buffer")
    if t < self.t[0]:
        raise LookupError(f"t={t:.3f} is {self.t[0] - t:.3f} s older than the oldest sample")
    if t > self.t[-1] + self.max_extrapolation + 1e-12:
        raise LookupError(f"t={t:.3f} is {t - self.t[-1]:.3f} s newer than the newest sample")
    if len(self.t) == 1:
        return self.p[0].copy(), self.q[0].copy()
    i = min(bisect.bisect_right(self.t, t) - 1, len(self.t) - 2)   # the pose just before t
    a = (t - self.t[i]) / (self.t[i + 1] - self.t[i])              # share of the way to the next
    return (1 - a) * self.p[i] + a * self.p[i + 1], slerp(self.q[i], self.q[i + 1], a).copy()

# scan points -> points in the world, each placed with the pose at its own time
def to_world(buf, stamps, points, use_stamps=True):
    out = []
    for t, pt in zip(stamps, points):
        p, q = buf.lookup(t if use_stamps else buf.t[-1])
        out.append(quat_to_R(q) @ pt + p)
    return np.array(out)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/06-transforms-at-a-time -q
python3 phases/05-robot-software/06-transforms-at-a-time/code/main.py
```

## Use It

ROS 2's transform library, tf2, raises an error for the same reason.

## Ship It

`outputs/skill-timed-transform-check.md` checks that sensor data uses the pose at its stamp.

## Exercises

1. The same two poses. Where is the rover at 0.25 s, and which way does it face?
2. A rover turns 0.5 rad/s. A point 4 m away is 0.2 s older than the newest pose. How far off does it land?
3. `code/main.py` drives a curve. Change `(0.0, 1.0)` to `(0.0, 0.6, 1.0)`. Does the midpoint get closer to the truth?

<details><summary>Answers</summary>

1. 0.25 x 1.2 = 0.3 m, facing 0.25 rad.
2. 0.2 x 0.5 = 0.1 rad, and 0.1 x 4 = 0.4 m.
3. Yes. Its y goes from 0.5 to 0.3, and the truth is 0.25. Poses closer together leave less to fill in.

Site mission: below. The guess is 1.2 and the truth is 1.44, because the guess goes straight on while the robot curves.

</details>
