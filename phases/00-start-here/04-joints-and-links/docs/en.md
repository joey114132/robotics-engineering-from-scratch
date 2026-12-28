# Joints and Links

> Learn how each hinge's turn and each bar's length tell you where an arm's hand is.

**Type:** Learn   **Prerequisites:** 00/03 Angles and Radians   **Time:** ~15 minutes

## In Plain Words

An arm is a few stiff bars joined by hinges, like your shoulder and elbow. Bend only your elbow. The hand swings around the elbow in a circle, because the forearm cannot stretch.

So if you know each bar's length and each hinge's turn, you know exactly where the hand is.

## Key Terms

- **Joint**: a hinge that turns. How far it has turned is an angle.
- **Link**: a stiff bar between two joints. It never bends or stretches.
- **Hand**: the tip of the last link, the point we want to place.
- **cos and sin**: for a bar of length 1 at some angle, cos is how far across its tip is and sin is how far up.

## The Problem

You want the hand to touch a cup, but you can only tell the joints how far to turn. So you must know where the hand ends up.

## The Concept

A robot arm can only reach a cup if its program knows where the hand is.

![Arm parts](../assets/diagram-arm-parts.png)

*The base (gray) holds still. Each joint (yellow) turns the link (blue) after it. The hand is green.*

Angles count up from straight across. A calculator's cos and sin buttons, set to degrees, give this table.

```text
a bar of length 1
angle         across (cos)   up (sin)
  0 degrees    1             0
 30 degrees    0.87          0.5
 60 degrees    0.5           0.87
 90 degrees    0             1
120 degrees   -0.5           0.87
(-0.5: it leans back, past straight up)
```

For another length, multiply by it. The second link starts at the first one's tip, and its angle is counted from the first link. So add the angles, then the distances.

```text
link 1: 0.4 m, turned 30 degrees
across: 0.4 x 0.87 = 0.35
up:     0.4 x 0.5  = 0.2

link 2: 0.3 m, turned 60 more
it points at 30 + 60 = 90 degrees
across: 0.3 x 0 = 0
up:     0.3 x 1 = 0.3

hand
across: 0.35 + 0  = 0.35 m
up:     0.2 + 0.3 = 0.5 m
```

![Angle to position](../assets/diagram-angle-to-position.png)

*Blue goes in. cos and sin (purple) turn it into two numbers (green).*

[![Two links reaching](../assets/clip.jpg)](../assets/clip.mp4)

*Amber balls show where the code says the hand is. The hand reaches each one.*

![Reach ring](../assets/fig-reach-ring.png)

*Orange: the arm above. Blue dots: every place its hand can reach. Straight, it reaches 0.4 + 0.3 = 0.7 m. Folded, 0.4 - 0.3 = 0.1 m, so the middle is empty.*

<details><summary>The math (optional)</summary>

One link of length `L` at angle `q`: across = `L cos q`, up = `L sin q`.

Two links: across = `L1 cos q1 + L2 cos(q1 + q2)`, up = `L1 sin q1 + L2 sin(q1 + q2)`.

</details>

## Build It

New to Python? Skip the code; the quiz does not need it.

```python
import math

def hand_position(length, angle):   # hand_position(0.4, math.radians(30)) gives about (0.35, 0.2)
    return length * math.cos(angle), length * math.sin(angle)

def two_link_position(length1, length2, angle1, angle2):   # 0.4, 0.3 and 30, 60 degrees (in radians) give about (0.35, 0.5)
    x1, z1 = hand_position(length1, angle1)            # tip of the first link
    x2, z2 = hand_position(length2, angle1 + angle2)   # the second link adds its own turn to the first
    return x1 + x2, z1 + z2
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/04-joints-and-links -q
python3 phases/00-start-here/04-joints-and-links/code/main.py
```

## Use It

Python's `math` module has `cos` and `sin`. Both expect radians, so convert with `math.radians` first.

Sources: https://docs.python.org/3/library/math.html (cos and sin only).

## Ship It

`outputs/skill-hand-position-check.md` is a checklist for checking a hand position.

## Exercises

1. The first link alone (0.4 m) points straight up. Where is its tip?
2. Keep the shoulder at 30 degrees and turn the elbow -30 degrees, the other way. Where is the hand?
3. With the shoulder at 0, fold the elbow fully back (180 degrees). How far is the hand from the shoulder?

<details><summary>Answers</summary>

1. (0, 0.4): nothing across, all 0.4 m up.
2. The second link points at 30 - 30 = 0 degrees. It adds 0.3 across and nothing up: (0.65, 0.2). To check, change `math.radians(60)` in the last line of `code/main.py` to `math.radians(-30)`. Put it back afterwards. Python prints more digits: 0.6464... is our 0.65.
3. 0.4 - 0.3 = 0.1 m. The second link runs straight back.

Site mission: about 0.2 m across and 0.46 m up. The second link points at 120 degrees, so it leans back.

</details>
