# Consensus

> Learn how robots that only talk to their neighbours can still agree on one number, and what makes it slow.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Eight toy cars each point a different way and see only their neighbours. Every tick a car turns a little toward the headings it sees. The average heading never changes.

Cars linked by chains of neighbours settle on that average. Groups with no link between them each settle on their own average. A turn that is too big overshoots.

## Key Terms

- **Consensus**: all robots agreeing on one value by talking only to neighbours.
- **Neighbour table (`L`)**: a table of which robots can talk to each other. Its proper name is the graph Laplacian.
- **Agreement speed (`lambda2`)**: one number, read off the neighbour table, that sets how fast the robots agree.
- **Step size (`eps`)**: how far each robot moves toward its neighbours per tick.

## The Problem

Eight robots each measure the same thing with a different error, and each hears only a few nearby robots. They should all reach the group average.

## The Concept

A car's heading is 7. Its two neighbours have 2 and 0. The step size is 0.05:

```text
gaps    (2 - 7) + (0 - 7) = -12
step    0.05 x -12        = -0.6
new     7 - 0.6           = 6.4
```

Every car does this at once. Why does the average stay put? Take two cars, step size 0.25:

```text
tick     A      B      average
0        7      3      5
1        6      4      5
2        5.5    4.5    5
```

What A gives up, B gains. They meet at 5.

More links, faster news. Eight cars in a ring need 281 ticks to agree, and 19 when everyone sees everyone. Two separate groups never agree.

![One robot steps toward its neighbours' average each tick](../assets/diagram-consensus-update.png)

*Follow the numbers. Blue: see the neighbours. Purple: gaps and small step. Green: the new heading.*

![Modes decay](../assets/diagram-consensus-modes.png)

*Red: the gap to close. What remains of it after a tick: yellow, ring, 97%. Green, all linked, 60%. Red, two groups, all of it.*

![Three networks](../assets/fig-consensus-states.png)

*Coloured line: one car. Dashed: the starting average. Ring: slow. All linked: fast. Two groups: two answers.*

![Decay rate](../assets/fig-rate-vs-lambda2.png)

*Colours: four kinds of network, all on one line. `lambda2` sets the speed.*

[![Car clip](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green: the car in the example. Blue: its neighbours. Amber arrows: headings. Dark: green's start.*

<details><summary>The math (optional)</summary>

One tick is `x <- (I - eps L) x`. The slowest part of the disagreement shrinks by `1 - eps * lambda2` per tick: 0.97 on the ring (`lambda2` 0.586), 0.6 with everyone linked (8). If `eps` times the largest eigenvalue `lambda_max` passes 2, the headings blow up.

</details>

## Build It

```python
# ring(4) -> each robot is linked to the one before and the one after
def ring(n) -> np.ndarray:
    A = np.zeros((n, n))
    for i in range(n):
        A[i, (i + 1) % n] = A[(i + 1) % n, i] = 1
    return A

# first row for ring(4): [2, -1, 0, -1], two neighbours counted, each marked -1
def laplacian(A) -> np.ndarray:
    return np.diag(A.sum(axis=1)) - A

# ring of 8 -> 0.586, everyone linked -> 8, two separate groups -> 0
def lambda2(L) -> float:
    return float(np.linalg.eigvalsh(L)[1])

# two linked cars [7, 3] with eps 0.25 -> [6, 4], then [5.5, 4.5]
def run(x0, A, eps, steps) -> np.ndarray:
    M = np.eye(len(A)) - eps * laplacian(A)
    out = [np.asarray(x0, float)]
    for _ in range(steps):
        out.append(M @ out[-1])     # every robot steps at once
    return np.array(out)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/14-multi-robot-and-swarms/02-consensus -q
python3 phases/14-multi-robot-and-swarms/02-consensus/code/main.py
```

## Use It

NumPy, a Python maths library, can cross-check `lambda2` with `numpy.linalg.eigvalsh`.

Sources: Wikipedia, Algebraic connectivity (opened 2026-11-09). `lambda2` is above 0 exactly when the network is connected.

## Ship It

`outputs/skill-consensus.md` checks a graph and step size.

## Exercises

1. A car's heading is 4, its neighbours have -1 and 1. Where is it after one tick with step size 0.05?
2. Cars at 7 and 3 use step size 1. What happens?
3. In `code/main.py` change `A, 0.05)` to `A, 0.1)`. How many ticks now?

<details><summary>Answers</summary>

1. 4 + 0.05 x (-5 - 3) = 3.6.
2. They swap: 3 and 7, then 7 and 3, forever.
3. Ring 139 instead of 281, all linked 6 instead of 19.

Site mission: the all-linked group, 0.3 x 8 = 2.4 is above 2. The ring, 0.3 x 4 = 1.2, agrees in 44 ticks.

</details>
