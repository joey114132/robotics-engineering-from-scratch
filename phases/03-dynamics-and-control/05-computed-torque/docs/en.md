# Computed Torque

> Learn how to cancel an arm's own swing forces in advance, so a fast motion stays on track.

**Type:** Build   **Prerequisites:** 03/03 Impedance Control, 03/04 PID and Tuning   **Time:** ~15 minutes

## In Plain Words

A two-link arm sweeps across a table. With the elbow straight the same swing takes more shoulder torque, and a fast swing makes each link tug on the other.

Computed torque uses the arm's equations to work out the torque these effects demand, and supplies it in advance. A small correction handles the leftover error.

## Key Terms

- **Torque**: a twisting push, such as a motor's push on a joint.
- **Dynamics**: the equations linking torques to joint motion.
- **Computed torque**: using the arm's equations to cancel its dynamics, then controlling what is left.
- **Inertia matrix (`M`)**: how heavy the arm feels to each joint; it changes with the elbow angle.
- **Coriolis torque**: the pull links exert on each other when they swing fast.
- **PD controller**: pushes in proportion to how far the arm is from its plan, and brakes in proportion to its speed.

## The Problem

A simple controller (the program steering the arm) makes a robot arm follow a slow motion well. Make the same motion four times faster, and the arm lags and wobbles.

## The Concept

`M` says how much twist each joint needs per unit of speed-up. Top left: how heavy the shoulder feels.

```text
elbow straight     elbow at 90 degrees
0.6650  0.2075     0.4150  0.0825
0.2075  0.0825     0.0825  0.0825
```

The plan speeds the shoulder up by 10 rad/s per second, with the elbow still.

```text
elbow straight
shoulder: 0.665  x 10 = 6.65 Nm
elbow:    0.2075 x 10 = 2.08 Nm
elbow at 90 degrees
shoulder: 0.415  x 10 = 4.15 Nm
```

The elbow needs 2.08 Nm just to stay still: the links tug on each other.

![PD fails at speed](../assets/diagram-pd-blind-spot.png)

*Follow the arrows. Yellow: a fast swing. Red: tugs and a growing miss. Gray: PD sees only a surprise.*

![Inertia and torques](../assets/fig-model-terms.png)

*Left: the shoulder (blue) feels heaviest with the elbow straight. Right: twist PD does not expect.*

Computed torque supplies that twist in advance and corrects the miss, here 0.01 rad:

```text
wanted: 10 + 400 x 0.01 = 14
shoulder: 0.665 x 14 = 9.31 Nm
```

![Computed torque in two layers](../assets/diagram-computed-torque.png)

*Blue: the plan. Purple: correct, then turn it into twist. Yellow: the arm. Green: the miss fades.*

![Tracking error](../assets/fig-tracking-error.png)

*Orange: PD. Blue: exact model, about 300 times less error. Gray: masses 20% wrong, still better than PD.*

[![Wrong masses](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Wrong masses. Dark bar: the plan. Blue (PD) misses by up to 0.19 rad, green (computed torque) by 0.038.*

<details><summary>The math (optional)</summary>

`tau = M(q) a + h(q, qd)` with `a = qdd_d + kd ed + kp e`, where `h` holds the swing terms. With an exact model the miss obeys `e'' + kd e' + kp e = 0`. Here `kp = 400` and `kd = 40`. A free swing with no twist or friction keeps its energy of motion.

</details>

## Build It

```python
def mass(q, p):   # elbow straight: [[0.665, 0.2075], [0.2075, 0.0825]]
    c2 = np.cos(q[1])   # 1 with the elbow straight, 0 at 90 degrees
    a = p["m2"] * p["l1"] * p["lc2"] * c2
    m22 = p["I2"] + p["m2"] * p["lc2"] ** 2
    m11 = p["I1"] + p["m1"] * p["lc1"] ** 2 + p["m2"] * (p["l1"] ** 2 + p["lc2"] ** 2) + p["I2"] + 2 * a
    return np.array([[m11, m22 + a], [m22 + a, m22]])

def coriolis(q, qd, p):   # elbow at 90 degrees, shoulder at 2 rad/s: [0, 0.5], a tug on the elbow
    h = p["m2"] * p["l1"] * p["lc2"] * np.sin(q[1])
    return np.array([-h * (2 * qd[0] * qd[1] + qd[1] ** 2), h * qd[0] ** 2])

def computed_torque(q, qd, ref, model):   # ref: planned angle, speed and speed-up
    (qr, vr, ar), e, ed = ref, ref[0] - q, ref[1] - qd
    return mass(q, model) @ (ar + 2 * OMEGA * ed + OMEGA**2 * e) + coriolis(q, qd, model)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/05-computed-torque -q
python3 phases/03-dynamics-and-control/05-computed-torque/code/main.py
```

## Use It

MuJoCo's `mj_inverse` can check your equations.

Sources: [MuJoCo API reference](https://mujoco.readthedocs.io/en/stable/APIreference/APIfunctions.html), checked 2026-11-09.

## Ship It

`outputs/skill-computed-torque-check.md` reviews a model-based controller.

## Exercises

1. Elbow straight, both joints speed up by 10 rad/s per second. What twist does the shoulder need?
2. The miss is 0.02 rad, the plan's speed-up 0. What speed-up does the correction ask for?
3. In `code/main.py`, change `2 * np.pi` to `np.pi`: the swing takes twice as long. Does the PD error shrink by about 2 or about 4?

<details><summary>Answers</summary>

1. 0.665 x 10 + 0.2075 x 10 = 8.73 Nm.
2. 400 x 0.02 = 8 rad/s per second.
3. About 4, from 0.24 to 0.058. Half the speed needs a quarter of the speed-up. Put it back afterwards.

Site mission: yes. PD misses by 0.28 rad, computed torque by 0.038.

</details>
