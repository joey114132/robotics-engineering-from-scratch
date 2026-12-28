# Timestep and Solver

> Learn why a simulated ball can bounce higher than it fell, and the one-line fix.

**Type:** Build   **Prerequisites:** 12/01 What a Simulator Approximates   **Time:** ~15 minutes

## In Plain Words

A crate drops onto a stiff spring pad. The pad pushes it back up, so it should rise to its drop height and no higher. The computer predicts this in fixed steps. If it moves the crate using its old speed, the crate gains energy (extra bounce) from nowhere and bounces too high. Updating the speed first fixes most of that.

## Key Terms

- **Time step (`dt`)**: the small slice of time the computer jumps forward on each update.
- **Integrator**: the rule that moves the simulation forward by one step.
- **Old-speed update**: an integrator that moves using the old speed.
- **Speed-first update**: an integrator that updates the speed first, then moves using the new speed.
- **Energy drift**: a simulated crate or pendulum gaining bounce or swing that it should not have.
- **Stiff contact**: a very hard surface, which needs small steps.

## The Problem

You drop a simulated ball and it bounces higher than where it fell, or a simulated arm shakes when you make the time step bigger. The physics did not change, only the calculation.

## The Concept

A 1 kg weight hangs on a spring that pulls back with 1 N per metre. It starts 1 m out, at rest. Take one step of 0.5 s in two ways:

```text
old speed:    x = 1 + 0.5 x 0     = 1.0
              v = 0 - 0.5 x 1     = -0.5
speed first:  v = 0 - 0.5 x 1     = -0.5
              x = 1 + 0.5 x -0.5  = 0.75
```

The energy, half of x squared plus half of v squared, should stay at 0.50:

```text
              start  1 step  2 steps  12 steps
old speed     0.50   0.63    0.78     7.28
speed first   0.50   0.41    0.43     0.56
```

The old-speed update makes energy out of nothing. The other one only wobbles.

![Update order](../assets/diagram-update-order.png)

*Red: old speed (explicit Euler), energy grows. Green: speed first (semi-implicit), it stays bounded.*

A hard pad needs small steps:

[![Three crates](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*All use the old speed. Blue: 3 ms and 1 ms steps, too high. Green: 0.1 ms. Amber: the drop height.*

![Drift and rebound](../assets/fig-dt-sweep.png)

*Orange: old speed. Blue: speed first. Right: at big steps both miss the dashed line.*

![Step sizes](../assets/diagram-dt-sweep.png)

*Blue and green: a tiny step gives the reference. Yellow: raise the step. Red: the answer moves, go back.*

<details><summary>The math (optional)</summary>

A weight `m` on a spring `K` swings with `w = sqrt(K / m)`. The old-speed update multiplies its energy by `1 + (w dt)^2` each step, here 1.25. Speed first stays stable while `w dt < 2`. The pad has `w` = 100, so `dt` must stay below 0.02 s.

</details>

## Build It

```python
# x 1, v 0, pull back -x, dt 0.5: "euler" -> (1.0, -0.5), anything else -> (0.75, -0.5)
def step(method, x, v, acc, dt):
    if method == "euler":
        return x + dt * v, v + dt * acc(x)      # old speed
    v = v + dt * acc(x)                         # speed first
    return x + dt * v, v

# 10 s with dt 0.01: "euler" -> 0.39, "semi" -> 0.0095
def pendulum_drift(method, dt, T=10.0, q0=1.0) -> float:
    q, w, e0, worst = q0, 0.0, pendulum_energy(q0, 0.0), 0.0
    for _ in range(round(T / dt)):
        q, w = step(method, q, w, lambda a: -K_GRAV / J * math.sin(a), dt)
        worst = max(worst, abs(pendulum_energy(q, w) - e0) / e0)
    return worst

# dropped from 0.1 m with dt 0.003: "euler" -> 0.274, "semi" -> 0.099
def rebound_height(method, dt, h0=H0, T=0.6) -> float:
    acc = lambda x: -G + K_CONTACT * max(-x, 0.0)       # the pad pushes only below x = 0
    x, v, hit, apex = h0, 0.0, False, 0.0
    for _ in range(round(T / dt)):
        x, v = step(method, x, v, acc, dt)
        if abs(x) > 1e6:
            return math.inf
        hit = hit or x < 0
        apex = max(apex, x) if hit and x > 0 else apex
    return apex
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/12-simulation-and-sim-to-real/02-timestep-and-solver -q
python3 phases/12-simulation-and-sim-to-real/02-timestep-and-solver/code/main.py
```

## Use It

MuJoCo's default integrator is the speed-first update.

Sources: MuJoCo XML reference, `option/timestep` and `option/integrator` (https://mujoco.readthedocs.io/en/stable/XMLreference.html, opened 2026-11-09).

## Ship It

`outputs/skill-timestep-sweep.md` checks that a result does not depend on `dt`.

## Exercises

1. The old-speed update with `w dt` = 0.1. How much energy is added in one step?
2. A pad has `w` = 200. Below which step is the speed-first update stable?
3. In `code/main.py` change `K_CONTACT, G, H0 = 1e4` to `K_CONTACT, G, H0 = 4e4`, a pad four times harder. How high does "semi" bounce at 3 ms and at 19 ms?

<details><summary>Answers</summary>

1. 1 + 0.1^2 = 1.01, so 1%.
2. 2 / 200 = 0.01 s.
3. 0.108 m and 7.757 m. Now `w` is 200, and 19 ms is far above the limit of 10 ms.

Site mission: 0.105 m, close to 0.1. The euler column says 0.502 m, five times too high.

</details>
