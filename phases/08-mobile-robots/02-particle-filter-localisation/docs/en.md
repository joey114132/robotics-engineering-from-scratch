# Particle Filter Localisation

> Learn how a lost robot, even one picked up and moved, finds where it is by keeping many guesses.

**Type:** Build   **Prerequisites:** 08/01 Differential Drive and Odometry   **Time:** ~15 minutes

## In Plain Words

A rover stands in a room with four posts. It measures its distance to each.
It keeps many guesses of where it is. It copies the good ones and drops the rest.
Then it moves every guess as far as it drove.

Now someone carries the rover to another corner. Every old guess is now far off. A few random guesses across the room give new measurements something to find.

## Key Terms

- **Particle**: one guess of where the robot is and which way it faces.
- **Particle filter**: a crowd of particles that is moved, scored by measurements and resampled.
- **Landmark**: an object at a known place, like a post, whose distance the robot can measure.
- **Weight**: a score for how closely the distances this guess would see match the distances the robot measured.
- **Resampling**: copying high-weight particles and dropping low-weight ones, keeping the count fixed.
- **Kidnap**: the robot is picked up and put somewhere else without being told.

## The Problem

Picture a building with two look-alike hallways. One best guess cannot say "either hallway". A crowd of guesses can point at both. But it can also bunch up too early on the wrong one.

## The Concept

The rover measures its distance to a post, give or take 0.3 m. The filter compares what each guess would have seen:

```text
guess  off by  weight  share  copies of 8
A      0.1 m   0.95    0.875  7
B      0.6 m   0.14    0.125  1
C      1.2 m   0.0003  0      0
```

Share: the weight divided by the sum. Every guess then moves like the rover, with jitter (motion noise).

![Particle filter cycle](../assets/diagram-pf-cycle.png)

*Blue: the guesses. Purple: move, then score. Green: copy or drop.*

![Particles collapse](../assets/fig-pf-collapse.png)

*Orange: guesses. Blue star: the rover. Grey: the posts.*

Now someone carries the rover away. All guesses are at the old spot.

![Kidnap diagram](../assets/diagram-pf-kidnap.png)

*Green: a good crowd. Yellow: the carry. Red: all wrong. Blue: random guesses help.*

So make 5% of the guesses random at every step:

```text
5% of 1000 = 50 random guesses
room: 10 x 10 = 100 m^2
one lands in every 2 m^2, at every step
```

One soon lands near the rover and is copied.

[![Plain and random clouds](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: the rover, carried away. Blue: no random guesses, still lost. Green: with them, back at the rover.*

![Error after kidnap](../assets/fig-pf-kidnap.png)

*Orange: no random guesses. Green: 5%. Dashed: the carry.*

<details><summary>The math (optional)</summary>

A guess is a pose `(x, y, heading)`. Its weight is `exp(-(off / 0.3)^2 / 2)`, multiplied over all posts. Far from the truth every weight becomes 0 on a computer, so keep the logs and subtract the largest before `exp`. With too little jitter the guesses crowd one spot and can't follow a bump.

</details>

## Build It

```python
# guess (3, 4) -> distances to the posts at (0, 0), (10, 0), (10, 10), (0, 10): 5, 8.06, 9.22, 6.71
def ranges(P, lm=LANDMARKS):
    return np.linalg.norm(P[:, None, :2] - lm[None], axis=2)

# every guess gets a score: 0 is a perfect fit, -50 is a bad one
def log_weights(P, z, sigma, lm=LANDMARKS):
    return -0.5 * (((ranges(P, lm) - z) / sigma) ** 2).sum(axis=1)

# shares 0.75 and 0.25 of 4 guesses -> guess 0 three times, guess 1 once
def systematic_resample(w, rng):
    n = len(w)
    idx = np.searchsorted(np.cumsum(w), (rng.random() + np.arange(n)) / n)
    return np.minimum(idx, n - 1)

def pf_step(P, v, w, dt, z, sigma, rng, sv=0.4, sw=1.0, inject=0.0, box=(0, 10)):
    P = move(P, v, w, dt, rng, sv, sw)              # move every guess, each a little differently
    lw = log_weights(P, z, sigma)
    wt = np.exp(lw - lw.max())                      # the best guess gets weight 1
    P = P[systematic_resample(wt / wt.sum(), rng)]  # copy the good, drop the bad
    k = int(inject * len(P))
    if k:                                           # a few new random guesses
        P[:k] = np.column_stack([rng.uniform(*box, (k, 2)), rng.uniform(-np.pi, np.pi, k)])
    return P
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/02-particle-filter-localisation -q
python3 phases/08-mobile-robots/02-particle-filter-localisation/code/main.py
```

## Use It

Nav2, a robot-navigation package, has a ready-made version of this for laser scans.

Sources: Nav2 `nav2_amcl` README, github.com/ros-navigation/navigation2, opened 2026-11-09.

## Ship It

`outputs/skill-particle-filter-check.md` reviews a particle filter for depletion and kidnap handling.

## Exercises

1. Four guesses have the weights 0.6, 0.2, 0 and 0. How many copies of each?
2. With 500 guesses and 2% random, how many is that?
3. In `code/main.py` change `z, 0.3, rng)` to `z, 0.3, rng, inject=0.05)`. Nobody carries the rover here. Do the random guesses hurt?

<details><summary>Answers</summary>

1. The shares are 0.75, 0.25, 0 and 0, so 3, 1, 0 and 0 copies.
2. 500 x 0.02 = 10, one in every 10 m^2.
3. No. The error is 0.106 m, and it was 0.110 m without them.

Site mission: it grows, from 0.11 to 2.47 m. None of the 20 guesses started within 1.5 m of the rover.

</details>
