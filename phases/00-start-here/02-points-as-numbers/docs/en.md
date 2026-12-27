# Points as Numbers

> Learn to write a place as numbers counted from a corner, and to find the distance between two places.

**Type:** Learn   **Prerequisites:** 00/01 What Is a Robot   **Time:** ~15 minutes

## In Plain Words

To tell a friend where treasure is buried, you say: start at the fence corner, walk across this far, then this far up. Two numbers are enough.

A robot does the same, so every place becomes a pair of numbers. Count from a different corner and the numbers change, but the gap between two places stays the same.

## Key Terms

- **Point**: one place, written as a pair of numbers such as (2, 1.5), or three numbers in 3D.
- **Origin**: the corner where counting starts, written (0, 0).
- **Coordinates**: the numbers that name a point: how far across and how far up.
- **Distance**: the length of the straight line between two points.
- **Hypotenuse**: the slanted long side of a triangle that has one square corner.

## The Problem

A rover (a small robot car) must visit three marks on the floor: A, then B, then C. How far does it drive? Is going straight from A to C shorter?

## The Concept

A robot can only drive to a place it has numbers for.

![A point is two numbers](../assets/diagram-point-from-origin.png)

*Start at the origin. Count 2 m across, then 1.5 m up.*

The two gaps and the straight line make a triangle, and the line is its hypotenuse. To find its length, square both gaps, add them, and take the square root.

```text
A (0, 0) to C (2, 1.5)

across: 2 - 0   = 2
up:     1.5 - 0 = 1.5

2 x 2     = 4
1.5 x 1.5 = 2.25
4 + 2.25  = 6.25
square root of 6.25 = 2.5
(because 2.5 x 2.5 = 6.25)

distance: 2.5 m

With gaps 3 and 4:
9 + 16 = 25, square root 5
```

![Distance recipe](../assets/diagram-distance-recipe.png)

*The same steps as a picture. `math.hypot` squares, adds and takes the root. The 2.5 m is from A to C.*

The rover stops at B (2, 0) on the way.

```text
A to B: 2 m
B to C: 1.5 m
through B:  2 + 1.5 = 3.5 m
straight:   2.5 m
```

[![A rover visits three marks](../assets/clip.jpg)](../assets/clip.mp4)

*The rover drives from A to B, then from B to C.*

Now make B the origin. Subtract B from every point.

```text
A: (0 - 2, 0 - 0)   = (-2, 0)
C: (2 - 2, 1.5 - 0) = (0, 1.5)
```

-2 means 2 m to the left. The gaps are still 2 and 1.5.

![Route and origin](../assets/fig-route-and-origin.png)

*Left: the straight line (orange) skips the bend at B. Right: from any origin, A to C is 2.5 m.*

<details><summary>The math (optional)</summary>

For gaps `dx` and `dy`, the distance is `sqrt(dx² + dy²)`. In 3D, add a third square: (0, 0, 0) to (1, 2, 2) is `sqrt(1 + 4 + 4)` = 3.

</details>

## Build It

New to Python? Skip the code; the quiz does not need it. The notes show what goes in and what comes out.

```python
def shift(point, move):   # shift((2, 1), (3, -1)) gives (5, 0)
    return tuple(c + d for c, d in zip(point, move))

def measured_from(point, origin):   # measured_from((0, 0), (2, 0)) gives (-2, 0)
    return tuple(c - o for c, o in zip(point, origin))

def distance(p, q):   # distance((0, 0), (3, 4)) gives 5.0
    return math.hypot(*(b - a for a, b in zip(p, q)))

def path_length(points):   # add up the distance of every leg
    return sum(distance(a, b) for a, b in zip(points, points[1:]))

def lerp(p, q, t):   # a point between p and q: t=0 is p, t=1 is q, t=0.5 is halfway
    return tuple(a + (b - a) * t for a, b in zip(p, q))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/02-points-as-numbers -q
python3 phases/00-start-here/02-points-as-numbers/code/main.py
```

## Use It

Python's `math.dist(p, q)` gives the same distance as ours.

## Ship It

`outputs/skill-point-and-distance-check.md` is a checklist for positions and distances.

## Exercises

1. From C the rover drives on to D (0, 1.5). How long is the whole drive?
2. Make C the origin. What are A and B now, and how far apart are they?
3. Which point is halfway between A and C?

<details><summary>Answers</summary>

1. C to D is 2 m, so 3.5 + 2 = 5.5 m. In code: `path_length`.
2. A is (-2, -1.5) and B is (0, -1.5). The gaps are 2 and 0, so the distance is still 2 m. In code: `measured_from`.
3. (1, 0.75), half of each number of C. In code: `lerp`.

Site mission: 3 + 4 = 7 m through the bend and 5 m straight, so 2 m shorter.

</details>
