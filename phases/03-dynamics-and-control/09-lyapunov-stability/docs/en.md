# Lyapunov Stability by Checking

> Learn how to check that a controller is stable from every starting state with one energy-like number.

**Type:** Build   **Prerequisites:** 03/04 PID and Tuning, 03/06 LQR   **Time:** ~15 minutes

## In Plain Words

Push an arm hanging from its joint a little to one side. It swings, each swing smaller as the brake takes energy out. Add up its energy of motion and its energy of height, and the total only goes down.

A Lyapunov function is such an energy-like number. A brake that reacts too late can push with the swing, adding energy.

## Key Terms

- **State**: the arm's angle and speed at one moment.
- **Lyapunov function (`V`)**: an energy-like number, zero at the goal and positive elsewhere. If it never rises, a start near the goal stays near it.
- **Slope (`vdot`)**: how fast the energy-like number changes as the system moves.
- **Level set**: all states with the same energy-like number, drawn as a curve.
- **Counterexample**: one state where the slope is positive, so this energy-like number fails the test. Another number might still work.
- **PD control**: a spring on the angle plus a brake on the rate (how fast the angle is changing).

## The Problem

You tuned a robot's controller and tested it with one simulation that settled. But a run that starts at rest never moves, even if the system is unstable, and one start can miss the corner where it blows up.

## The Concept

Hold the arm still, 1 rad to the side. Its height and its spring store energy.

```text
height: 9.81 x (1 - cos 1)
        = 9.81 x 0.46  = 4.51
spring: 10 x 1 x 1 / 2 = 5
V = 4.51 + 5 = 9.51
```

Friction `c` and the brake `kd` take energy out:

```text
slope of V = -(c + kd) x speed x speed
c = 0.1, speed 2

kd  2:  -(0.1 + 2) x 4 = -8.4   going down
kd -1:  -(0.1 - 1) x 4 = +3.6   going up!
at rest, speed 0:        0      shows nothing
```

One positive slope is enough: this `V` fails. A run from rest shows nothing.

![The Lyapunov test](../assets/diagram-lyapunov-logic.png)

*Blue: choose `V`. Purple: check its slope. Green: then the arm stays close.*

[![Rest, nudged and damped](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Left: a bad brake, at rest. Middle: the same brake after a nudge; the swing grows. Right (green): a good brake settles.*

![One run versus a sweep](../assets/diagram-lyapunov-sweep.png)

*Red: a bad brake. Yellow: one run misses it. Purple: many states find it.*

![Arrows and level sets](../assets/fig-lyapunov-level-sets.png)

*Angle across, speed up; one value of `V` per ring. Blue arrows never cross outward. Orange ones do.*

A good brake with old news can also push the wrong way.

![A late rate signal](../assets/fig-lyapunov-delay.png)

*Speed seen at once (blue) or 0.1 s late (dashed gray): `V` falls. 0.3 s late (orange): it climbs.*

<details><summary>The math (optional)</summary>

`V = 1/2 w^2 + (g/l)(1 - cos q) + 1/2 kp q^2` for angle `q` and speed `w`. Along the motion the spring and height terms cancel, leaving `dV/dt = -(c + kd) w^2`. So it is never positive exactly when `c + kd >= 0`.

</details>

## Build It

```python
def V(x, p):   # V([1, 0], DEFAULT) gives 9.51: held 1 rad to the side, not moving
    return 0.5 * x[1] ** 2 + G_L * (1 - np.cos(x[0])) + 0.5 * p["kp"] * x[0] ** 2

def vdot(x, p, h=1e-6):   # speed 2: about -8.4 with kd 2, and +3.6 with kd -1
    grad = np.array([(V(x + h * e, p) - V(x - h * e, p)) / (2 * h) for e in np.eye(2)])
    return float(grad @ f(x, p))

def check(p, n=20000, box=(3.0, 8.0), seed=0):   # tries n random states; returns the worst slope and where it is
    rng = np.random.default_rng(seed)
    xs = rng.uniform(-1, 1, (n, 2)) * np.array(box)
    vd = np.array([vdot(x, p) for x in xs])
    i = int(vd.argmax())
    return float(vd[i]), xs[i]
```

A clean check is evidence, not proof: the bad state may sit between the samples.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/09-lyapunov-stability -q
python3 phases/03-dynamics-and-control/09-lyapunov-stability/code/main.py
```

## Use It

SciPy's `minimize` on `-vdot` hunts the worst state.

## Ship It

`outputs/skill-lyapunov-check.md` turns a stability claim into a candidate `V` and a sweep.

## Exercises

1. Friction 0.1, brake 0.5, speed 3. What is the slope of `V`?
2. Friction 0.1. How negative may the brake be before some slope turns positive?
3. This prints `V` after 10 s with the speed 0.1 s late. Try `0.2`, then `0.3`.

```bash
(cd phases/03-dynamics-and-control/09-lyapunov-stability/code && python3 -c "from main import *; print(round(float(simulate(dict(DEFAULT,kd=5.0),[1.0,0.0],delay=0.1)[-1]),3))")
```

<details><summary>Answers</summary>

1. -(0.1 + 0.5) x 9 = -5.4.
2. Down to -0.1. There the slope is 0 at every speed.
3. 0.0, then 0.142: slower but still settling. At 0.3 it is over 300,000.

Site mission: positive (6.4), then 0, then 0. It flips at `kd` = -0.1, where friction and brake cancel.

</details>
