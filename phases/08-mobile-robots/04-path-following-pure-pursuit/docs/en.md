# Path Following with Pure Pursuit

> Learn how a robot follows a path by aiming ahead, and how one number trades wobble for cut corners.

**Type:** Build   **Prerequisites:** 08/01 Differential Drive and Odometry   **Time:** ~15 minutes

## In Plain Words

A toy car follows a painted line. It steers toward a point on the line a fixed distance ahead, the lookahead.

A close point makes a small drift swing the car hard. Its wheels respond late, so it overshoots the line.
A far point gives gentle corrections. But near a bend that point lies beyond the corner, so the car cuts across.

## Key Terms

- **Pure pursuit**: steering a robot toward a point on the path a fixed distance ahead.
- **Lookahead (`Ld`)**: the least straight-line distance from the robot to the aim point; the one knob you tune.
- **Curvature (`k`)**: how sharply a path bends. A tight turn has a large curvature.
- **Robot frame**: coordinates that move with the robot, x forward and y left.
- **Gain**: how strongly the robot corrects a given error.
- **Lag**: the delay before the wheels follow a steering command.

## The Problem

Picture a delivery robot following a path with a sharp corner. Aiming at a point close ahead, it snakes along the straight parts. Aiming far ahead, it sails across the corner.

## The Concept

Two cars start 0.6 m left of a line and face along it. Each steers along a circle to its aim point. How sharp that circle is:

```text
2 x (side distance) / (distance)^2

aim 0.6 m away:  2 x 0.6 / 0.6^2 = 3.3
                 radius: 1 / 3.3  = 0.3 m
aim 1.5 m away:  2 x 0.6 / 1.5^2 = 0.53
                 radius: 1 / 0.53 = 1.9 m
```

The near aim turns six times harder.

![One pure pursuit step: aim ahead, then steer](../assets/diagram-pp-step.png)

*Blue: the aim point. Purple: the sum above. Green: the turn. Yellow: the car drives.*

[![Two cars steering from beside the path with different lookaheads](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: lookahead 0.4 m, swings across the line. Green: 1.5 m, joins it gently. Amber: the aim points.*

The wheels answer late, so a hard turn goes too far:

```text
lookahead  line crossings  corner missed by
0.4 m      10              0.17 m
1.5 m      1               0.41 m
4.0 m      0               1.37 m
```

![Short lookahead wobbles, long lookahead cuts corners](../assets/diagram-pp-tradeoff.png)

*Grey: the one setting. Red: too short or too long. Yellow: what goes wrong.*

![Paths for three lookahead distances, whole path and corner zoom](../assets/fig-lookahead-paths.png)

*Blue: 0.4 m. Green: 1.5 m. Red: 4.0 m. Dashed: the path.*

<details><summary>The math (optional)</summary>

With `y` to the left and `d` the distance, the circle touching the heading and meeting the target has curvature `k = 2 y / d^2`. Here `y = -0.6`, so `k` is negative: a right turn. The turn rate is `w = v k`, reached with a lag: two thirds of the gap closes every 0.4 s.

</details>

## Build It

```python
# car at (0, 0.6), path along the x axis, ld 1.5 -> the point (1.38, 0)
def lookahead_point(path, pos, ld):
    i = np.linalg.norm(path - pos, axis=1).argmin()                         # nearest path point
    far = np.nonzero(np.linalg.norm(path[i:] - pos, axis=1) >= ld)[0]
    return path[i + far[0]] if len(far) else path[-1]                       # none left: the end

# car at (0, 0.6) facing along x, target (0, 0) -> -3.33, a hard right turn
def curvature(pose, target):
    dx, dy = target - pose[:2]
    y = -np.sin(pose[2]) * dx + np.cos(pose[2]) * dy                        # how far to the left
    return 2 * y / (dx * dx + dy * dy)

# scores +1, -1, -1, +1 -> 2 crossings
def sign_changes(x, dead=0.02):
    s = np.sign(x[np.abs(x) > dead])
    return int((s[1:] != s[:-1]).sum())
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/04-path-following-pure-pursuit -q
python3 phases/08-mobile-robots/04-path-following-pure-pursuit/code/main.py
```

## Use It

Nav2, a robot-navigation package, has a pure pursuit controller. Its README says the right distance depends on robot size and speed.

Sources: Nav2 `nav2_regulated_pure_pursuit_controller` README, github.com/ros-navigation/navigation2, opened 2026-11-09.

## Ship It

`outputs/skill-pure-pursuit-tuning.md` tunes `Ld` from a wobble count and a corner cut.

## Exercises

1. The aim point is 2 m away and 0.5 m to the left. It steers with sharpness 2 x side / distance^2. What is the radius of the circle?
2. The side distance stays, the aim point comes twice as close. How much harder is the turn?
3. In `code/main.py` change `tau=0.4` to `tau=0.1`, so the wheels answer faster. How often does the 0.4 m car cross the line?

<details><summary>Answers</summary>

1. 2 x 0.5 / 2^2 = 0.25, so 1 / 0.25 = 4 m.
2. Four times, because the distance is squared.
3. Once instead of 10 times. The delay causes the wobble.

Site mission: 0.79 m, between 0.41 and 1.37 m.

</details>
