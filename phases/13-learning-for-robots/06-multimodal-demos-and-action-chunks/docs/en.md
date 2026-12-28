# Multimodal Demonstrations and Action Chunks

> Learn why a robot trained on two different good answers can pick a bad middle one, and how to make it pick one.

**Type:** Build   **Prerequisites:** 13/01 Imitation, 13/02 Cloning Pitfalls   **Time:** ~15 minutes

## In Plain Words

Half the example drives pass a pillar on the left, half on the right. Both work, but averaging them steers straight at the pillar.

A chunk is the next few steps copied from one demonstration, so the rover commits to one side. Where chunks overlap, the old and new plans are blended. If the new one heads the other way, the blend goes straight at the pillar.

## Key Terms

- **Multimodal**: having several different correct answers, called modes.
- **Mean policy**: a rule that takes the average of the nearby demonstrated moves.
- **Action chunk**: the next few actions, chosen together.
- **Sampler**: picks one demonstration at random instead of averaging.
- **Wobble (jitter)**: how much the action changes from step to step. High wobble looks shaky.

## The Problem

Average the left demos with the right ones and the rover drives into the pillar.

## The Concept

One demonstration steers 0.054 left, its mirror image 0.054 right. The average is 0: straight at the pillar. So pick one.

Picking again at every step would wobble. So the rover copies chunks of 8 steps, a new one every 4. Where two overlap, the new one's share grows. The old plan steers 0.05 left:

```text
new chunk's share      0.2   0.4   0.6   0.8
new one flips side     0.03  0.01 -0.01 -0.03
new one agrees         0.05  0.05  0.05  0.05
```

Flipped, it adds up to 0: the pillar again. So each new chunk must agree with the old one.

![Average or commit](../assets/diagram-average-or-commit.png)

*Red: averaging hits the pillar. Green: picking one side clears it.*

![Chunk overlap](../assets/diagram-chunk-overlap.png)

*Blue: two chunks. Purple: the blend. Green: both on the same side.*

![Chunk fan](../assets/fig-chunk-fan.png)

*Left, orange: the average. Middle, blue: 40 sampled drives. Right: longer chunks wobble less (blue) and clear it more often (orange).*

[![Steps vs chunks](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue picks again at every step and wobbles. Green follows chunks and glides.*

<details><summary>The math (optional)</summary>

A demonstration's weight shrinks with its squared distance from the rover (scale `SIGMA`) and with the squared gap between its chunk and the steps already planned, the `prefix` (scale `SIGMA_A`). A small `SIGMA_A` means a new chunk must agree closely.

</details>

## Build It

```python
# at the start with H=8 -> the next 8 moves of one demonstration, left or right
def sample_chunk(P, A, x, H, rng, prefix=None):
    j = ((P[:, :-1] - x) ** 2).sum(2).argmin(1)                       # nearest spot on each demo
    pad = np.concatenate([A, np.zeros((len(A), H, 2))], 1)
    chunks = np.array([pad[d, j[d]:j[d] + H] for d in range(len(P))])
    logw = -((P[np.arange(len(P)), j] - x) ** 2).sum(1) / (2 * SIGMA**2)
    if prefix is not None:                                            # must agree with the old plan
        logw -= ((chunks[:, :len(prefix)] - prefix) ** 2).sum((1, 2)) / (2 * SIGMA_A**2)
    w = np.exp(logw - logw.max())
    return chunks[rng.choice(len(P), p=w / w.sum())]                  # pick one, never average

# H=8, overlap=4 -> a new chunk every 4 steps, the new one's share is 0.2, 0.4, 0.6, 0.8, then 1
def rollout_chunks(P, A, x0, H, overlap, rng, steps=60):
    x, path, stride, new = np.array(x0, float), [np.array(x0, float)], H - overlap, None
    for t in range(steps):
        if t % stride == 0:
            old, new, t1 = new, sample_chunk(P, A, x, H, rng, None if new is None else new[stride:]), t
        k = t - t1
        w = (k + 1) / (overlap + 1) if old is not None and k < overlap else 1.0
        a = w * new[k] + (1 - w) * old[k + stride] if w < 1 else new[k]
        x = x + a
        path.append(x)
    return np.array(path)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/06-multimodal-demos-and-action-chunks -q
python3 phases/13-learning-for-robots/06-multimodal-demos-and-action-chunks/code/main.py
```

## Use It

Real robots use a neural network (a learning program) that outputs a whole chunk. A longer chunk reacts more slowly.

Sources (abstracts, 2026-11-10): Zhao et al., arXiv:2304.13705; Chi et al., arXiv:2303.04137.

## Ship It

`outputs/skill-multimodal-demo-check.md` finds modes a mean policy would average.

## Exercises

1. Five demonstrations steer +0.06, one steers -0.06. What is the average? Is it still 0?
2. A new chunk starts every 4 steps. How many start in 40 steps?
3. In `code/main.py` change `0.3, 0.15, 0.01, 40` to `0.3, 0.15, 0.2, 40`, so chunks may disagree. How many of the 50 chunk drives hit the pillar?

<details><summary>Answers</summary>

1. (5 x 0.06 - 0.06) / 6 = 0.04. No: it leans to the busy side. An even split is the dangerous one.
2. 40 / 4 = 10.
3. Two: clear falls from 1.00 to 0.96.

Site mission: it falls a little, from 0.0108 to 0.0099. Longer chunks change plans less often.

</details>
