# Collision Checking

> Learn why checking a path at only a few spots can miss a thin obstacle, and how to check safely.

**Type:** Build   **Prerequisites:** 09/02 RRT   **Time:** ~15 minutes

## In Plain Words

A toy car drives a route that clips a thin post. A checker plants pegs along the route and asks at each if the car is in the post. Pegs spaced wider than the post may all land beside it, so every peg says free while the car hits it between them.

Testing the whole stretch catches the hit. So does a wider post, but safe routes get rejected.

## Key Terms

- **Collision checking**: testing whether a robot pose or motion touches an obstacle.
- **Tunnelling**: a motion slipping through a thin obstacle because the checks are too far apart.
- **Segment**: the straight stretch between two path points.

- **Padding**: growing the obstacle by a margin so the check errs on the safe side.
- **False alarm**: a hit reported for a path that actually clears the obstacle.

## The Problem

A robot arm path was checked as safe, yet the arm hits a thin post. Every checked pose was free. The post was thinner than the gap between checks.

## The Concept

A car drives along a line. A thin post stands at 5.5 m, radius 0.1 m. The checker tests at pegs, one per metre:

```text
pegs:            ...  5     6  ...
to the post:          0.5   0.5
post reaches:         0.1
0.5 > 0.1: both pegs say free, the car hits
```

Now pretend the post is wider by half the spacing:

```text
padding:  1.0 / 2   = 0.5
reach:    0.1 + 0.5 = 0.6
0.5 < 0.6: caught
```

Every spot on the path is within 0.5 m of a peg, so padding never misses.

![Coarse pegs miss a post that an exact test hits](../assets/diagram-tunnel.png)

*Left: pegs land on both sides and miss (red). Green: testing the whole stretch sees the hit.*

![Step sizes](../assets/fig-tunnelling.png)

*Left: orange pegs miss, blue catch. Right: orange, missed hits; blue, false alarms from padding.*

![Step rule](../assets/diagram-step-rule.png)

*Left: pegs as close as the post is wide catch middle hits, but a graze slips by (red). Right: padding never misses (green).*

[![Two cars](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: plain check, white pegs, clips the post. Green: post padded (amber disc), red pegs, stays put.*

<details><summary>The math (optional)</summary>

The exact test takes the path point nearest to the centre and compares its distance with `r`. A path through the centre lies inside for `2r`, so pegs at most `2r` apart hit it.

</details>

## Build It

```python
def in_circle(p, c, r):
    return float(np.linalg.norm(np.asarray(p, float) - c)) <= r

# path (0, 0) to (10, 0), post at (5.5, 0) with radius 0.1 -> True: the exact answer
def seg_hits(a, b, c, r):
    d = b - a
    L2 = float(d @ d)
    t = 0.0 if L2 == 0 else float(np.clip((c - a) @ d / L2, 0, 1))
    return in_circle(a + t * d, c, r)                  # closest point of the path

# the same path and post, a peg every 1.0 m -> False: missed
def swept_hits(a, b, c, r, step, pad=0.0):
    n = max(1, int(np.ceil(np.linalg.norm(b - a) / step)))
    pts = a + np.linspace(0, 1, n + 1)[:, None] * (b - a)
    return bool((np.linalg.norm(pts - c, axis=1) <= r + pad).any())

# the same again, the post grown by 0.5 -> True: caught
def conservative_hits(a, b, c, r, step):
    return swept_hits(a, b, c, r, step, pad=step / 2)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/09-motion-planning/03-collision-checking -q
python3 phases/09-motion-planning/03-collision-checking/code/main.py
```

## Use It

A ready-made SciPy function finds the segment's closest point to the post; a test compares it.

Sources: [Motion planning, Wikipedia](https://en.wikipedia.org/wiki/Motion_planning) (opened 2026-11-09).

## Ship It

`outputs/skill-collision-step-check.md` audits check spacing against the thinnest obstacle.

## Exercises

1. The thinnest post is 3 cm wide. How far apart may plain pegs be to catch every middle hit?
2. Post radius 0.25, pegs every 0.5. The path passes 0.2 beside the centre, midway between two pegs. Does the plain check see it? The padded one?
3. In `code/main.py` change `[5.5, 0.0]` to `[5.5, 0.3]`, so the car really passes. Which line gives a false alarm?

<details><summary>Answers</summary>

1. 3 cm.
2. Each peg is sqrt(0.25^2 + 0.2^2) = 0.32 away. That is more than 0.25: missed. Padded reach is 0.5: caught.
3. Step 1.0: `padded` says True, `exact` False. Finer steps pad less and stay quiet.

Site mission: yes, True. 0.15 is less than the post's width of 0.2.

</details>
