# MuJoCo Hello World

> Learn how a simulator moves things in tiny time steps, why a wrong step adds energy out of nowhere, and the one-line fix.

**Type:** Build   **Prerequisites:** 00/07 Python Env and numpy   **Time:** ~15 minutes

## In Plain Words

Hang a ball on a rod like a swing and let go. If nothing slows it down, it never rises above where you let go.

A computer moves the ball in tiny time steps. Each step first changes the speed, then moves the ball. If it moves the ball with the old speed, every step adds a little energy and the swing grows. Using the new speed fixes it.

## Key Terms

- **Time step (`dt`)**: how far the computer jumps forward in time on each step, here a few hundredths of a second.
- **Simulation**: a program that predicts how something moves by repeating one small time step many times.
- **Pendulum**: a weight on a rod that swings under gravity.
- **Period**: the time for one full swing out and back.
- **Explicit / semi-implicit Euler**: two ways to take a step. Explicit moves with the old speed, semi-implicit with the new speed. Euler is a person's name.
- **MuJoCo**: a free ready-made simulator we compare our loop against.

## The Problem

You copy a physics loop and run a pendulum. It swings higher each time until it spins over the top. Only one line is wrong.

## The Concept

Robots are tested in simulation first, so a simulator that invents energy misleads you.

![One physics step](../assets/diagram-physics-step.png)

*Blue: the start. Yellow: gravity's pull. Purple: change the speed, then move with the NEW speed. Green: the result.*

Let go at 0.5 radians (about 29 degrees). The first 0.04 s:

```text
start: angle 0.5, speed 0
gravity's pull: -9.81 x sin(0.5) = -4.70
new speed: 0 + -4.70 x 0.04 = -0.188

move with the new speed
0.5 + -0.188 x 0.04 = 0.4925   lower

move with the old speed
0.5 + 0 x 0.04 = 0.5           not lower
```

With the old speed the ball is moving but has not dropped. That energy came from nowhere, and every step adds more.

```text
biggest angle in 10 s, steps of 0.04 s
let go at    0.50 radians
new speed    0.50 radians
old speed    2.46 radians, 5 times bigger
```

[![Three pendulums](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber line: the starting height. Old speed: light blue (big steps) and dark blue (small steps) climb above it. New speed (green) never does.*

![Same pendulum, our loop and MuJoCo](../assets/diagram-two-solvers.png)

*One pendulum (blue), two programs (purple), the same period (green).*

![Step-size error](../assets/fig-step-size.png)

*Left: energy climbs with the old speed (orange) and stays level with the new (blue). Right, new speed: smaller steps shrink the period error (blue).*

<details><summary>The math (optional)</summary>

For small swings the period is `2 pi sqrt(L/g)`, with rod length `L` and gravity `g` = 9.81. It treats `sin(theta)` as `theta`, the angle. At big angles `sin(theta)` is smaller, so gravity pulls back less and the swing takes longer.

The period error grows with `dt` squared.

</details>

## Build It

The two ways differ only in which speed moves the angle.

```python
def step(theta, omega, dt, L=1.0, scheme="semi"):   # theta: angle, omega: speed; step(0.5, 0, 0.04) gives about (0.4925, -0.188)
    omega_new = omega - dt * (G / L) * np.sin(theta)
    return theta + dt * (omega_new if scheme == "semi" else omega), omega_new   # "semi" moves with the NEW speed

def simulate(theta0, dt, seconds, L=1.0, scheme="semi") -> np.ndarray:   # returns the angle after every step
    theta, omega, out = theta0, 0.0, [theta0]
    for _ in range(int(round(seconds / dt))):
        theta, omega = step(theta, omega, dt, L, scheme)
        out.append(theta)
    return np.array(out)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/08-mujoco-hello-world -q
python3 phases/00-start-here/08-mujoco-hello-world/code/main.py
```

## Use It

Run `pip install mujoco`, then add `print(mujoco_period(0.05, 0.001, 20.0))` to `code/main.py`. Its period matches ours within 0.5%: MuJoCo also uses the new speed.

Sources: https://mujoco.readthedocs.io/en/stable/XMLreference.html

## Ship It

`outputs/skill-sim-sanity-check.md` checks a new simulation.

## Exercises

1. Do step 2 by hand with the new speed. Gravity's pull is now -9.81 x sin(0.4925) = -4.64.
2. A 1 m rod has a period of 2.006 s. What is it for a 0.25 m rod?
3. Do smaller steps of 0.01 s cure the old speed? Guess, then run:

```bash
(cd phases/00-start-here/08-mujoco-hello-world/code && python3 -c "from main import *; print(round(float(max(abs(simulate(0.5, 0.01, 10.0, scheme='old')))), 2))")
```

<details><summary>Answers</summary>

1. Speed: -0.188 + -4.64 x 0.04 = -0.374. Angle: 0.4925 + -0.374 x 0.04 = 0.4775.
2. The rod is 4 times shorter and the square root of 4 is 2, so the period halves: 1.003 s.
3. No. The biggest angle drops from 2.46 to 0.78, still above 0.5. Smaller steps only slow the growth; the new speed stops it.

Site mission: the old speed. It ends with 0.0149 against 0.0123, about a fifth more.

</details>
