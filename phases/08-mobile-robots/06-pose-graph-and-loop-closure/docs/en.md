# Pose Graph and Loop Closure

> Learn how recognising a place you have been before can straighten a whole drifted trip at once.

**Type:** Build   **Prerequisites:** 08/05 Scan Matching with ICP   **Time:** ~15 minutes

## In Plain Words

A rover drives a square, but wheel errors leave it away from the start. Moving only the last stop leaves the earlier stops wrong.

A pose graph joins each stop to the next with a spring, the measured move. Recognising the start adds one more spring. All poses then shift together so every spring stretches as little as possible. A false match adds a wrong spring and bends the map.

## Key Terms

- **Pose graph**: a chain of poses (a position plus the direction it faces) joined by measurements that act like springs.
- **Loop closure**: recognising a place already visited, which adds one more spring.
- **Residual**: how far a spring is stretched, the guess minus the measurement.

- **rms error**: the typical distance between a pose and where the robot really was.

## The Problem

Picture a robot driving around a square. Wheel counts say it ended 1.4 m from the start, but the last laser scan looks just like the first. Fixing only the last position leaves the rest of the trip bent.

## The Concept

A rover drives forward twice and back once, on a line. It ends where it began, but its wheels say:

```text
moves:   +1.1   +1.1   -2.0
stops:    1.1    2.2    0.2   0.2 m off
```

Recognising the start adds a fourth spring: the last stop should be at 0. Compare two repairs by the squared stretches:

```text
move only the last stop:
  one spring takes 0.2:    0.2^2      = 0.04
share it among all four:
  0.2 / 4 = 0.05 each:     4 x 0.05^2 = 0.01
  stops:  1.05   2.10   0.05
```

Sharing wins, and it also moves the old stops.

![Poses are unknowns joined by springs, plus one loop spring](../assets/diagram-posegraph-springs.png)

*Grey: the start, held. Blue: free poses. Arrows: springs.*

[![False loop closure bends the map; true one closes it](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: the added spring. Green: a true match closes the square. Blue: a false match bends it.*

![Odometry drifts, a closure edge is added, all poses re-solve](../assets/diagram-posegraph-pipeline.png)

*Red: drift. Yellow: the start is recognised. Purple: add a spring, solve. Green: closed.*

![Before and after](../assets/fig-posegraph-loop.png)

*Grey: the true square. Orange: wheels only, 1.42 m off at the end. Green: after closing.*

<details><summary>The math (optional)</summary>

Each stretch is `between(x_i, x_j) - z`, times a weight: a trusted spring is stiffer. Gauss-Newton treats the stretches as straight-line changes, solves that easier problem, moves there and repeats. Moving the whole map stretches nothing, so pose 0 is held.

</details>

## Build It

```python
# a = (1, 0) facing up, b = (1, 2) facing up -> (2, 0, 0): b is 2 m straight ahead of a
def between(a, b):
    c, s = np.cos(a[2]), np.sin(a[2])
    dx, dy = b[:2] - a[:2]
    return np.array([c * dx + s * dy, -s * dx + c * dy, wrap(b[2] - a[2])])

# poses 1.0 m apart, measured 1.1 m, weight 1 -> stretch -0.1
def residuals(X, edges):
    out = []
    for i, j, z, w in edges:
        e = between(X[i], X[j]) - z
        e[2] = wrap(e[2])
        out.append(w * e)
    return np.concatenate(out)

# the line trip above -> stops 0, 1.05, 2.10, 0.05
def solve(X0, edges, iters=15):
    X, free = X0.copy(), range(1, len(X0))          # pose 0 stays where it is
    costs = [float(residuals(X, edges) @ residuals(X, edges))]
    for _ in range(iters):
        J, r = jacobian(X, edges, free), residuals(X, edges)
        dx = np.linalg.lstsq(J, -r, rcond=None)[0].reshape(-1, 3)
        X[1:] += dx                                 # all other poses move together
        X[:, 2] = wrap(X[:, 2])
        costs.append(float(residuals(X, edges) @ residuals(X, edges)))
    return X, np.array(costs)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/06-pose-graph-and-loop-closure -q
python3 phases/08-mobile-robots/06-pose-graph-and-loop-closure/code/main.py
```

## Use It

Build this graph in g2o, a graph-optimisation library, and compare positions with `solve()`.

Sources: Kümmerle et al., g2o: A General Framework for Graph Optimization (ICRA 2011), http://ais.informatik.uni-freiburg.de/publications/papers/kuemmerle11icra.pdf (abstract read, 2026-11-10).

## Ship It

`outputs/skill-pose-graph-check.md` audits a pose-graph solve for a missing anchor and a false closure.

## Exercises

1. Four moves on a line end 0.5 m from the start. A loop spring joins them. How much does each spring take?
2. Three perfect moves end at 1 m, but a false match says that is the start. What happens to each move?
3. In `code/main.py` change `side=5` to `side=10`. Does closing the longer loop still help?

<details><summary>Answers</summary>

1. 0.5 / 5 = 0.1 m, because there are five springs.
2. Each is bent by 1 / 4 = 0.25 m, though all were right.
3. Yes. The wheels end 5.97 m off, and the rms error falls from 3.08 to 0.07 m.

Site mission: yes, 0.13 m. Before closing it was 1.35 m.

</details>
