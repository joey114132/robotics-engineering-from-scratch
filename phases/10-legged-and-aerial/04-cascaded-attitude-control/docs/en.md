# Cascaded Attitude Control

> Learn how a drone stays level against steady wind, with a control rule that remembers.

**Type:** Build   **Prerequisites:** 10/03 Quadrotor Model   **Time:** ~15 minutes

## In Plain Words

A steady gust leans on a drone's nose. A simple rule pushes back in proportion to the tilt, so the drone must stay tilted to push as hard as the gust.

Cascaded attitude control adds a memory, the integral: a running total of the error. While the drone is not level, the memory adds push until it matches the gust. Then the drone is level and still resisting.

## Key Terms

- **Attitude**: how the drone is tilted in space.
- **PD control**: pushing back in proportion to the error and to how fast the error changes.
- **Cascade**: two loops, an angle loop outside that commands a turning speed to a rate loop inside.
- **Integral**: a running total of the error; it keeps growing while any error remains.
- **Gain**: the factor that turns an error into a push.
- **Stable**: a disturbance dies out instead of growing.

## The Problem

Picture a drone pushed by a one-second gust. A simple rule leans and stays leaning for the whole gust, so the drone drifts. A larger angle gain shrinks the lean, but the torque that holds against the gust stays the same.

## The Concept

A gust twists the drone with 0.1 Nm. The simple rule pushes back 0.9 Nm for each radian of lean, so it needs a lean:

```text
0.9 x lean = 0.1
lean = 0.1 / 0.9 = 0.11 rad = 6.4 degrees
```

Add a memory that grows while the drone leans. It takes over part of the work:

```text
memory   left for the lean   lean
0        0.10 / 0.9          6.4 degrees
0.05     0.05 / 0.9          3.2 degrees
0.10     0                   0, level
```

At level the memory stops growing and holds the gust. Real drones cap the memory (windup).

![Single PD loop on angle leaves a steady lean](../assets/diagram-single-pd.png)

*Blue: the lean. Purple: the push. Yellow: the drone in the gust. No memory, so 6.4 degrees stay.*

![Cascade: outer angle loop around an inner rate loop](../assets/diagram-cascade.png)

*Purple: the outer loop asks for a turning speed, the inner one, with the memory ("PI"), delivers it.*

[![Push back](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Red: the gust. Amber: the push back, equal on both. Blue, no memory, leans. Green, with memory, is level.*

![Gust response](../assets/fig-gust-response.png)

*Orange: no memory. Blue: with memory. Grey band: the gust. Afterwards blue swings the other way: the memory still pushes.*

<details><summary>The math (optional)</summary>

The outer loop asks for a turning speed `k_theta e`, the inner one pushes `k_w (k_theta e - omega)`. That alone is the simple rule, with `kp = k_w k_theta` and `kd = k_w`. The memory adds `k_i` times the summed rate error. Too much memory with a weak `k_w` swings out of control.

</details>

## Build It

```python
# kp 0.9, leaning 0.111 rad, not turning -> pushes back 0.1 Nm
def pd(kp, kd):
    return lambda ref, th, w, dt: kp * (ref - th) - kd * w

# the same lean -> 0.1 Nm at first, then a little more at every tick
def cascade(k_theta, k_w, k_i):
    z = [0.0]                                   # the memory

    def ctrl(ref, th, w, dt):
        e_w = k_theta * (ref - th) - w          # outer loop: how fast it should turn, minus how fast it does
        z[0] += e_w * dt
        return k_w * e_w + k_i * z[0]           # inner loop: push on that error, plus the memory

    return ctrl

# gust 0.1 Nm at 0.5 s -> after 1 s of it pd leans 6.4 degrees, cascade 0.05
def simulate(ctrl, I, dt, t_end, disturbance, ref):
    n = int(round(t_end / dt))
    t = np.arange(n + 1) * dt
    th, w, tau = np.zeros(n + 1), np.zeros(n + 1), np.zeros(n + 1)
    for i in range(n):
        tau[i] = ctrl(ref(t[i]), th[i], w[i], dt)
        w[i + 1] = w[i] + (tau[i] + disturbance(t[i])) / I * dt
        th[i + 1] = th[i] + w[i + 1] * dt
    tau[n] = tau[n - 1]
    return t, th, w, tau
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/10-legged-and-aerial/04-cascaded-attitude-control -q
python3 phases/10-legged-and-aerial/04-cascaded-attitude-control/code/main.py
```

## Use It

The last test checks stability against a ready-made SciPy tool.

## Ship It

`outputs/skill-cascade-loop-check.md` reviews an attitude cascade for its integral and windup limits.

## Exercises

1. The gust is 0.1 Nm and the simple rule's gain doubles to 1.8. How large are the lean and push?
2. The gust is 0.2 Nm and the memory holds 0.11. What lean is left at gain 0.9?
3. In `code/main.py` change `0.084, 0.5` to `0.084, 2.0`, a faster memory. How does the peak lean of the cascade change?

<details><summary>Answers</summary>

1. 0.1 / 1.8 = 0.056 rad, 3.2 degrees. It still pushes 0.1 Nm.
2. 0.09 / 0.9 = 0.1 rad, 5.7 degrees.
3. From 3.93 to 2.1 degrees. The swing afterwards shrinks too, from -3.91 to -2.1.

Site mission: the same as plain PD, 6.65 degrees at the peak and 6.37 at 1.5 s. Without memory the two loops are the simple rule.

</details>
