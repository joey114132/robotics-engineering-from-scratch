# Behaviour Cloning Pitfalls

> Learn why a robot that copies an expert works at first and then drifts off, and how to fix it.

**Type:** Build   **Prerequisites:** 13/01 Imitation from Demonstrations   **Time:** ~15 minutes

## In Plain Words

A rover learns to drive round a pillar from clean runs with no bumps. One bump pushes it to a spot none of those runs visited, where its steering is a poor guess.

DAgger lets the rover drive first. The expert then marks, for each spot the rover reached, the move it should have made, and the rover learns again from them.

## Key Terms

- **Behaviour cloning**: training a policy to copy an expert's actions at recorded spots.
- **Compounding error**: a small slip leads to an unfamiliar spot, which causes a bigger slip.
- **Rollout**: one test drive of a policy from a start spot.
- **Learner**: the policy being trained.
- **DAgger**: the learner drives, the expert marks the right move at the spots it reached, and the marks join the training data.

## The Problem

A rover that copied your driving scores well on saved demonstrations, yet on the floor it drifts off the path. Training only checked spots you drove through.

## The Concept

A wheel slips once, at step 3 of a 100-step drive. How many steps go badly?

```text
the rover finds its way back:   1
it never finds its way back:    98
```

That is the snowball. A slip puts the rover where no demonstration went. There its steering is a guess, so it strays further.

DAgger teaches the way back. The learner drives, and the expert marks the right move at every spot it reached. A drive saves 120 spots:

```text
4 clean drives         4 x 120 =  480
4 rounds of 5 drives  20 x 120 = 2400
all spots                        2880
```

![Drift loop](../assets/diagram-drift-loop.png)

*Follow the numbers. Yellow: the bump. Red: no example, a poor guess, a bigger error.*

![DAgger loop](../assets/diagram-dagger-loop.png)

*Blue: the rover drives. Purple: the expert marks. Yellow: the marks join the data. Green: train again.*

![Drift and success](../assets/fig-cloning-drift.png)

*Left: the steering error of plain copying (orange) grows, DAgger's (blue) stays low. Right: success rises with each round toward the expert's (dashed).*

[![Two rovers](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: the gap to the nearest taught spot. Blue copied the grey lines only. Green also learned the white dots.*

<details><summary>The math (optional)</summary>

Each step adds `0.05 * 0.8` times a random number to the position, about 4 cm. If the learner errs with chance `e` per step on the expert's own states, the extra cost of a drive of `T` steps can grow like `T*T*e` (Ross, Gordon and Bagnell).

</details>

## Build It

```python
# 4 clean drives -> 480 spots and the expert's move at each
def collect(rng, n):
    xs = [rollout(expert, x0, rng, noise=0.0)[:-1] for x0 in starts(rng, n)]
    X = np.vstack(xs)
    return X, np.array([expert(x) for x in X])

# rounds=0 is plain copying (480 spots), rounds=4 ends with 2880 spots
def dagger(rng, n_demos, rounds, per_round=5, labels=False):
    X, A = collect(rng, n_demos)
    pol = fit_knn(X, A)
    for _ in range(rounds):
        V = np.vstack([rollout(pol, x0, rng)[:-1] for x0 in starts(rng, per_round)])   # the learner drives
        X, A = np.vstack([X, V]), np.vstack([A, [expert(x) for x in V]])               # the expert marks
        pol = fit_knn(X, A)                                                            # learn again
    return pol, ((X, A) if labels else X)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/02-behaviour-cloning-pitfalls -q
python3 phases/13-learning-for-robots/02-behaviour-cloning-pitfalls/code/main.py
```

## Use It

Often the expert is not around while the robot drives, so a person marks the spots later.

Sources: Ross, Gordon and Bagnell, arXiv:1011.0686, opened 2026-11-09.

## Ship It

`outputs/skill-cloning-drift-audit.md` is a procedure for finding compounding error.

## Exercises

1. A slip at step 40 of 120, and no way back. How many bad steps?
2. 480 spots are saved, and a drive adds 120. How many after 2 rounds of 5 drives?
3. In `code/main.py` change `per_round=5` to `per_round=1`, one new drive per round. Guess the success after 4 rounds, then run it.

<details><summary>Answers</summary>

1. Steps 40 to 120: 81.
2. 480 + 10 x 120 = 1680.
3. 0.87 instead of 0.93. Even 4 marked drives help a lot: plain copying has 0.53.

Site mission: one round lifts success from 0.53 to 0.86. Six rounds reach 0.94, so the first one does most of the work.

</details>
