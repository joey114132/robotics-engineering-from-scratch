# Time Steps

> Learn how a computer moves things by repeating tiny steps, and why smaller steps follow real motion better.

**Type:** Build   **Prerequisites:** 00/05 Turning a Point   **Time:** ~15 minutes

## In Plain Words

Watch a ball drop in slow motion, one picture at a time. In each picture it has fallen a bit more and is going a bit faster.

A computer moves things the same way. It jumps forward one small slice of time, updates the speed and the position, and repeats. The smaller the slice, the closer the picture stays to what really happens.

## Key Terms

- **Time step (`dt`)**: the small slice of time the computer jumps forward each time.
- **Speed**: how far something moves in one second.
- **Acceleration**: how much the speed changes in one second. Gravity adds 9.81 metres per second to a falling ball every second.
- **Simulation**: a program that predicts motion by repeating small steps.
- **Error**: how far the computer's answer is from the true one.

## The Problem

You drop a ball and want its distance fallen after one second. The computer cannot see a smooth fall. It can only jump from moment to moment.

## The Concept

Robots are tested in simulation first, so a bad step can ruin the test.

![One time step](../assets/diagram-one-step.png)

*Blue: the start. Purple: first speed changes (push is acceleration), then position moves with that new speed. Green: the result.*

Drop the ball in two steps of 0.5 s.

```text
step 1
speed:    0 + 9.81 x 0.5     = 4.905 m/s
distance: 0 + 4.905 x 0.5    = 2.45 m

step 2
speed:    4.905 + 9.81 x 0.5 = 9.81 m/s
distance: 2.45 + 9.81 x 0.5  = 7.36 m

real fall: 4.905 m
too far by 7.36 - 4.905 = about 2.45 m
```

Each step uses its final, fastest speed all the way through, so the ball falls too far. A shorter step has less time to be wrong.

```text
step     steps   answer    error
0.5 s        2   7.36 m    2.45 m
0.1 s       10   5.40 m    0.49 m
0.01 s     100   4.95 m    0.05 m
```

![Big and small steps](../assets/diagram-big-small.png)

*Yellow: real motion. Red: big steps drift away. Green: small steps stay close, but cost more work.*

![Fall errors](../assets/fig-step-error.png)

*Left: the real fall (gray), small steps (blue) and big steps (orange). Right: half the step, half the error.*

At a steady speed the step size does not matter.

```text
2 m/s for 1 s
2 steps of 0.5 s:   2 x 1   = 2 m
10 steps of 0.1 s:  10 x 0.2 = 2 m
```

[![Two toy cars](../assets/clip.jpg)](../assets/clip.mp4)

*Both cars speed up alike. Blue (big steps) passes the true finish, the amber line. Green (small steps) ends near it.*

<details><summary>The math (optional)</summary>

Each step: `speed = speed + acceleration * dt`, then `position = position + speed * dt`. The true distance from rest is `0.5 * acceleration * t^2`. The error after 1 s is about 4.9 times `dt`.

</details>

## Build It

New to Python? Skip the code; the quiz does not need it.

```python
G = 9.81   # gravity: a falling ball gains 9.81 m/s every second

def move(position, speed, dt, steps):   # move(0, 2, 0.5, 2) gives 2.0: two steps of 0.5 s at 2 m/s
    for _ in range(steps):
        position = position + speed * dt
    return position

def positions(accel, seconds, dt):   # positions(9.81, 1.0, 0.5) gives [0.0, 2.4525, 7.3575]
    d, v, out = 0.0, 0.0, [0.0]
    for _ in range(round(seconds / dt)):
        v += accel * dt   # first the speed
        d += v * dt       # then the distance, with the new speed
        out.append(d)
    return out

def exact_distance(accel, seconds):   # exact_distance(9.81, 1.0) gives 4.905
    return 0.5 * accel * seconds**2
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/06-time-steps -q
python3 phases/00-start-here/06-time-steps/code/main.py
```

## Use It

MuJoCo, a free physics simulator, has the same setting, called `timestep`.

Sources: https://mujoco.readthedocs.io/en/stable/XMLreference.html (the `timestep` option only).

## Ship It

`outputs/skill-time-step-check.md` helps you choose a step size.

## Exercises

1. A car drives at a steady 3 m/s for 2 s. Where is it with 0.5 s steps? With 0.1 s steps?
2. The 0.5 s step falls 2.45 m too far. About how far off is a 0.25 s step?
3. The error is about 4.9 times the step. Which step keeps it under 0.1 m?

<details><summary>Answers</summary>

1. 6 m both times: 4 steps of 1.5 m, or 20 steps of 0.3 m. In code: `move`.
2. About half, 1.23 m. The computer says 6.13 m.
3. 0.1 / 4.9 is about 0.0204, so 0.02 s works: its error is 0.098 m. To check, change `(0.5, 0.1, 0.01)` in `code/main.py` to `(0.5, 0.1, 0.02)`. It prints 5.003 for the 0.02 step. Put it back afterwards.

Site mission: 4.91 m, only 0.005 m too far.

</details>
