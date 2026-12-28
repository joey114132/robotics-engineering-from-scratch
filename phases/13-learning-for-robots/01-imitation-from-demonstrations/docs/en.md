# Imitation from Demonstrations

> Learn how to teach a robot by showing it examples instead of writing rules.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A small rover must drive around a pillar to a goal, and nobody has written its rules. You drive it a few times and record, at each spot, which way you steered.

The rover then looks up the nearest recorded spots and steers as you did.

## Key Terms

- **Imitation learning**: teaching a robot by showing it examples of an expert doing the task.
- **Observation**: what the robot senses. Here it is its spot on the floor.
- **Action**: what the robot does next. Here it is a driving direction.
- **Policy**: the rule that turns an observation into an action.
- **Least squares**: a way to pick the numbers so the model misses the examples by as little as possible. Here it gives one straight rule.
- **Nearest neighbours**: a method that copies, or averages, the actions of the closest examples.

## The Problem

You want a toy rover to drive around a pillar from any starting spot. Writing rules, or a reward (a score for how well it did), takes days. Driving it by hand a few times is easy and cheap.

## The Concept

An expert drove past the pillar on both sides. Two saved spots, just left and right of the middle line:

```text
spot            forward   sideways
0.1 m left       0.51      +0.86
0.1 m right      0.51      -0.86
average          0.51       0.00
```

One straight rule must serve both spots, so it ends up near the average: straight into the pillar. Copying the 3 closest examples keeps the sides apart. A rover 0.1 m left of the line finds only "left" examples nearby:

```text
(0.80 + 0.83 + 0.67) / 3 = 0.77    goes left
```

![Expert drives, pairs are recorded, a policy is fitted](../assets/diagram-imitation-pipeline.png)

*Blue: an expert drives. Yellow: spots and steering are saved. Purple: a rule is fitted. Green: the rover drives alone.*

![Two rules](../assets/diagram-imitation-fits.png)

*Yellow: the same examples. Red: one straight rule hits the pillar. Green: copying the 3 nearest goes around.*

![Two imitation methods: success by demonstration count, plus rollouts](../assets/fig-imitation-success.png)

*Blue: closest examples. Orange: the straight rule. Left: average success over 8 runs, by number of demonstrations. Right: three test drives, with the expert dashed.*

[![One vs ten](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue learned from the one blue line and hits the pillar. Green learned from the ten green lines and reaches the amber goal.*

<details><summary>The math (optional)</summary>

A policy maps a position `x` to a velocity. Least squares picks the matrix `W` that makes the summed squared gap between `W x` and the expert's velocity smallest. Real robots mostly use a neural network (a large trained model) instead of either rule.

</details>

## Build It

```python
# 10 demonstrations -> 1200 saved spots X and 1200 moves A
def collect(rng, n_demos, policy=expert):
    runs = [rollout(policy, x0) for x0 in random_starts(rng, n_demos)]
    return np.vstack([r[0][:-1] for r in runs]), np.vstack([r[1] for r in runs])

# 10 drives, seed 0: at (-0.5, 0.1) the 3 closest moves average to (0.62, 0.77): forward and left
def fit_knn(X, A, k=3):
    def policy(x):
        idx = np.argsort(((X - x) ** 2).sum(1))[:k]   # the k closest saved spots
        return A[idx].mean(0)                         # average their moves
    return policy

# 10 drives, seed 0: at (-0.5, 0.1) the straight rule gives (0.99, -0.03): straight on
def fit_linear(X, A):
    feats = lambda x: np.append(x, 1.0)
    W, *_ = np.linalg.lstsq(np.array([feats(x) for x in X]), A, rcond=None)
    return lambda x: feats(x) @ W

# True only if the drive never enters the pillar's circle and ends within 0.1 m of the goal
def success(xs) -> bool:
    hit = (np.linalg.norm(xs - OBST, axis=1) < R_OBST).any()
    return bool(not hit and np.linalg.norm(xs[-1] - GOAL) < 0.1)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/01-imitation-from-demonstrations -q
python3 phases/13-learning-for-robots/01-imitation-from-demonstrations/code/main.py
```

## Use It

A test checks our neighbour search against SciPy's `cKDTree`, a ready-made nearest-neighbour finder.

Sources: Ross, Gordon and Bagnell, arXiv:1011.0686 (opened 2026-11-09).

## Ship It

`outputs/skill-imitation-data-check.md` judges a demonstration set before training.

## Exercises

1. A rover's 3 closest examples steer +0.9, +0.6 and -0.3 sideways. What does it do?
2. Each drive saves 120 spots. How many pairs do ten drives give?
3. In `code/main.py` change `k=3):` to `k=30):`, so 30 examples are averaged. What happens with 3 demonstrations?

<details><summary>Answers</summary>

1. 1.2 / 3 = +0.4. Still left, but only about half as firmly as the 0.77 above.
2. 10 x 120 = 1200.
3. Success falls from 0.92 to 0.7. Thirty neighbours reach over to the other side, so left and right mix again.

Site mission: 5 demonstrations. 2 give 0.55, 5 give 0.9 and 20 give 1.0.

</details>
