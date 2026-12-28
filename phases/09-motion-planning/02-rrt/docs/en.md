# RRT

> Learn how a robot finds a way around obstacles by trial and error, then straightens the route.

**Type:** Build   **Prerequisites:** none beyond basic geometry   **Time:** ~15 minutes

## In Plain Words

A rover must cross a field with three rocks, so the straight line to the flag is blocked. It picks a random spot. It finds the closest point it has reached so far. It steps a little toward the spot, and keeps the step only if it clears every rock.

RRT repeats this until a branch reaches the flag. The route wanders, so straight shortcuts remove detours.

## Key Terms

- **RRT**: rapidly-exploring random tree, a method that grows branches of short steps toward random spots.
- **Node**: one point of the tree; each new node remembers its parent.
- **Goal bias**: how often the random spot is chosen to be the goal, which pulls the tree toward it.
- **Shortcutting**: replacing part of a path with a straight segment when that segment is free.
- **Seed**: the starting number of a random generator; the same seed repeats the same run.

## The Problem

Picture a robot arm that must reach a goal past an obstacle. A random search finds a way round quickly, but the path wanders and the arm would follow every detour.

## The Concept

A rock with radius 2 sits at (5, 5). The nearest point of the tree is (3, 4). Each step is 0.4 long.

```text
random spot (6, 8) is 5 away
  0.4 / 5 = 0.08 of the way
  new point: (3 + 0.08 x 3, 4 + 0.08 x 4)
           = (3.24, 4.32)
  1.89 from the rock's centre: inside, dropped

random spot (3, 9) is 5 away
  new point: (3, 4.4)
  2.09 from the centre: clear, kept
```

One spot in ten is the goal itself. That pulls the tree toward it.

![RRT step](../assets/diagram-rrt-loop.png)

*Blue: pick a spot, find the nearest point. Purple: step. Yellow: check. Green: keep. Red: drop.*

[![Two steps](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber arrow: toward the random spot. Red: this step ends in the rock. Green: this one is kept.*

The path wanders, so cut it short: join two of its points by a straight line when no rock is in the way.

![Tree and path](../assets/fig-rrt-tree-path.png)

*Grey: rocks and tree. Blue: the first path, 17.96 long. Orange: after shortcuts, 14.86.*

![Shortcutting drops route points when a straight line is clear](../assets/diagram-shortcut.png)

*Red: the wiggly route. Yellow: is the line clear? Green: drop the points between. Grey: keep them.*

![Path lengths before and after shortcutting for each seed](../assets/fig-rrt-lengths.png)

*Blue: 20 first paths. Orange: after shortcuts. Dashes: the blocked straight line.*

<details><summary>The math (optional)</summary>

A step can cross a rock with both ends outside. So `seg_free` finds the step's closest point to the centre: `t = (c - a) . d / |d|^2`, held between 0 and 1, then compares that distance with the radius.

</details>

## Build It

```python
# from (0, 0) to (4, 0), rock at (2, 0.5) with radius 1 -> False, though both ends are clear
def seg_free(a, b, obstacles):
    d = b - a
    L2 = float(d @ d)
    for c, r in obstacles:
        t = 0.0 if L2 == 0 else float(np.clip((c - a) @ d / L2, 0, 1))
        if np.linalg.norm(a + t * d - c) <= r:                  # closest point of the step
            return False
    return True

# the heart of rrt()
for _ in range(iters):
    sample = goal if rng.random() < goal_bias else rng.uniform(lo, hi)
    i = int(np.argmin(np.linalg.norm(buf[:n] - sample, axis=1)))   # nearest point so far
    d = sample - buf[i]
    dist = np.linalg.norm(d)
    if dist == 0:
        continue
    new = buf[i] + d / dist * min(step, dist)                      # one short step
    if not seg_free(buf[i], new, obstacles):
        continue                                                   # touches a rock: drop it
    buf[n] = new
    parent.append(i)
    n += 1

# (0, 0), (3, 0), (3, 4) without rocks -> (0, 0), (3, 4)
def shortcut(path, obstacles, seed=0, tries=200):
    rng = np.random.default_rng(seed)
    p = list(path)
    for _ in range(tries):
        if len(p) < 3:
            break
        i, j = sorted(rng.choice(len(p), 2, replace=False))
        if j - i > 1 and seg_free(p[i], p[j], obstacles):
            p = p[: i + 1] + p[j:]
    return p
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/09-motion-planning/02-rrt -q
python3 phases/09-motion-planning/02-rrt/code/main.py
```

## Use It

With thousands of nodes, SciPy's `cKDTree(nodes).query(q)` finds the nearest one faster.

Sources: [RRT, Wikipedia](https://en.wikipedia.org/wiki/Rapidly-exploring_random_tree) and [CHOMP, Ratliff et al. 2009](https://www.ri.cmu.edu/pub_files/2009/5/icra09-chomp.pdf), both opened 2026-11-09.

## Ship It

`outputs/skill-rrt-path-check.md` reviews a path found by random sampling.

## Exercises

1. The nearest point is (0, 0), the random spot (3, 4), the step 1. Where is the new point?
2. A path goes (0, 0), (3, 0), (3, 4). How much does a clear shortcut save?
3. In `code/main.py` change `goal_bias=0.1` to `goal_bias=1`, so every spot is the goal. What happens?

<details><summary>Answers</summary>

1. 1 / 5 = 0.2 of the way: (0.6, 0.8).
2. 7 becomes 5, so 2.
3. `no path found`. The tree reaches the rock with 10 nodes and repeats the same blocked step until it gives up.

Site mission: fewer, 40 instead of 146. The tree crosses the field in fewer, bigger steps.

</details>
