# Limits at Every Layer

> Learn why a robot can quietly move slower than you asked, and how to catch it at startup.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A bench arm takes orders through three layers: the planner draws the path, the controller pushes the motor, and the drive is the motor's own electronics. Each has a speed limit.

If the planner allows twice the drive's speed, the plan runs ahead of the real arm and nothing reports it. The tightest limit wins.

## Key Terms

- **Planner**: the layer that draws the path and sets the speed it asks for.
- **Controller**: the layer that turns the path into motor commands.
- **Drive**: the motor's own electronics, which enforce its hard limits.
- **Clamp**: cut a value so it stays within a limit.
- **Effective limit**: the limit the joint really feels, set by the tightest layer.
- **Nested limits**: each layer allows a little less than the next, so the planner is the strictest.

## The Problem

You raise the speed limit in the planning software to 3 rad/s, but the arm still crawls at half that, with no error. A lower limit in the motor's electronics quietly cut the speed.

## The Concept

The goal is 1.4 rad away. The planner thinks the arm moves at 3 rad/s. The drive allows only 1.5:

```text
the plan arrives after    1.4 / 3   = 0.47 s
the arm got, at most      1.5 x 0.47 = 0.7 rad
the plan is ahead by      1.4 - 0.7  = 0.7 rad
```

The simulation says 0.82: the arm also needs time to speed up. No layer reports an error.

The arm always feels the smallest limit of the three:

```text
         planner  controller  drive  it feels
angle    2.2      1.8         2.0    1.8
speed    3.0      3.0         1.5    1.5
torque   none     10          6      6
```

So make the planner the strictest and the drive the loosest. Then the plan is honest. A startup check compares neighbours before the robot moves.

![Nested limits](../assets/diagram-limits-nested.png)

*Healthy. Blue: planner. Purple: controller. Grey: drive, the loosest. Yellow: the arm.*

![Silent mismatch](../assets/diagram-limits-silent.png)

*Red: the drive allows less than the others. Green: the startup check notices.*

[![Arm stops short](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: the goal, 2.0 rad. Dark ghost: the plan. Blue is held at 1.8. Green's limits agree.*

![Limit stack](../assets/fig-limit-stack.png)

*Blue: healthy, bars rise from left to right. Orange: mismatched, they fall somewhere.*

![Limit lag](../assets/fig-limit-lag.png)

*Dashed: the plan. Blue: a healthy arm stays close. Orange: a mismatched arm falls behind.*

<details><summary>The math (optional)</summary>

The limit felt is `min(planner, controller, drive)`, skipping layers without one. The stack is healthy when `planner <= controller <= drive` for every quantity. Healthy limits leave a lag of only 0.12 rad.

</details>

## Build It

```python
# healthy limits -> [], the mismatched ones -> 3 rows
def check_limits(L):
    out = []
    for q in QUANTITIES:                                              # angle, speed, torque
        set_ = [(n, L[n][q]) for n in LAYERS if L[n].get(q) is not None]   # skip layers without a limit
        for (a, x), (b, y) in zip(set_, set_[1:]):                    # compare neighbours
            if x > y:
                out.append((q, a, b, x, y, f"{a}.{q} = {x} is looser than {b}.{q} = {y}: {b} wins silently"))
    return out

# mismatched limits -> stops the start-up with all 3 messages at once
def require_nested(L):
    bad = check_limits(L)
    if bad:
        raise ValueError("limit mismatch:\n" + "\n".join(r[-1] for r in bad))

# mismatched limits, "vel" -> (1.5, "drive")
def effective(L, q):
    return min((L[n][q], n) for n in LAYERS if L[n].get(q) is not None)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/15-safety-and-deployment/03-limits-at-every-layer -q
python3 phases/15-safety-and-deployment/03-limits-at-every-layer/code/main.py
```

## Use It

Real stacks keep limits in the robot's description file (URDF), a controller config and the drive's own settings. Load all three into one table at startup.

## Ship It

`outputs/skill-limit-stack-audit.md` builds that table and reads the report.

## Exercises

1. Speed limits: planner 1.0, controller 0.8, drive 2.0. What does the arm feel, and which pair is wrong?
2. The planner runs at 2 rad/s, the drive allows 1. How far ahead is the plan after 0.5 s, at least?
3. In `code/main.py` change `vel=3.0, tau=None)` to `vel=3.0, tau=12.0)`. What new line appears?

<details><summary>Answers</summary>

1. 0.8. The planner is looser than the controller.
2. (2 - 1) x 0.5 = 0.5 rad.
3. `planner.tau = 12.0 is looser than controller.tau = 10.0: controller wins silently`. Now 4 mismatches.

Site mission: 2 mismatches remain (angle and torque), and the lag shrinks from 0.82 to 0.12 rad.

</details>
