# The Sampling Limit

> Learn why a brake that works on paper can make a robot joint buzz, and how to tell in advance.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Picture a desk arm swinging at the elbow, braked by a motor. The controller (the program steering the arm) reads the speed once, then pushes against it with a steady force until its next reading.

A gentle push slows the arm. A strong push, a light arm or a long wait means the push is still going after the arm stops, and it shoves the arm back.

## Key Terms

- **Torque**: the twisting force a motor applies to a joint.
- **Damper**: a brake that pushes against speed with a torque proportional to it.
- **Damping gain (`kd`)**: how strongly the damper brakes.
- **Tick (`dt`)**: one control step, the same as the time step in 00/06.
- **Inertia (`J`)**: how hard a joint is to speed up or slow down.
- **Host**: the computer that runs the controller loop.

## The Problem

A robot joint shakes, so you turn up the brake, and now it buzzes. The controller reads the speed once per step and holds its push, so the brake keeps pushing against a speed one step old.

## The Concept

Inertia 0.02, brake `kd` 30, a step of 0.001 s, speed 1:

```text
push   = -30 x 1 = -30
change = -30 x 0.001 / 0.02 = -1.5
new speed = 1 - 1.5 = -0.5
```

The brake removed 1.5 times the speed, so the arm now moves backward. That 1.5 is `r`.

![Stale velocity](../assets/diagram-stale-command.png)

*Blue: read the speed. Purple: compute the push. Yellow: hold it. Red: the speed has already changed.*

Each step multiplies the speed by 1 - r:

```text
kd   r     speed, step by step
10   0.5   1   0.5   0.25   smooth
20   1     1   0     0      stops at once
30   1.5   1  -0.5   0.25   buzzes
50   2.5   1  -1.5   2.25   blows up
```

![Three zones of r](../assets/diagram-r-zones.png)

*Green: smooth, `r` up to 1. Yellow: the sign flips but the speed shrinks. Red: it grows, from 2 up.*

![Speed per tick](../assets/fig-r-response.png)

*Left: blue (0.5) fades, gray (1) stops, orange (1.5) and pink (1.9) flip. Right: in the blue band the speed shrinks.*

A light joint has a bigger `r` and buzzes first.

[![Two arms](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Same brake. The lighter arm (blue) buzzes. The green arm carries a weight (amber) and glides.*

<details><summary>The math (optional)</summary>

`v+ = v (1 - r)` with `r = dt kd / J`, where `J` is inertia, not the Jacobian. The limits are `kd = J / dt` (smooth) and `2 J / dt` (stable): here 20 and 40.

</details>

## Build It

```python
def step_damper(v: float, J: float, kd: float, dt: float) -> float:   # step_damper(1, 0.02, 30, 0.001) gives -0.5
    return v * (1.0 - dt * kd / J)   # the same as v - r * v

def simulate_damper(v0: float, J: float, kd: float, dt: float, n: int) -> list[float]:   # 1, -0.5, 0.25, -0.125 ...
    v = [v0]
    for _ in range(n):
        v.append(step_damper(v[-1], J, kd, dt))
    return v

def classify(J: float, kd: float, dt: float) -> str:   # kd 10: "smooth"   kd 30: "chatter"   kd 50: "divergent"
    r = dt * kd / J
    if r <= 1.0 + 1e-9:   # 1e-9: a tiny allowance for rounding
        return "smooth"
    if r < 2.0:
        return "chatter"
    return "divergent"
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/01-the-sampling-limit -q
python3 phases/03-dynamics-and-control/01-the-sampling-limit/code/main.py
```

## Use It

Many motor drives run a faster loop inside. Damping there has a smaller `dt`, so `r` drops. Otherwise lower `kd` or shorten `dt`.

## Ship It

`outputs/skill-sampling-limit-check.md` computes `r` for every damped joint in a settings file.

## Exercises

1. The joint gets three times heavier: inertia 0.06, `kd` 30, step 0.001 s. What is `r`, and does it buzz?
2. A light wrist has inertia 0.001 and the step is 0.001 s. What is the largest `kd` that never flips the sign?
3. In `code/main.py`, change `(10, 30, 50)` to `(40,)`. What does the speed do?

<details><summary>Answers</summary>

1. 30 x 0.001 / 0.06 = 0.5. No: 1, 0.5, 0.25.
2. `r` = 1 gives `kd` = 0.001 / 0.001 = 1.
3. `r` = 2, so it flips between 1 and -1 forever. The code calls that divergent because it never fades. Put the numbers back afterwards.

Site mission: `r` = 25 x 0.001 / 0.02 = 1.25, so the speed after one step is 1 - 1.25 = -0.25.

</details>
