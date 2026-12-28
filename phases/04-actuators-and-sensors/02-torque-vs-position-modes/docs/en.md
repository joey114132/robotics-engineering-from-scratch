# Torque vs Position Modes

> Learn why a robot joint can stay stiff when you ask it to be soft, and what fixes that.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Press up on the hand of a robot arm. Inside the joint, the drive pulls the hand back toward its target angle like a spring of fixed strength. Your program can ask for a softer spring, but in position mode the drive ignores the request. In torque mode your program writes the pull itself.

## Key Terms

- **Torque mode**: your program tells the drive how hard to twist, and the drive obeys.
- **Position mode**: your program gives a target angle, and the drive's own control code picks the torque.
- **PD controller**: pulls back in proportion to how far the angle is from the target, and brakes in proportion to speed.
- **Gain**: a number that sets how strongly a controller reacts. A bigger gain means a harder pull.
- **Stiffness (`K`)**: torque per radian (a unit of angle) of error. High means the joint resists a push.
- **Admittance layer**: code that measures a push and moves the target so the joint acts soft.

## The Problem

You push on a robot arm that should give way like a soft spring, but it stays stiff. The drive never heard the request.

## The Concept

You ask for a soft spring, `K = 20`, and push with 2 Nm (newton metres, a twist):

```text
how far it gives = push / spring

torque mode, your spring:
  2 / 20  = 0.1 rad
position mode, the drive's spring:
  2 / 400 = 0.005 rad
```

In position mode the joint gives 20 times less. Your 20 never reaches the motor.

![Who writes torque](../assets/diagram-mode-loops.png)

*Blue: your program. Purple: your torque. Red: the drive's own spring. Yellow: the pushed joint.*

If the drive takes only positions, an admittance layer helps. It moves the target by the give you want:

```text
the target moves    2 / 20  = 0.1 rad
the drive's spring  2 / 400 = 0.005 rad
together            0.105 rad
felt spring         2 / 0.105 = 19
```

[![Admittance clip](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Red arrow: the push. Amber: the target. Blue: plain position mode. Green: the layer lifts the target.*

![Mode options](../assets/diagram-mode-options.png)

*Green: a drive that takes torque. Yellow: one that takes only positions. Red: what is left to do there.*

![Push response and stiffness](../assets/fig-mode-stiffness.png)

*Blue: torque mode. Orange: position mode, always 400. Dashed grey: with the layer. Left: angle in thousandths of a radian. Right: spring asked for and felt.*

<details><summary>The math (optional)</summary>

The joint follows `J*qdd = tau - b*qd + tau_ext`, where `tau_ext` is the push. At rest `tau = -tau_ext`, so torque mode gives `tau_ext / K` and position mode `tau_ext / kp_in`. With the layer it is `tau_ext * (1/K + 1/kp_in)`, so the joint never feels stiffer than `kp_in`.

</details>

## Build It

```python
def run(mode, q_des=0.0, K=20.0, D=None, push=2.0, kp_in=400.0, kd_in=40.0, J=0.1, b=0.05, T=3.0, dt=1e-4, t_push=0.5):
    D = 1.4 * np.sqrt(K * J) if D is None else D
    n = int(round(T / dt))
    q, qd = 0.0, 0.0                                # joint angle and speed
    out = np.zeros(n + 1)
    for k in range(n):
        ext = push if k * dt >= t_push else 0.0     # the push starts at 0.5 s
        if mode == "torque":
            tau = K * (q_des - q) - D * qd          # your spring, K = 20
        elif mode == "position":
            tau = kp_in * (q_des - q) - kd_in * qd  # the drive's spring, 400. K is not in this line
        elif mode == "admittance":
            tau = kp_in * (q_des + ext / K - q) - kd_in * qd   # the target moves by push / K = 0.1
        else:
            raise ValueError(f"unknown mode {mode!r}")
        qd += dt * (tau - b * qd + ext) / J
        q += dt * qd
        out[k + 1] = q
    return np.arange(n + 1) * dt, out               # times and angles

# felt_stiffness("torque", 20) -> 20,  ("position", 20) -> 400,  ("admittance", 20) -> 19.05
def felt_stiffness(mode, K, push=2.0, q_des=0.0, **kw):
    _, q = run(mode, q_des=q_des, K=K, push=push, **kw)
    return push / (q[-1] - q_des)                   # 2 / 0.1 = 20
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/04-actuators-and-sensors/02-torque-vs-position-modes -q
python3 phases/04-actuators-and-sensors/02-torque-vs-position-modes/code/main.py
```

## Use It

In ros2_control (the ROS 2 framework for motor control), each joint declares which commands it takes, such as position or effort (torque).

Sources: [ros2_control full tutorial](https://control.ros.org/master/doc/ros2_control_demos/example_7/doc/userdoc.html), accessed 2026-11-09.

## Ship It

`outputs/skill-drive-mode-check.md` decides whether a drive can act as a soft spring.

## Exercises

1. You push with 3 Nm and ask for 30. The drive's spring is 400. How far does the joint give in torque mode and in position mode?
2. An admittance layer asks for 400 on the same drive. How stiff does a 2 Nm push feel?
3. In `code/main.py` change `felt_stiffness(mode, 20.0)` to `felt_stiffness(mode, 10.0)`. Which lines change?

<details><summary>Answers</summary>

1. Torque mode 3 / 30 = 0.1 rad. Position mode 3 / 400 = 0.0075 rad.
2. 2 / 400 + 2 / 400 = 0.01 rad, and 2 / 0.01 = 200. The two springs add their give.
3. Torque goes from 20 to 10 and admittance from 19.05 to 9.76. Position stays at 400.

Site mission: about 100 (100.19). The drive's gain wins, and your 20 changes nothing.

</details>
