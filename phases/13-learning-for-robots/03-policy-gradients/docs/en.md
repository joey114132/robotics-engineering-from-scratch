# Policy Gradients

> Learn how a robot can improve from points alone, with no teacher, and why the learning wobbles.

**Type:** Build   **Prerequisites:** 13/01 Imitation from Demonstrations   **Time:** ~15 minutes

## In Plain Words

A toy car must stop on a line, and nobody tells it how. Each try earns points, more when it ends nearer the line. You change its steering rule so moves from high-scoring tries become more likely.

## Key Terms

- **Reward-to-go**: the points collected from now until the end of the try.
- **Return**: the total points of one try (an episode).
- **Policy gradient**: nudging the policy toward moves that scored above average.
- **Baseline**: an average subtracted from the score so good moves stand out.
- **Variance**: how much a result jumps around between runs.

## The Problem

A toy car must stop on a line and nobody can show it how. You can only score each try. Random tries score wildly, so two training runs with the same settings can look very different.

## The Concept

Four tries from the same start end with these scores. For each try, subtract the average of the other three:

```text
score   others' average   push
35.9    29.9              +6.0
34.9    30.3              +4.6
27.6    32.7              -5.1
27.3    32.8              -5.5
```

Otherwise all four are pushed up by about 30, even the bad ones. The average you subtract is the baseline.

Do not judge a run by its last score: a shaky run can end high too. `main.py` also prints the worst score after update 20: 32.72 without a baseline, 43.31 with one.

![REINFORCE loop](../assets/diagram-reinforce-loop.png)

*Blue: steer with some randomness. Yellow: add up the points. Purple: weigh each move by them. Green: nudge the rule.*

![A baseline keeps only differences between returns](../assets/diagram-baseline-effect.png)

*Yellow: the four scores. Red: used as they are, every move goes up. Green: after subtracting, only the better ones do.*

![Learning curves with and without a baseline](../assets/fig-reinforce-baseline.png)

*Orange: raw scores. Blue: with a baseline. Left: blue climbs steadily. Right: blue's nudges spread a third as wide.*

[![Cars with arrows](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue arrows: raw scores, nearly equal. Then green pushes up and red pushes down. The amber line is the target.*

<details><summary>The math (optional)</summary>

The move is `a = w*x + b` plus noise of size `sigma`. Its nudge direction is `(a - w*x - b) / sigma**2` times `(x, 1)`, multiplied by reward-to-go minus baseline. The baseline comes from other tries, so it leaves the average nudge unchanged.

</details>

## Build It

```python
# reward_to_go([2, 3, 1]) -> [6, 4, 1]: points from each step to the end
def reward_to_go(r):
    return np.cumsum(r[::-1])[::-1]

# plays `batch` tries, returns the average nudge for (w, b) and the average score
def grad_estimate(theta, rng, batch, baseline):
    eps = [episode(theta, rng) for _ in range(batch)]
    G = np.array([reward_to_go(r) for _, _, r in eps])
    b = (G.sum(0) - G) / (batch - 1) if baseline else np.zeros_like(G)   # average of the other tries
    g = np.zeros(2)
    for i, (xs, acts, _) in enumerate(eps):
        g += sum(score(theta, x, a) * (G[i, t] - b[i, t]) for t, (x, a) in enumerate(zip(xs, acts)))
    return g / batch, G[:, 0].mean()
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/03-policy-gradients -q
python3 phases/13-learning-for-robots/03-policy-gradients/code/main.py
```

## Use It

Compare how much the nudges jump around across runs before comparing final scores.

Sources: OpenAI Spinning Up, "Intro to Policy Optimization", opened 2026-11-09.

## Ship It

`outputs/skill-policy-gradient-debug.md` lists what to measure when a run is unstable.

## Exercises

1. A try earns 2, 3 and 1 points in three steps. What is the reward-to-go at each step?
2. Two tries score 10 and 4. What are their pushes with the other try as baseline?
3. In `code/main.py` change `0.2, 15, 0.5, 3.0` to `0.2, 15, 0.5, 6.0`, 3 free points more in each of 15 steps. Which run suffers?

<details><summary>Answers</summary>

1. 6, 4 and 1.
2. 10 - 4 = +6 and 4 - 10 = -6.
3. The one without a baseline: its worst score is 44.28, against 88.31. With the baseline all that changes is 45 extra points.

Site mission: the run without the baseline. Its worst score falls to 7.98, the other's only to 42.27.

</details>
