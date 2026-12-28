# Impedance Control

> Learn how to make a robot joint push back like a spring and damper, so a touch is gentle.

**Type:** Build   **Prerequisites:** 03/01 The Sampling Limit, 03/02 Gravity Compensation   **Time:** ~15 minutes

## In Plain Words

Push the hand of a desk arm with one finger. The motor makes the joint act like a spring with a damper, which resists motion. That behaviour is impedance.

A stiffer spring balances the same push with less movement. The damper does not change where the arm stops; it changes whether the arm wobbles back and forth before settling or glides in.

## Key Terms

- **Impedance**: how a joint pushes back when pushed, like a spring plus a damper.
- **Deflection**: how far a push moves the joint from its rest pose.
- **Stiffness (`K`)**: push back per unit of deflection.
- **Damping (`D`)**: resistance to speed.
- **Damping ratio (`zeta`)**: how strongly the damper calms the joint: at 1 it glides in, below 1 it wobbles.
- **Overshoot**: passing the final position before coming back.

## The Problem

A stiff robot arm fights every touch with full force. A robot handing you a cup should give a little when you take it, so a push moves the arm a small, known amount.

## The Concept

The joint stops where the spring's push equals yours.

```text
rest angle = push / stiffness
push 2 Nm, K 100:  2 / 100 = 0.02 rad
push 2 Nm, K 200:  2 / 200 = 0.01 rad
```

[![Same push, two stiffnesses](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Red: the same push. Blue: K 100. Green: K 200, half as far. Amber balls: where each should stop. Movement drawn 15 times larger.*

To choose K, divide the largest push by the movement you allow.

```text
20 N, at most 2 cm = 0.02 m
K = 20 / 0.02 = 1000 N/m
```

![Spring, damper, gravity](../assets/diagram-impedance-structure.png)

*Blue: what the motor adds up. Yellow: your finger. Purple: the joint. Green: where it rests.*

The damper decides how it gets there. For inertia `J` = 1 and K = 100:

```text
D = 2 x ratio x square root of (K x J)
ratio 1:    2 x 1   x 10 = 20  glides
ratio 0.2:  2 x 0.2 x 10 = 4   wobbles
```

![Step response](../assets/fig-impedance-response.png)

*Left: ratio 0.2 (orange) overshoots, 0.7 (blue) and 1 (gray) hardly or not at all. All stop at F / K. Right: stiffer moves less.*

![Choosing K and D](../assets/diagram-impedance-recipe.png)

*Yellow: the push and the allowed movement. Purple: K, then D. Green: the loop check.*

The loop holds each command for one step, so check spring and damper together. Checking the damper alone misses a stiff spring.

```text
dt^2 K/J + 2 dt D/J  must stay below 4
dt: the step in seconds    J: the inertia
```

<details><summary>The math (optional)</summary>

`tau = K (q_des - q) - D qd + tau_g`, and the damping ratio is `zeta = D / (2 sqrt(K J))`. The check above gives 0.04 with `J = 1`, `dt = 0.001`, `K = 100` and `D = 20`. With `K = 10000`, `D = 1` and `dt = 0.1` it gives 100.2, and the joint blows up.

</details>

## Build It

```python
def impedance_torque(q, qd, q_des, K, D, tau_g):   # joint 0.01 rad too far, at rest, K 100: 100 x -0.01 = -1 Nm, pushing back
    return K * (q_des - q) - D * qd + tau_g

def damping_for_zeta(K: float, J: float, zeta: float) -> float:   # damping_for_zeta(100, 1, 1) gives 20
    return 2.0 * zeta * np.sqrt(K * J)

def simulate(J: float, K: float, D: float, f_ext: float, dt: float, n: int) -> np.ndarray:   # a push of 2 Nm ends at 0.02 rad
    q = qd = 0.0
    out = np.empty(n)
    for i in range(n):
        tau = impedance_torque(q, qd, 0.0, K, D, tau_g=0.0)
        qd += dt * (tau + f_ext) / J   # new speed first, then the new angle (lesson 8)
        q += dt * qd
        out[i] = q
    return out
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/03-impedance-control -q
python3 phases/03-dynamics-and-control/03-impedance-control/code/main.py
```

## Use It

A robot that hands things to people uses a low K. A robot that drills uses a high one.

## Ship It

`outputs/skill-impedance-check.md` checks a `K`, `D` choice against the deflection budget.

## Exercises

1. Someone may push with 5 Nm, and the joint may move at most 0.05 rad. Which K?
2. K is 400 and the inertia is 1. Which D gives ratio 1?
3. In `code/main.py`, change `2.0, 1e-3` to `4.0, 1e-3`, twice the push. Where does the joint stop?

<details><summary>Answers</summary>

1. 5 / 0.05 = 100 Nm per radian.
2. 2 x 1 x 20 = 40.
3. 4 / 100 = 0.04 rad, printed after `steady`. The peak is about 0.061, because the ratio is still 0.2. Put it back afterwards.

Site mission: `peak` equals `steady`, both about 0.02. With ratio 1 the joint does not overshoot.

</details>
