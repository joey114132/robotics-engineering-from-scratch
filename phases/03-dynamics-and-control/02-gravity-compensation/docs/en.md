# Gravity Compensation

> Learn why a soft robot arm sags, and how the error in your weight guess decides how far.

**Type:** Build   **Prerequisites:** 01/02 Forward Kinematics   **Time:** ~15 minutes

## In Plain Words

A desk arm holding its hand out needs motor torque to carry its own weight. Gravity compensation is the motor's advance guess of that weight.

A guess too low lets the hand sag; too high, it rises. The position controller pulls the arm back toward its target like a spring, kp being the pull per unit of error. A lower kp lets the same wrong guess drift farther.

## Key Terms

- **Torque**: the twisting force a motor applies to a joint.
- **Gravity compensation**: adding a model's estimate of the arm's weight as torque in advance.
- **Position gain (`kp`)**: how hard the motor pulls the arm back per radian of error.
- **Feedforward (`ff`)**: torque added in advance from a model, before any error appears.
- **Residual**: the model's error, the gap between the feedforward and the torque gravity really needs.
- **Sag**: how far the arm ends up below (or above) its commanded angle.

## The Problem

You soften a robot arm so a person can push it, by lowering the position gain `kp`. Now the arm sags below the pose you commanded, or floats above it.

## The Concept

An arm lies level. The middle of its 2 kg upper arm is 0.2 m from the shoulder; of its 1 kg forearm, 0.6 m.

```text
twist = mass x 9.81 x distance across
upper arm: 2 x 9.81 x 0.2 = 3.92
forearm:   1 x 9.81 x 0.6 = 5.89
total                       9.81 Nm
```

The model guesses 20% too light; the spring holds the rest.

```text
guess: 0.8 x 9.81 = 7.85
left over: 9.81 - 7.85 = 1.96 Nm

sag = left over / kp
kp 60:  1.96 / 60 = 0.033 rad  (1.9 deg)
kp 30:  1.96 / 30 = 0.065 rad  (3.7 deg)
kp 15:  1.96 / 15 = 0.13  rad  (7.5 deg)
```

Half the spring, twice the sag.

![Residual over kp](../assets/diagram-sag-flow.png)

*Blue: the guess. Yellow: the real weight. Red: the gap. Purple: the spring. Green: the sag.*

![Three cases](../assets/diagram-sag-cases.png)

*Green: an exact guess holds. Red: too light droops, too heavy floats up.*

[![Two models](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Left: a light guess. Right: a heavy one. The amber balls mark the commanded hands. Drawn 6 times larger.*

![Sag against kp](../assets/fig-gravity-sag.png)

*Left: a light guess (orange) droops, a heavy one (blue) floats; both shrink as kp grows. Right: commanded (dashed) and actual (orange).*

A level, stretched arm has its weight farthest out, so it sags most. Straight up, the weight sits over the shoulder and needs no twist.

<details><summary>The math (optional)</summary>

At rest `kp (q_des - q) + ff = tau_g(q)`, so the sag is about `(ff - tau_g) / kp`. Gravity changes a little as the arm sags, so at `kp` 30 the exact answers are 3.70 degrees down (20% light) and 3.79 up (20% heavy).

</details>

## Build It

```python
def gravity_torque(q, m1, m2, l1, lc1, lc2, g: float = G) -> np.ndarray:   # arm level: [9.81, 1.962] Nm
    q1, q2 = q
    c1, c12 = np.cos(q1), np.cos(q1 + q2)          # 1 when a link is level, 0 when it points straight up
    t2 = m2 * lc2 * g * c12                        # elbow: 1 x 0.2 x 9.81 = 1.962
    t1 = (m1 * lc1 + m2 * l1) * g * c1 + t2        # shoulder: 3.924 + 3.924 + 1.962 = 9.81
    return np.array([t1, t2])

def sag(q_des, kp, ff_scale, **params) -> np.ndarray:   # kp 30 and a guess of 0.8: shoulder -0.065 rad, a droop
    return steady_state(q_des, kp, ff_scale, **params) - np.asarray(q_des, float)
```

`steady_state()` in the same file finds where the arm comes to rest.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/02-gravity-compensation -q
python3 phases/03-dynamics-and-control/02-gravity-compensation/code/main.py
```

## Use It

Model weights are often wrong. Measure the sag at several poses and correct the model.

## Ship It

`outputs/skill-gravity-comp-check.md` turns a measured sag into a model-error estimate.

## Exercises

1. The same arm with `kp` 100 and the guess 20% too light. How far does it sag?
2. An arm sags 0.05 rad with `kp` 40. How much twist does its model miss?
3. In `code/main.py`, change `0.8` to `1.2`. Which way does the arm go?

<details><summary>Answers</summary>

1. 1.96 / 100 = 0.0196 rad, about 1.1 degrees.
2. 0.05 x 40 = 2 Nm.
3. Up: the first number turns positive, about 0.0098 at `kp` 200. The guess is 1.96 Nm too much. Put it back afterwards.

Site mission: about twice as big, -0.039 then -0.077 rad for the shoulder.

</details>
