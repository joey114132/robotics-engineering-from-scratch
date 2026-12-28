# Bayes Filter

> Learn how a robot keeps track of where it is when its wheels slip and its sensors are vague.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A robot rolls around a ring corridor. Its wheels slip, so it grows less sure where it is. Picture a bar over each spot, taller where the robot probably is. A "door" reading raises the bars over doors.

## Key Terms

- **Belief**: how likely the robot thinks each place is, one probability per place.
- **Predict**: the step that slides and blurs the belief by the move, adding doubt.
- **Update**: the step that reweights the belief by how well each place explains a reading.
- **Prior / posterior**: the belief before and after a reading.
- **Likelihood**: how well a place explains a sensor reading.
- **Entropy**: a score of doubt, high when all places look equally likely.

## The Problem

A robot counts wheel turns to find its place in a corridor. After a hundred steps the slipping count is a guess and it enters the wrong door, and one "door" reading fits several places.

## The Concept

A corridor has 5 cells, two with doors. The robot is lost, so each cell gets 0.2. Its sensor says "door" and is right 9 times in 10:

```text
door cells:  0.2 x 0.9 = 0.18
wall cells:  0.2 x 0.1 = 0.02
sum:         2 x 0.18 + 3 x 0.02 = 0.42

door cells:  0.18 / 0.42 = 0.43
wall cells:  0.02 / 0.42 = 0.05
```

That is the update: multiply, then make the bars add up to 1 again.

Then the robot rolls one cell. Wheels slip, so a bar of 1 in cell 3 spreads:

```text
cell 3: 0.05    cell 4: 0.9    cell 5: 0.05
```

That is the prediction: it blurs.

![Bayes filter step](../assets/diagram-bayes-cycle.png)

*Blue: the belief. Yellow: a move and a reading come in. Purple: the two steps.*

[![Rover finds its cell](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green bars: the belief. Amber walls: doors. The amber lamp: a door reading. In the end one tall bar is left.*

![Filter against dead reckoning](../assets/diagram-bayes-split.png)

*Red: moves only, doubt grows. Green: with readings, it stays near the truth.*

![Belief locks on](../assets/fig-belief-sharpening.png)

*Left: darker blue is more likely, orange dots: the true cell, triangles: doors. Right: doubt falls.*

![Doubt without the sensor](../assets/fig-dead-reckoning.png)

*Left: doubt with moves only (orange), with readings (blue). Right: each move adds 0.1.*

<details><summary>The math (optional)</summary>

The update is Bayes' rule: `posterior = prior * likelihood / sum`. Each prediction adds a variance of `0.05 + 0.05 = 0.1`. Doubt is the entropy, the sum of `-p ln p`: `ln 20`, about 3, for 20 equal bars and 0 for a single bar.

</details>

## Build It

```python
# all belief in cell 3, move 1 -> 0.05 in cell 3, 0.9 in cell 4, 0.05 in cell 5
def predict(bel, move, kernel=KERNEL):
    return sum(p * np.roll(bel, move + k) for k, p in zip((-1, 0, 1), kernel))

# belief 0.2 in all 5 cells, doors in cells 1 and 2, reading 1 (door) -> 0.43, 0.43, 0.05, 0.05, 0.05
def update(bel, z, doors=DOORS, p_hit=P_HIT):
    post = bel * np.where(doors == z, p_hit, 1 - p_hit)
    return post / post.sum()

# one bar of 1 -> 0 (sure), 20 equal bars -> 3.0 (no idea)
def entropy(bel):
    p = bel[bel > 0]
    return float(-(p * np.log(p)).sum())

# a whole drive: move, then read, again and again
def run(doors, zs, moves, use_update=True, bel0=None):
    bel = np.full(len(doors), 1 / len(doors)) if bel0 is None else bel0
    out = [bel]
    for mv, z in zip(moves, zs):
        bel = predict(bel, mv)
        if use_update:
            bel = update(bel, z, doors)
        out.append(bel)
    return np.array(out)
```

The code's corridor is a ring of 20 cells, 8 with doors.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/01-bayes-filter -q
python3 phases/07-state-estimation/01-bayes-filter/code/main.py
```

## Use It

AMCL, from Nav2 (the navigation package for ROS 2), stores the same belief as many sample points (a particle filter).

Sources: Nav2 AMCL README, https://github.com/ros-navigation/navigation2/blob/main/nav2_amcl/README.md (2026-11-09).

## Ship It

`outputs/skill-bayes-filter-check.md` reviews a localizer.

## Exercises

1. The robot in the 5 cells stands still and reads "door" again. How likely is each door cell now?
2. A robot starts in a known cell and makes 30 moves without a reading. How large is the variance?
3. In `code/main.py` change `P_HIT = 0.9` to `P_HIT = 0.5`, so the sensor tosses a coin. What happens to the entropy?

<details><summary>Answers</summary>

1. 0.43 x 0.9 = 0.387 and 0.05 x 0.1 = 0.005. The sum is 2 x 0.387 + 3 x 0.005 = 0.789, so 0.387 / 0.789 = 0.49.
2. 30 x 0.1 = 3 (cells squared).
3. It stays at 2.996. Every bar is multiplied by 0.5, so the reading says nothing.

Site mission: the guess is cell 0, not the true cell 12. The entropy falls from 3.0 to 1.66 (1.05 after 25 steps).

</details>
