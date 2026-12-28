# What a Simulator Approximates

> Find out which things a simulator leaves out of a real joint, and which one costs you most.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A metal arm hangs from a motor on a wall. The real hinge rubs, so each swing shrinks. A simulator with no friction swings farther.

The motor is also slow to push and the sensor is late.

## Key Terms

- **Torque**: the twisting push a motor gives a joint.
- **Friction**: rubbing that slowly drains movement.
- **Motor lag**: the delay before the motor's push catches up with the command.
- **Open-loop**: sending commands without checking sensors to correct them.
- **RMS error**: one number for how far the copy is from the real arm, on average. We call it the cost of a missing effect.

## The Problem

You test an arm in simulation and it looks perfect. On the real robot the same commands lag and stop short. The simulator left out something the hardware does.

## The Concept

Our "real arm" is also a program, the one with nothing left out. We send it and a copy the same commands and compare their angles. One number sums up the gap:

```text
gaps:     0.3   -0.4 rad
squared:  0.09   0.16
average:  0.125
root:     0.35 rad       this is the RMS error
```

Now leave one effect at a time out of the copy. On a 0.4 m arm the fingertip is off by the gap times 0.4 m:

```text
left out      gap         at the fingertip
friction      0.545 rad   22 cm
motor lag     0.042 rad   1.7 cm
sensor delay  0.029 rad   1.2 cm
```

Friction costs 13 times more than the lag, so model it first.

![Real vs sim](../assets/diagram-real-vs-sim.png)

*Red: the slow motor and the late sensor. Yellow: the arm with its friction. Grey, dashed: the simple copy that skips them.*

![Replay commands on real and simulated arms, rank the gaps](../assets/diagram-replay-rank.png)

*Blue: one list of commands. Yellow and grey: both arms run it. Red: the gap. Green: rank the gaps.*

![Real and simulated trajectories drift apart without friction](../assets/fig-divergence.png)

*Top: the real arm (blue) and a copy without all three (orange). Below, orange: no friction, green: no lag, dark grey: no delay.*

[![Three arms](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: the real arm, three times. Dark ghosts: copies without friction, lag and delay, from left to right. Only the left one drifts.*

<details><summary>The math (optional)</summary>

The arm follows `J w' = tm - b w - c tanh(w / eps) - k sin(q)`: motor push minus drag, rub and gravity. The motor follows the command `u` by `Tm tm' = u - tm`. The commands never look at a sensor (open-loop), since corrections would hide the gap.

</details>

## Build It

```python
# x = angle, speed, motor torque; returns how fast each one changes
def rhs(x, u, p):
    q, w, tm = x
    dw = (tm - p["b"] * w - p["c"] * math.tanh(w / EPS) - p["k"] * math.sin(q)) / p["J"]
    return (w, dw, (u - tm) / p["Tm"] if p["Tm"] > 0 else 0.0)

# sensor delay 0.02 s -> the same angles, 20 samples later
def measured(p, u_fn, T) -> np.ndarray:
    q, n = simulate(p, u_fn, T)[:, 0], round(p["delay"] / DT)
    return np.concatenate([np.full(n, q[0]), q[: len(q) - n]]) if n else q

# friction 0.545, motor lag 0.042, sensor delay 0.029, all three 0.543
def effect_costs(real, u_fn, T) -> dict:
    ref = measured(real, u_fn, T)
    off = {"friction": dict(b=0.0, c=0.0), "motor lag": dict(Tm=0.0), "sensor delay": dict(delay=0.0)}
    off["all three"] = {k: v for d in list(off.values()) for k, v in d.items()}
    return {n: float(np.sqrt(np.mean((measured({**real, **o}, u_fn, T) - ref) ** 2))) for n, o in off.items()}
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/12-simulation-and-sim-to-real/01-what-a-simulator-approximates -q
python3 phases/12-simulation-and-sim-to-real/01-what-a-simulator-approximates/code/main.py
```

## Use It

MuJoCo can switch these on: a constant rub (dry friction), a slow actuator (the motor's driving part) and a delayed command.

Sources: MuJoCo XML reference, `joint/frictionloss`, `actuator/dyntype`, `actuator/delay` (https://mujoco.readthedocs.io/en/stable/XMLreference.html, opened 2026-11-09).

## Ship It

`outputs/skill-sim-gap-ranking.md` ranks which missing effect to model first.

## Exercises

1. Three gaps are 0.1, -0.1 and 0.5 rad. What is the RMS error?
2. Without the motor lag the gap is 0.042 rad. How far off is the fingertip of a 1 m arm?
3. In `code/main.py` change `delay=0.02` to `delay=0.1`, a much later sensor. Does friction still cost the most?

<details><summary>Answers</summary>

1. (0.01 + 0.01 + 0.25) / 3 = 0.09, and its root is 0.3 rad. The one big gap dominates.
2. 0.042 x 1 = 0.042 m, 4.2 cm.
3. Yes, 0.533 rad. But the delay now costs 0.142 instead of 0.029, more than the lag.

Site mission: yes. Friction still costs 0.467 rad, against 0.045 and 0.030.

</details>
