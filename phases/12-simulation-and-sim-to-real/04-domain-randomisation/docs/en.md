# Domain Randomisation

> Learn how to tune a robot's controller (the program that drives its motors) so it works on many slightly different robots, not just one.

**Type:** Build   **Prerequisites:** 12/03 System Identification   **Time:** ~15 minutes

## In Plain Words

Arms leave the same assembly line, yet no two are alike. Gains (how hard the controller pushes and brakes) tuned on the average arm leave no margin, so some copies swing past the target.

Domain randomisation tunes the gains across many different simulated arms. A narrow range misses real differences. A wide range gives slow gains.

## Key Terms

- **Domain randomisation**: tuning a controller across many simulated robots whose numbers are randomly changed.
- **PD controller**: a program that sets a motor's push from how far the arm is off its target and how fast it moves.
- **Gains**: the two numbers that set how hard the controller pushes and brakes.
- **Width (`w`)**: how far each number may be changed, as a fraction of its plain value.
- **Settling**: staying close to the target.

## The Problem

Your controller works on the simulated arm and fails on the real one, which is a bit heavier, stickier and slower. Randomising the simulator can cover that, but how wide?

## The Concept

Take a plain arm, one 30% lighter and one 30% heavier. Each steps to a target at 1 rad. It passes if it settles by 0.8 s and never swings past 1.05 rad. A pass costs its settling time, a fail 2 s:

```text
arm         gains A        gains B
light       0.50           0.53
plain       0.40           0.58
heavy       2.00 (fails)   0.46
average     0.97           0.52
```

Gains A were tuned on the plain arm alone. The heavy arm swings to 1.1 rad. Gains B, tuned across many arms, win on average.

![Test loop](../assets/diagram-dr-loop.png)

*Blue: pick a width. Yellow: random arms. Purple: the same gains on each. Green: the score.*

![Randomisation ranges too narrow, well matched, and too wide](../assets/diagram-dr-widths.png)

*Red: too narrow, fails. Green: matches, reliable and fast. Yellow: too wide, reliable but slow.*

![Width results](../assets/fig-dr-width.png)

*Orange: tuned on the average arm. Blue: across width 0.3. Green: across 0.6. Right: cost is lowest at the real spread (dashed).*

[![Same 12 arms](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green: tuned across 0.3. Blue: 0.6. White lamps light as arms settle, green first.*

<details><summary>The math (optional)</summary>

Every number is multiplied by `1 + w * U`, with `U` random between -1 and 1. `tune()` tries 18 x 18 pairs of `kp` and `kd` and keeps the lowest mean cost. On 300 test arms, gains tuned across 0.3 cost 0.53 s on average. Gains tuned across 0.6 cost 0.59 s.

</details>

## Build It

```python
# width 0.3, plain inertia (heaviness) 0.05 -> random values from 0.035 to 0.065
def sample(width, n, rng) -> dict:
    return {k: v * (1 + width * rng.uniform(-1, 1, n)) for k, v in NOM.items()}

# one column of angles per arm -> passed or not, and the settling time
def score(q):
    out = np.abs(q - REF) > BAND                                    # further than 0.05 rad from the target
    settle = (len(q) - np.argmax(out[::-1], 0)) * DT * out.any(0)   # the last moment it was outside
    return (settle <= SETTLE) & (q.max(0) < OVERSHOOT), settle

# evaluate(4.508, 0.705, 0.3, 300, 7) -> about (0.57, 1.10): 57% pass, mean cost 1.10 s
def evaluate(kp, kd, width, n, seed):
    ok, st = score(simulate(sample(width, n, np.random.default_rng(seed)), np.full(n, kp), np.full(n, kd)))
    return float(ok.mean()), float(np.where(ok, st, FAIL).mean())

# tune(0.3, 40, 1) -> about (7.7, 1.35): the pair of gains with the lowest mean cost on 40 random arms
def tune(width, n, seed, kps=KPS, kds=KDS):
    kp, kd = (g.ravel() for g in np.meshgrid(kps, kds, indexing="ij"))
    P = sample(width, n, np.random.default_rng(seed))
    ok, st = score(simulate({k: np.tile(v, len(kp)) for k, v in P.items()}, np.repeat(kp, n), np.repeat(kd, n)))
    cost = np.where(ok, st, FAIL).reshape(len(kp), n).mean(1)
    return float(kp[cost.argmin()]), float(kd[cost.argmin()])
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/12-simulation-and-sim-to-real/04-domain-randomisation -q
python3 phases/12-simulation-and-sim-to-real/04-domain-randomisation/code/main.py
```

## Use It

In MuJoCo you can scale an arm's mass, damping and friction before each run.

Sources: MuJoCo 3.11.0 Python bindings (2026-11-09).

## Ship It

`outputs/skill-randomisation-range.md` picks and checks a randomisation range.

## Exercises

1. An arm's friction is 0.05 and the width is 0.2. What are the smallest and largest friction?
2. Two arms settle in 0.5 s and 0.6 s, one fails (2 s). What is the average cost?
3. In `code/main.py` change `kd, 0.3, 300, 7)` to `kd, 0.6, 300, 7)`, so the test arms differ twice as much (the printed text still says 0.3). Which gains win?

<details><summary>Answers</summary>

1. 0.05 x 0.8 = 0.04 and 0.05 x 1.2 = 0.06.
2. (0.5 + 0.6 + 2) / 3 = 1.03 s.
3. Width 0.6 with 0.91, against 0.74 and 0.48. Match the width to the real spread.

Site mission: yes. Tuning on 0.15 gives 0.88, on 0.0 only 0.57. Tuning on 0.3 gives 0.99.

</details>
