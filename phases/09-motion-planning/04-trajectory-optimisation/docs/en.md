# Trajectory Optimisation

> Learn how to smooth a zigzag path without pushing it back into an obstacle.

**Type:** Build   **Prerequisites:** 09/03 Collision Checking   **Time:** ~15 minutes

## In Plain Words

A rover's route is a chain of waypoints pinned at the start and the flag, like a rubber band with obstacles in the way. The band pulls each waypoint toward the line between its neighbours. An obstacle pushes nearby waypoints outward.

The route settles where pull and push balance. Small moves lower the cost, a score of how bad the route is. Moves that are too big raise it.

## Key Terms

- **Waypoint**: one point on the route; the route is a chain of them.
- **Cost**: a single number scoring how bad a route is; lower is better.
- **Gradient**: the direction in which the cost rises fastest. Step the opposite way and the cost drops.
- **Gradient descent**: repeating small steps the opposite way to the gradient.
- **Penalty**: extra cost added when a waypoint gets too close to an obstacle.
- **Clearance**: the spare distance kept between the path and an obstacle.

## The Problem

Picture a robot arm following a path that avoids every obstacle but zigzags, wasting time and shaking the arm. Straightening it by hand pushes it back into an obstacle.

## The Concept

One waypoint hangs between two pins at height 0. An obstacle of radius 1 sits between the pins and wants it at 1.4 or higher: the radius plus a margin of 0.4. The waypoint starts at 0.2, inside:

```text
band pulls down:      2 x 0.2 - 0 - 0  = 0.4
obstacle pushes up:   16 x (1.4 - 0.2) = 19.2

move:    0.04 x (19.2 - 0.4) = 0.75
height:  0.2 + 0.75 = 0.95
```

Here 16 is the strength of the push and 0.04 the step size.

Repeat, and the push shrinks while the pull grows. They balance at 1.24:

```text
pull:  2 x 1.2444          = 2.49
push:  16 x (1.4 - 1.2444) = 2.49
```

![Cost loop](../assets/diagram-cost-loop.png)

*Blue: the waypoints. Purple: the cost and where it rises. Green: step the other way.*

![Two forces](../assets/diagram-two-forces.png)

*Blue: the band pulls. Red: the obstacle ("cup") pushes, or the step is too big. Green: balance.*

[![Pull and push](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Red arrows: pull and push. Dark disc: the obstacle. Blue band: moving. Green: settled.*

![Before and after](../assets/fig-before-after.png)

*Orange: before, through both obstacles. Green: after 4000 steps. Dashed: the safety margin.*

<details><summary>The math (optional)</summary>

The cost is half the sum of squared gaps between neighbours, plus `8 (r + margin - d)^2` for each point too close to an obstacle. Its slope gives the pull `2 x_i - x_{i-1} - x_{i+1}` and the push `16 (r + margin - d)`. Only the points are checked, so a stretch between two can still clip an obstacle.

</details>

## Build It

```python
# the point at height 0.2 above -> -18.8: the cost falls when it moves up
def grad(X, obstacles, ws=1.0, wo=8.0, margin=0.4):
    g = np.zeros_like(X)                                       # the two ends stay at 0
    g[1:-1] = ws * (2 * X[1:-1] - X[:-2] - X[2:])              # the band
    for c, r in obstacles:
        v = X[1:-1] - c
        d = np.linalg.norm(v, axis=1, keepdims=True)
        g[1:-1] -= 2 * wo * np.maximum(0.0, r + margin - d) * v / np.maximum(d, 1e-9)  # the obstacle
    return g

# the same point after 1 step -> height 0.95, after 8 steps -> 1.24
def optimise(X0, obstacles, iters=1000, lr=0.04, **w):
    X, hist = np.array(X0, float), []
    for _ in range(iters):
        X -= lr * grad(X, obstacles, **w)
        hist.append(cost(X, obstacles, **w)[0])
    return X, np.array(hist)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/09-motion-planning/04-trajectory-optimisation -q
python3 phases/09-motion-planning/04-trajectory-optimisation/code/main.py
```

## Use It

A ready-made SciPy minimiser takes the same cost and gradient, and a test compares them.

Sources: [CHOMP, Ratliff et al. 2009](https://www.ri.cmu.edu/pub_files/2009/5/icra09-chomp.pdf) (opened 2026-11-09).

## Ship It

`outputs/skill-path-smoothing-check.md` reviews a smoothed path for clearance, endpoints and step size.

## Exercises

1. No obstacle. The neighbours sit at heights 0 and 1. Where does the waypoint settle?
2. A waypoint at 1.0 has both neighbours at 0. The obstacle wants 1.4 and pushes 16 times the gap; the step size is 0.04. Work out pull, push and the next height.
3. In `code/main.py` change `iters=4000)` to `iters=4000, lr=0.5)`, much bigger steps. What is the last cost?

<details><summary>Answers</summary>

1. At 0.5, halfway: 2 x 0.5 - 0 - 1 = 0.
2. Pull 2.0, push 16 x 0.4 = 6.4. Move 0.04 x 4.4 = 0.18, so 1.18.
3. 24584.77 instead of 2.83. Every step overshoots.

Site mission: -0.657 m. Without the push, the band runs straight through the obstacles.

</details>
