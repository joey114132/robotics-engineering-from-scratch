# Arm Pick and Place in Simulation

> Put four earlier ideas together to make a robot arm move a ball, and see what breaks when one is missing.

**Type:** Build   **Prerequisites:** 02/02 Inverse Kinematics, 03/02 Gravity Compensation, 09/01 Trajectory Profiles   **Time:** ~30 minutes

## In Plain Words

A bench arm lifts a ball off a post (A) and sets it on a marker (B). Gravity pulls the arm down, so it needs a steady upward push just to hold still.

Gravity feedforward adds that push in advance. Without it, the controller pushes back only after the arm sags, so the ball lands beside the marker.

## Key Terms

- **Inverse kinematics (IK)**: finding the joint angles that put the hand at a chosen point.
- **PD loop**: a controller, the program that drives the motor, which pushes by how far off the arm is and brakes by how fast it moves.
- **Feedforward**: a push worked out before the arm moves, not after an error shows.
- **Sag**: the steady drop of the arm below its planned pose because of gravity.
- **Waypoint**: a pose the path must pass through, such as hovering over A.
- **Energy check**: a test of the arm model. With no motor push and no friction, a correct model keeps swinging about as high.

## The Problem

Each earlier lesson passes its own test, yet the arm sets the ball 2 cm off its marker. Where does the miss come from?

## The Concept

At the marker B, gravity turns the shoulder down with 6.11 Nm. Without feedforward only the controller's spring holds it, and a spring must bend to push. Its strength `kp` is 150 Nm per radian:

```text
sag at the shoulder    6.11 / 150  = 0.04 rad
the hand is 0.5 m out  0.04 x 0.5  = 0.02 m
allowed at B                         0.005 m
```

So the ball lands 2 cm off, though no part is broken. Feedforward adds the 6.11 Nm from the start, and the spring has nothing left to hold.

![Pick and place chain: IK, path, controller, arm](../assets/diagram-pick-place-system.png)

*Follow the numbers. Blue: the job. Purple: what the program computes. Yellow: the arm. Green: the check.*

![Broken chain](../assets/diagram-pick-place-broken.png)

*Grey: feedforward gone. Purple: the spring sinks. Red: what goes wrong.*

[![Two arms](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Pale ball: the marker. Blue loses its feedforward and sags. Green keeps it. The sag is drawn 6 times bigger.*

![Tip follows the plan and ends on the marker](../assets/fig-pick-place-result.png)

*With feedforward. Left: the hand's path from A (square) to B (star). Right: it lags while moving, then ends at 0 mm.*

![Without feedforward the tip sags off the plan](../assets/fig-pick-place-sag.png)

*Orange: without feedforward, never under the 5 mm limit (dashed) after the start. Blue: with it.*

<details><summary>The math (optional)</summary>

The arm follows `M(q) a + C(q, v) + g(q) = tau`. At rest `tau = kp * error`, so `error = g(q) / kp`. The path between two poses is a quintic, a curve that starts and ends at rest.

</details>

## Build It

```python
# hand at B, (0.15, 0.50) -> joint angles (0.42, 1.72) rad
def ik(p):
    x, y = p
    c2 = (x * x + y * y - L[0] ** 2 - L[1] ** 2) / (2 * L[0] * L[1])
    if abs(c2) > 1:
        raise ValueError(f"unreachable: {p}")
    s2 = np.sqrt(1 - c2 * c2)
    return np.array([np.arctan2(y, x) - np.arctan2(L[1] * s2, L[0] + L[1] * c2), np.arctan2(s2, c2)])

# at B -> 6.11 Nm at the shoulder, -1.06 at the elbow
def gravity(q):
    t2 = P["m2"] * P["lc2"] * G * np.cos(q[0] + q[1])
    return np.array([(P["m1"] * P["lc1"] + P["m2"] * P["l1"]) * G * np.cos(q[0]) + t2, t2])

# in run(), every millisecond: feedforward + spring + brake. ff 1.0 -> 0.00 mm off, ff 0.0 -> 20.24 mm
q, v = step(q, v, ff * gravity(qd) + kp * (qd - q) + kd * (vd - v))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/16-capstones/01-arm-pick-and-place-sim -q
python3 phases/16-capstones/01-arm-pick-and-place-sim/code/main.py
```

## Use It

MuJoCo and other simulators compute the arm's motion for you.

Sources: [MuJoCo mjData reference](https://mujoco.readthedocs.io/en/stable/APIreference/APItypes.html), read 2026-11-09.

## Ship It

`outputs/skill-pick-place-miss-triage.md` traces a miss at B to its likely stage.

## Exercises

1. Without feedforward, `kp` 150 misses by 2 cm. How far off with 300?
2. Which `kp` would bring 2 cm down to 5 mm?
3. In `code/main.py` change `1e-3, 150.0` to `1e-3, 600.0`. Does the `ff=0.0` line pass now? Why is this still a poor fix?

<details><summary>Answers</summary>

1. Half as far: about 1 cm. `run()` gives 9.95 mm.
2. Four times stiffer: 600.
3. Just: 4.93 mm. But the arm still sags, and on a real arm a very stiff spring shakes.

Site mission: 0.9 passes with 2.03 mm, 0.5 fails with 10.14 mm.

</details>
