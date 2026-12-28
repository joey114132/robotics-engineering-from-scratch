# Mobile Navigation in Simulation

> Drive a simulated rover to a goal and see why a drifting position estimate leads it into a wall.

**Type:** Build   **Prerequisites:** 08/01 Differential Drive, 08/04 Pure Pursuit, 09/03 Collision Checking   **Time:** ~30 minutes

## In Plain Words

A rover follows a route using where it believes it is. It builds that belief by adding up wheel turns (odometry). A slightly wrong wheel reading adds error each step, so the real rover drifts into a wall. Two posts at known spots let it reset its belief.

## Key Terms

- **Odometry**: working out position by adding up wheel turns.
- **Belief (`est`)**: where the rover thinks it is, which can drift from the truth.
- **A-star**: also written as an A with a star, a search that finds the shortest route on a grid.
- **Pure pursuit**: steering toward a point a little way ahead on the route.
- **Landmark**: a post at a known spot that the rover can see to correct its position.
- **Pose**: position plus the direction the rover faces.

## The Problem

Your rover drives a clean route and ends pressed against a wall, yet its screen says it is on the path.

## The Concept

The wheels read 0.03 rad of extra turning every second. It drives 0.6 m each second. How far does it drift?

```text
time  distance  facing off  half   sideways
1 s   0.6 m     0.03 rad    0.015  0.01 m
5 s   3 m       0.15 rad    0.075  0.23 m
10 s  6 m       0.30 rad    0.15   0.90 m
```

Sideways is distance times half the facing error, because the error starts at 0 and grows. Ten times the time means a hundred times the drift.

So two known posts reset the belief every second, and the drift stays small.

First comes the plan: thicken the walls by the rover's size, find a grid route (no corner-scraping diagonals), shorten it.

![Navigation chain: A* route, shortcuts, pure pursuit, position guess](../assets/diagram-nav-system.png)

*Blue: the map. Purple: plan and steer. Yellow: the rover. Grey: its belief, and it steers by that.*

![Same wheel error, with and without landmark fixes](../assets/diagram-nav-broken.png)

*The same wheel error twice. Red: no fix. Green: a fix every second.*

[![Two rovers](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Pale rover: the belief, on the line. The real blue rover curves away. Green is fixed every second.*

![Planned route and the rover's actual path](../assets/fig-nav-result.png)

*Grey: the grid route. Blue: after shortcuts. Orange: the driven path. Right: its distance from the plan.*

![Belief drift grows without corrections and resets with them](../assets/fig-nav-drift.png)

*Maps: orange is the true path, dashed the belief. Right: the gap, orange without a fix, blue with one.*

<details><summary>The math (optional)</summary>

With turning error `w` and speed `v`, the facing is off by `w t` and the sideways drift is about `v w t^2 / 2`. `A*` adds the distance so far to the straight-line distance left and always tries the smallest sum first.

</details>

## Build It

```python
# rover at (0.5, 0.5) facing right -> the posts are at (0, 9) and (9, 0) seen from it
def sense(pose, L, rng, sigma):
    return (L - pose[:2]) @ rot(pose[2]) + rng.normal(0, sigma, L.shape)

# the two posts as seen from (2, 3) facing 0.5 rad -> [2, 3, 0.5]
def pose_fix(L, body):
    th = np.arctan2(*(L[1] - L[0])[::-1]) - np.arctan2(*(body[1] - body[0])[::-1])   # facing: from the line between them
    return np.array([*(L[0] - rot(th) @ body[0]), th])                               # position: from the first post

# in drive(), every 0.05 s: what the wheels report, then the new belief
vm, wm = v * (1 + scale_err) + rng.normal(0, sigma), w + w_bias + rng.normal(0, sigma)
est = est + dt * np.array([vm * np.cos(est[2]), vm * np.sin(est[2]), wm])
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/16-capstones/02-mobile-navigation-sim -q
python3 phases/16-capstones/02-mobile-navigation-sim/code/main.py
```

## Use It

Nav2, the navigation package for ROS 2, has a planner called NavFn with a `use_astar` switch.

Sources: [Nav2 NavFn](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/planners_plugins/configuring_navfn/), 2026-11-09.

## Ship It

`outputs/skill-nav-drift-triage.md` separates a bad plan from a bad pose.

## Exercises

1. Each second: 0.6 m forward, 0.03 rad too much turn. How far sideways after 20 s?
2. Shortcuts keep 6 of the route's 77 grid points. Why is that allowed?
3. In `code/main.py` change `fix_every=1.0` to `fix_every=10.0`. Is the `bad + fix` line still safe?

<details><summary>Answers</summary>

1. 12 m x 0.3 = 3.6 m. Twice the time, four times the drift.
2. A point is dropped only when the straight line past it touches no wall.
3. No. The goal error is still small, 0.14 m, but it hits a wall on the way.

Site mission: yes, it still hits. The goal error falls from 4.84 m to 1.70 m.

</details>
