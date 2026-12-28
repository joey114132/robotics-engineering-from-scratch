# PID and Tuning

> Learn how the three parts of the most common controller work, and what goes wrong when you turn them up.

**Type:** Build   **Prerequisites:** 03/01 The Sampling Limit, 03/03 Impedance Control   **Time:** ~15 minutes

## In Plain Words

A controller with three parts, P, I and D, steers a toy car to a stop line. P pushes harder the farther the car is from the line. D brakes harder the faster it moves. I adds push the longer the car stays short, beating a headwind. With the pedal floored, I keeps adding, then shoves the car past the line. Anti-windup stops that.

## Key Terms

- **PID**: a way to steer something with three parts: P (the error), I (the error added up over time) and D (a brake on speed).
- **Gain**: how strongly a controller reacts, such as push per unit of error.
- **Steady offset**: the error left when something pushes on the joint all the time and only P and D are working.
- **Saturation**: the motor is at its torque limit and cannot push harder.
- **Windup**: the I part keeps growing during saturation, then causes overshoot.
- **Stable**: a loop that settles instead of buzzing or blowing up.

## The Problem

A robot joint shook, so someone turned up push and brake strengths (gains). Now it buzzes: the joint, the motor and the control rate limit the gains.

## The Concept

The joint is 0.5 short, moving at speed 2, and I has saved up 5.

```text
P:  100 x 0.5 =  50   push toward it
I:                5   saved push
D:  -20 x 2   = -40   brake
sum: 50 + 5 - 40 = 15
```

![Three terms, one limit](../assets/diagram-pid-structure.png)

*Blue: the error. Purple: P, I and D. Gray: add, then clip at the motor's limit. Yellow: the joint.*

Now something always pushes back with 20. P and D alone stop where P equals it:

```text
100 x error = 20, so error = 0.2
I adds 300 x 0.2 = 60 per second
until it holds the 20 itself: error 0
```

[![Two toy cars hold a line while a steady push arrives](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Red: the push. Blue (P, D) stays short. Green (with I) returns.*

![P, P+D and P+I+D](../assets/fig-pid-terms.png)

*P rings, D calms it. After the push arrives (orange line) only I returns.*

But I keeps adding at the motor's limit.

![Integral windup piles up while the motor saturates](../assets/diagram-windup.png)

*Yellow: the limit. Red: I grows and shoves the car too far. Green: the fix, stop adding.*

![Clamped windup](../assets/fig-windup.png)

*Orange: 1.5 rad too far. Blue: fixed, 0.3.*

![Raised gains](../assets/fig-raised-gains.png)

*Left: gains too high (orange) flip the command every step. Right: above the dashed line the motion grows.*

That right-hand number: how many times bigger the worst motion gets each step. Above 1, it grows.

<details><summary>The math (optional)</summary>

P and D alone leave the offset `load / kp`. The loop number is the largest eigenvalue size of the update matrix, from `spectral_radius()`. It ignores the motor limit. `kd` above about `2 J / dt` breaks the loop (lesson 21).

</details>

## Build It

```python
def simulate(J, b, kp, ki, kd, dt, n, q_des=1.0, load=0.0, t_load=0.0, umax=np.inf, anti_windup=True):
    q = v = I = 0.0
    out = np.empty((3, n))
    for i in range(n):
        e = q_des - q
        raw = kp * e + I - kd * v              # 50 + 5 - 40 = 15
        u = float(np.clip(raw, -umax, umax))   # raw 200 with umax 20 gives 20
        if not anti_windup or u == raw or e * raw < 0:   # at the limit and pushing deeper: stop adding
            I += ki * e * dt                   # 300 x 0.2 x 0.001 = 0.06 more push each step
        v += dt / J * (u - b * v - (load if i * dt >= t_load else 0.0))
        q += dt * v
        out[:, i] = q, u, I
    return out                                 # the angle, the push and the I part at every step

def spectral_radius(J, b, kp, kd, dt, ki=0.0):   # kd 2 gives 0.946: settles.  kd 40 gives 1.015: grows
    return float(np.abs(np.linalg.eigvals(closed_loop_matrix(J, b, kp, kd, dt, ki))).max())
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/04-pid-and-tuning -q
python3 phases/03-dynamics-and-control/04-pid-and-tuning/code/main.py
```

## Use It

ROS 2's control toolbox has ready-made anti-windup.

Sources: [control_toolbox](https://control.ros.org/master/doc/control_toolbox/doc/index.html), [PID controller](https://control.ros.org/rolling/doc/ros2_controllers/pid_controller/doc/userdoc.html), checked 2026-11-09.

## Ship It

`outputs/skill-pid-tuning-check.md` reviews a gain change for offset, windup and the sampling limit.

## Exercises

1. The steady push is 20 and `kp` is 200. What offset do P and D leave?
2. `kp` 100, `kd` 20, error 1, speed 1, I 0, motor limit 20. What does it push with, and does the fixed I add?
3. This prints the overshoot. Change `True` to `False`.

```bash
(cd phases/03-dynamics-and-control/04-pid-and-tuning/code && python3 -c "from main import *; print(round(overshoot(simulate(1,2,100,300,20,1e-3,12000,q_des=2,umax=20,anti_windup=True)[0],2),2))")
```

<details><summary>Answers</summary>

1. 20 / 200 = 0.1.
2. 100 - 20 = 80 is asked, so it pushes with 20. I does not add: the motor is at its limit and the error asks for more.
3. 0.31 with the fix, 1.47 without.

Site mission: above 1, about 1.015. The motion grows 1.5% every step.

</details>
