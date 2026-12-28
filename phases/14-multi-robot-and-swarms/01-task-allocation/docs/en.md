# Task Allocation

> Learn how to hand out jobs to a team of robots so the total travel is smallest.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Five toy cars each need a different pad (a marked parking spot). If every car takes the nearest free pad in turn, the last car may be left with a pad across the floor.

Task allocation compares every car-to-pad distance. The Hungarian method may revise earlier matches to find the smallest total.

## Key Terms

- **Task allocation**: deciding which robot does which job.
- **Greedy**: picking what looks best right now without looking ahead.
- **Assignment**: a one-to-one pairing of robots and jobs. With more robots than jobs, add pretend jobs at distance zero.
- **Cost matrix `C`**: a table of how far each robot is from each job.
- **Hungarian method**: a step-by-step way to find the assignment with the lowest total distance. Tests check it against trying every pairing and against SciPy.

## The Problem

A warehouse has ten robots and ten pick-up points. If each robot grabs the closest free point in turn, the last one may cross the whole floor.

## The Concept

Five cars and five pads. Cars 1 and 2 take pads 2 and 4 either way. The other three decide the rest:

```text
metres    pad 1   pad 3   pad 5
car 3     0.65    0.69    1.53
car 4     0.52    1.43    1.14
car 5     2.36    2.22    0.77
```

Greedy goes in order. Car 3 takes pad 1. Car 4 wanted that one, so it takes pad 5. Car 5 is left with pad 3:

```text
greedy   0.65 + 1.14 + 2.22 = 4.01 m
best     0.69 + 0.52 + 0.77 = 1.98 m
```

If car 3 gives up 4 cm, the others save about 2 m. The Hungarian method may undo early pairs. With cars 1 and 2 the totals are 5.3 m and 3.3 m.

![Greedy trap](../assets/diagram-greedy-trap.png)

*Blue: take the nearest free pad. Yellow: car 4 takes pad 5. Red: car 5 pays for it.*

![Optimal idea](../assets/diagram-optimal-idea.png)

*Blue: the distance table. Purple: adjust prices, swap pairs. Green: the smallest total.*

![Assignment map](../assets/fig-assignment-map.png)

*Another floor: ten robots (dots), ten jobs (squares). Orange: greedy. Blue: the best.*

![Cost gap](../assets/fig-cost-gap.png)

*Blue dot: one random floor. Orange: the average. At 1.2 greedy drives 20% further than the best.*

[![Five cars](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: the pads. Blue: greedy, and car 5 crosses the floor. Green: the best pairs, all short.*

<details><summary>The math (optional)</summary>

`hungarian()` gives each robot a price `u` and each job a price `v`. A pair may match when its distance equals `u + v`. Prices shift until everyone is matched. That takes about `n**3` steps. Trying every pairing takes `n!`.

</details>

## Build It

```python
# a robot at (0, 0) and a job at (3, 4) -> distance 5
def cost_matrix(robots, tasks) -> np.ndarray:
    return np.linalg.norm(np.asarray(robots)[:, None] - np.asarray(tasks)[None], axis=2)

# distances [[1, 2], [2, 9]], pairs [1, 0] -> 2 + 2 = 4
def total(C, assign) -> float:
    return float(sum(C[i, j] for i, j in enumerate(assign)))

# distances [[1, 2], [2, 9]] -> [0, 1]: robot 0 takes job 0, robot 1 is left with job 1
def greedy(C) -> list:
    free, out = set(range(len(C))), []
    for row in C:
        j = min(free, key=lambda k: row[k])   # nearest job still free
        free.remove(j)
        out.append(j)                         # never changed again
    return out

# hungarian(C) on the same distances -> [1, 0]. Its key line compares a distance with two prices:
cur = C[i0 - 1, j - 1] - u[i0] - v[j]         # 0 means this pair is ready to match
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/14-multi-robot-and-swarms/01-task-allocation -q
python3 phases/14-multi-robot-and-swarms/01-task-allocation/code/main.py
```

## Use It

SciPy, a Python maths library, has `scipy.optimize.linear_sum_assignment` for the same problem.

Sources: SciPy docs, `linear_sum_assignment` (opened 2026-11-09).

## Ship It

`outputs/skill-task-allocation.md` picks an assignment method.

## Exercises

1. Car A is 1 m from pad 1 and 2 m from pad 2. Car B is 2 m and 9 m away. What are the greedy total (A first) and the best?
2. In how many ways can 4 cars take 4 pads?
3. In `code/main.py` change `default_rng(0)` to `default_rng(1)`, a new random floor. How much further does greedy drive?

<details><summary>Answers</summary>

1. Greedy 1 + 9 = 10 m, best 2 + 2 = 4 m.
2. 4 x 3 x 2 x 1 = 24.
3. 1.61 against 1.51, about 6% more. On the first floor it was 1%. The gap depends on the floor.

Site mission: it grows, from 2.25 against 2.23 to 8.19 against 6.14.

</details>
