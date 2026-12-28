# Quadrotor Model

> Learn why a drone must tilt to move sideways, and why tilting makes it sink.

**Type:** Build   **Prerequisites:** 10/01 Inverted Pendulum and ZMP   **Time:** ~15 minutes

## In Plain Words

A drone hovers because its propellers throw air down, and the air pushes the drone up. That push is called thrust.

Tilt the hovering drone and part of the push shoves it sideways, so less holds it up. At the same thrust, a tilted drone sinks.

## Key Terms

- **Quadrotor**: a drone with four propellers.
- **Thrust (`T`)**: the total push of the propellers along the drone's body axis; it tilts with the drone.
- **Pitch (`theta`)**: the tilt angle of the drone body.
- **Torque (`tau`)**: a twist that tilts the drone; the only way to change the tilt.
- **Hover**: staying at one height.
- **Integration**: adding up a rate over time to get a total, like speed to distance.

## The Problem

Picture a drone told to move to the right. It seems to ignore you, then tips, drifts and loses height. In this flat model it has only two controls, thrust and one twist, for three things to move: sideways, up and down, and tilt.

## The Concept

A 0.5 kg drone weighs 4.9 N, so 4.9 N of thrust holds it still. Now it tilts by 20 degrees and keeps that thrust:

```text
sideways:  4.9 x sin 20 = 4.9 x 0.34 = 1.7 N
upward:    4.9 x cos 20 = 4.9 x 0.94 = 4.6 N
missing:   4.9 - 4.6 = 0.3 N, so it sinks

to hold its height:  4.9 / 0.94 = 5.2 N
```

Flying sideways costs 6% more thrust here.

![Tilt splits thrust into sideways and upward parts](../assets/diagram-thrust-split.png)

*Yellow: the tilted thrust. Purple: its sideways part. Green: what is left to go up. Red: it sinks.*

[![Two drones](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber line: the starting height. Blue keeps 4.9 N and sinks. Green gives 5.2 N and stays level with the line.*

The sideways part also comes late, because the drone must tilt first. A small steady twist (0.002 Nm) gives:

```text
after 0.27 s:  tilted 1 degree, hardly moved
after 0.47 s:  moved 1 cm
after 1.0 s:   moved 20 cm
```

![Torque tilts the drone first, then sideways motion builds slowly](../assets/diagram-torque-to-position.png)

*Blue: the twist. Purple: turning, tilt, sideways push. Green: only then the position.*

![More thrust only climbs; a torque step tilts then travels](../assets/fig-tilt-then-move.png)

*Left: more thrust, only the height (blue) grows. Right: the tilt (blue) comes before the movement (orange).*

<details><summary>The math (optional)</summary>

`m x'' = T sin(theta)`, `m z'' = T cos(theta) - m g` and `I theta'' = tau`, where `I` is how hard the drone is to twist. A steady twist from hover gives `x = g tau t^4 / (24 I)` for small tilts: four sums in a row, so a slow start.

</details>

## Build It

```python
# 0.5 kg -> 4.9 N
def hover_thrust(m, g: float = G):
    return m * g

# tilted 20 degrees at 4.905 N (m g) -> 3.36 m/s^2 sideways, -0.59 m/s^2 up
def deriv(s, T, tau, m, I, g: float = G):
    th = s[2]
    return np.array([s[3], s[4], s[5], T * np.sin(th) / m, T * np.cos(th) / m - g, tau / I])

# many small steps; control gives (thrust, twist) at every step
def simulate(s0, control, m, I, dt, t_end, g: float = G):
    n = int(round(t_end / dt))
    t, s = np.arange(n + 1) * dt, np.empty((n + 1, 6))
    s[0] = s0
    for i in range(n):
        T, tau = control(t[i], s[i])
        f = lambda y: deriv(y, T, tau, m, I, g)
        k1 = f(s[i]); k2 = f(s[i] + dt / 2 * k1); k3 = f(s[i] + dt / 2 * k2); k4 = f(s[i] + dt * k3)
        s[i + 1] = s[i] + dt / 6 * (k1 + 2 * k2 + 2 * k3 + k4)
    return t, s
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/10-legged-and-aerial/03-quadrotor-model -q
python3 phases/10-legged-and-aerial/03-quadrotor-model/code/main.py
```

## Use It

The last test compares the end state with a ready-made SciPy solver.

## Ship It

`outputs/skill-quadrotor-model-check.md` reviews a quadrotor model for hover thrust, tilt coupling and units.

## Exercises

1. A 1 kg drone hovers (gravity 9.81 m/s^2). How much thrust is that?
2. The same drone tilts by 60 degrees, where cos is 0.5. How much thrust holds its height?
3. In `code/main.py` change `m, I = 0.5, 0.004` to `m, I = 0.5, 0.008`, a drone twice as hard to twist. How do tilt and distance change?

<details><summary>Answers</summary>

1. 1 x 9.81 = 9.81 N.
2. 9.81 / 0.5 = 19.6 N, twice as much.
3. Both halve: 7.2 degrees instead of 14.3, and 0.102 m instead of 0.204.

Site mission: 28.6 degrees and 0.405 m, about double. It also sinks 4 cm, because the thrust stays the same.

</details>
