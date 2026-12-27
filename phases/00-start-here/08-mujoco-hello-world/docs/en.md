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
- **Explicit / semi-implicit Euler**: two ways to take a step. Explicit uses the old speed; semi-implicit uses the new speed. Euler is a name.
- **MuJoCo**: a free ready-made simulator we compare our loop against.

## The Problem

You copy a physics loop and run a pendulum. It swings higher each time until it spins over the top. Only one line is wrong: it moves the ball with the old speed (you will see it in Build It).

## The Concept

Robots are tested in simulation first, so a simulator that invents energy misleads you. The engine repeats these boxes every step.

![One physics step](../assets/diagram-physics-step.png)

*Acceleration changes the speed, and the new speed moves the position. Moving with the old speed is the explicit way.*

Let go and run the swing ten seconds. The new speed keeps the swing the same size. The old speed grows the swing angle about fivefold.

<details><summary>The math (optional)</summary>

`theta` is the swing angle in radians, `omega` the angular speed, `L` the rod length and `g` gravity (9.81). Gravity changes the speed by `-(g/L) sin(theta)` per second. Each explicit step multiplies the energy by about `1 + (g/L) dt^2`, just above one. With `L = 1` m and `dt = 0.04` s, released at 0.5 rad, the largest angle over 10 s is 0.50 rad for semi-implicit and 2.46 rad for explicit.

For small swings the period is `2 pi sqrt(L/g)`, which treats `sin(theta)` as `theta`. At big angles `sin(theta)` lags `theta`, so gravity pulls back less and the swing takes longer.

</details>

[![Three pendulums](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber line: where it was let go. Old speed: blue (big steps) and dark blue (small steps) climb above it. New speed: green stays on it.*

![Same pendulum, our loop and MuJoCo](../assets/diagram-two-solvers.png)

*Both swing out and back in the same time.*

![Step-size error](../assets/fig-step-size.png)

*Left: with the old speed the energy keeps climbing. Right: smaller steps make the error much smaller.*

## Build It

The two ways differ only in which speed (`omega`, how fast the angle changes) moves the angle.

```python
def step(theta, omega, dt, L=1.0, scheme="semi"):
    omega_new = omega - dt * (G / L) * np.sin(theta)
    return theta + dt * (omega_new if scheme == "semi" else omega), omega_new

def simulate(theta0, dt, seconds, L=1.0, scheme="semi"):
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

Run `pip install mujoco`, then add `print(mujoco_period(0.05, 0.001, 20.0))` to `code/main.py`. Its timing matches ours within 0.5% (tested): MuJoCo also uses the new speed.

Sources: https://mujoco.readthedocs.io/en/stable/XMLreference.html

## Ship It

`outputs/skill-sim-sanity-check.md` checks a new simulation.

## Exercises

1. Add a slowing force to `step` and check that the swing shrinks.
2. Find the biggest step keeping the timing within 1%.
3. Make the rod longer and check that each swing takes longer.
