# Angles and Radians

> Learn the two units for angles, degrees and radians, and how to switch between them.

**Type:** Learn   **Prerequisites:** 00/02 Points as Numbers   **Time:** ~15 minutes

## In Plain Words

A turn can be measured in two units, like a distance in miles or in kilometres. Degrees cut a full turn into many equal slices. Radians compare your walk along a circle's edge with the circle's radius.

Python's sin and cos take an angle in radians (the next lesson explains what they give back). Pass degrees and the result is wrong, with no warning.

## Key Terms

- **Full turn**: one complete trip around, back to the direction you started in.
- **Angle**: how much something has turned from its starting direction.
- **Degree**: one slice when a full turn is cut into 360 equal slices.
- **Radian**: walk along a circle's edge as far as its radius, and you have turned 1 radian, about 57 degrees. Code uses this unit.
- **Wrap**: bring an angle back into one full turn without changing the direction it points.

## The Problem

A sensor in an arm's elbow says 90. In degrees that is a quarter turn. In radians it is more than fourteen full turns. The number does not say which.

## The Concept

Every robot arm hinge turns by an angle, so its program needs the right unit.

A circle's edge is about 6.28 times its radius (2 x pi; pi is about 3.14), so a full turn is 6.28 radians.

```text
full turn     360 degrees  6.28 radians
half turn     180 degrees  3.14 radians
quarter turn   90 degrees  1.57 radians

90 radians: 90 / 6.28 = about 14.3 turns
```

![One turn, two names](../assets/diagram-two-names.png)

*A quarter turn is one amount with two names.*

Half a turn is 180 degrees or pi radians. So divide by 180 and multiply by pi, or do the reverse.

```text
60 degrees to radians:
60 / 180 x 3.14 = 1.05

1.57 radians to degrees:
1.57 / 3.14 x 180 = 90
```

[![An arm turns a quarter turn](../assets/clip.jpg)](../assets/clip.mp4)

*The hinge turns a quarter turn, from the flat orange bar to the upright one.*

An angle can be bigger than one turn. Full turns do not change where the arm points, so add or remove them until the angle is between 0 and 360.

```text
450 - 360 = 90 degrees
-90 + 360 = 270 degrees
```

-90 means a quarter turn the other way.

![Wrapping a big angle](../assets/diagram-wrap-angle.png)

*450 and 90 degrees point the same way.*

![Conversion and wrapping](../assets/fig-conversion-and-wrap.png)

*Left: degrees along the bottom, radians up the side. Right: the wrapped angle returns to 0 after every full turn.*

<details><summary>The math (optional)</summary>

`deg_to_rad(d) = d * pi / 180` and `rad_to_deg(r) = r * 180 / pi`. `wrap_turn(a)` is `a % (2 * pi)`. Here `%` does not mean percent. It gives what is left after whole turns are taken away.

</details>

## Build It

New to Python? Skip the code; the quiz does not need it.

```python
FULL_TURN = 2 * math.pi        # about 6.28
QUARTER_TURN = FULL_TURN / 4   # about 1.57

def deg_to_rad(degrees):   # deg_to_rad(90) gives about 1.57
    return degrees * math.pi / 180

def rad_to_deg(radians):   # rad_to_deg(1.57) gives about 90
    return radians * 180 / math.pi

def wrap_turn(angle):   # takes radians; % keeps what is left after whole turns
    return angle % FULL_TURN
```

`math.cos(90)` reads 90 as radians. It gives no error, just a wrong answer. Write `math.cos(deg_to_rad(90))`.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/03-angles-and-radians -q
python3 phases/00-start-here/03-angles-and-radians/code/main.py
```

## Use It

Python has both conversions: `math.radians` and `math.degrees`.

## Ship It

`outputs/skill-angle-unit-check.md` is a checklist for catching a wrong angle unit.

## Exercises

1. Convert 45 and 270 degrees to radians. Check on the left chart above.
2. Wrap 720 and -450 degrees into one turn.
3. A sensor says 3.14. What if it means radians? Or degrees?

<details><summary>Answers</summary>

1. About 0.79 and 4.71.
2. 0 and 270 degrees. In code, convert first: `wrap_turn(deg_to_rad(-450))` gives 4.71 radians, which is 270 degrees.
3. In radians it is half a turn. In degrees it is a tiny turn, because half a turn would be 180.

Site mission: about -0.45, then `6.12e-17`, which is Python's way to write a number that is almost 0. For a quarter turn, 0 is right.

</details>
