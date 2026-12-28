# Occupancy Grid and the SLAM Idea

> Learn how a robot draws a room map from laser beams, and why a small heading error ruins it.

**Type:** Build   **Prerequisites:** 08/01 Differential Drive and Odometry   **Time:** ~15 minutes

## In Plain Words

A rover measures a room with laser beams. A beam ends at the first thing it hits. The floor it crossed is empty, its end is an obstacle, and behind is unknown. An occupancy grid keeps this in map squares.

If the rover's heading guess worsens every step, obstacles land in the wrong squares. Scans then smear the map. SLAM fixes the rover's position using the map so far.

## Key Terms

- **Scan**: one sweep of laser beams.
- **Occupancy grid**: a map split into small squares, each holding a score for "something is here".
- **Log-odds (`L`)**: a square's evidence score. Positive means probably occupied, negative probably free, and 0 unknown.
- **SLAM**: drawing the map and finding your place on it at the same time.
- **Heading**: the direction the robot faces.
- **Drift**: a small error that adds up step after step.

## The Problem

Picture a robot's map after one lap of a room: every wall twice, slanted, with a ghost room beside it. The scanner was fine; the robot drew each scan from a wrong place.

## The Concept

A beam that ends in a square adds 0.85 to its score. A beam that crosses a square takes off 0.4. After three scans:

```text
wall square:   0.85 x 3 = 2.55   93% wall
floor square: -0.4  x 3 = -1.2   23% wall
never seen:    0                 50%, unknown
```

![Beam update](../assets/diagram-beam-update.png)

*Blue: the beam. Green: squares it crossed, down. Red: the end square, up. Grey: behind it, untouched.*

[![Pillars grow](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber pillars: wall scores. Green: floor scores, sinking.*

This works only if the rover knows where it stood. Say its heading slips by 0.003 rad at every step:

```text
200 steps x 0.003 = 0.6 rad = 34 degrees
real walls among the squares marked wall:
  no slip   89%
  slipping  41%
```

![Three maps](../assets/fig-grid-maps.png)

*Left to right: room, true positions, drifted positions. Black: wall. White: empty. Grey: unknown. Blue: true path. Orange: believed one.*

![Wall quality curve](../assets/fig-smear-curve.png)

*The share of real walls falls as the heading error grows.*

![Mapping and pose loop](../assets/diagram-slam-loop.png)

*Yellow: a rough position. Purple: draw the scan. Green: match the next scan and correct the position. That loop is SLAM.*

<details><summary>The math (optional)</summary>

The score is `L = log(p / (1 - p))`, so `p = 1 - 1 / (1 + exp(L))`. Adding scores is the same as multiplying the odds. `L` stays between -5 and 5, so a moved chair can still be erased.

</details>

## Build It

```python
# one beam of 3 m from (5, 5): 12 squares go down by 0.4, the end square goes up by 0.85
def update(L, pose, r, angles, max_range=8.0):
    a = pose[2] + angles
    d = np.stack([np.cos(a), np.sin(a)], 1)
    t = np.arange(0.0, max_range, RES / 2)
    free = t[None, :] < (r - RES / 2)[:, None]
    fc = cell(pose[:2] + t[None, :, None] * d[:, None, :])[free]        # squares crossed
    oc = cell(pose[:2] + (r * (r < max_range - 1e-6))[:, None] * d)[r < max_range - 1e-6]  # end squares
    fi, oi = np.unique(fc[:, 1] * N + fc[:, 0]), np.unique(oc[:, 1] * N + oc[:, 0])
    L = L.copy().ravel()
    L[np.setdiff1d(fi, oi)] -= L_FREE
    L[oi] += L_OCC
    return np.clip(L, -L_MAX, L_MAX).reshape(N, N)

# score 0 -> 0.5,  2.55 -> 0.93,  -1.2 -> 0.23
def prob(L):
    return 1.0 - 1.0 / (1.0 + np.exp(L))

# 4 squares marked as wall, 3 of them real -> 0.75
def precision(L, world):
    occ = L > 0
    return float((occ & world).sum() / max(occ.sum(), 1))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/03-occupancy-grid-and-slam-idea -q
python3 phases/08-mobile-robots/03-occupancy-grid-and-slam-idea/code/main.py
```

## Use It

Nav2, a robot-navigation package, loads and saves grid maps like this one.

Sources: Nav2 `nav2_map_server` README, github.com/ros-navigation/navigation2, opened 2026-11-09.

## Ship It

`outputs/skill-occupancy-grid-check.md` diagnoses a smeared or doubled map.

## Exercises

1. Ending in a square adds 0.85, crossing it takes off 0.4. Four beams end there and one crosses. What is the score?
2. A box square has the top score of 5. The box is moved away. How many crossing beams (-0.4 each) bring it below 0?
3. In `code/main.py` change `sigma=0.03` to `sigma=0.1`, a noisier laser. What happens to the first line?

<details><summary>Answers</summary>

1. 4 x 0.85 - 0.4 = 3.0, almost surely wall.
2. 13, because 5 / 0.4 = 12.5. Without the limit of 5 it could take hundreds.
3. 326 squares are marked instead of 206, and only 60% are real. Noise thickens the walls even with perfect positions.

Site mission: 0.62. That is only 6 degrees over the whole loop, and almost a third of the quality is gone.

</details>
