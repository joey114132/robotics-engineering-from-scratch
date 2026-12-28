# Trajectory Profiles

> Learn why a smooth-looking move can still jolt a robot arm, and how to plan a gentler one.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A bench arm swings from one pose to another and stops. To change speed, the motor pushes. The faster the speed must change, the harder it pushes. That rate of change is acceleration.

If acceleration jumps from zero to a large value, the push jumps too and the arm gets a knock. A quintic profile starts and ends with zero acceleration, so the extra push for acceleration grows smoothly.

## Key Terms

- **Trajectory profile**: the plan of how a joint's position changes over time between two poses.
- **Acceleration**: how fast the speed changes; changing a joint's speed takes extra push from the motor.
- **Jerk**: how fast the acceleration changes. A jump in acceleration is a spike in jerk.
- **Quintic**: the simplest curve whose position, speed and acceleration are all set at both ends.
- **Torque**: the turning force a motor applies to a joint.
- **Control tick**: one step of the program that drives the motor; here 0.002 s.

## The Problem

Picture a robot arm moving between two poses along a smooth-looking curve. It reaches the target at rest, yet it knocks at the start of the move.

## The Concept

A joint must turn 1 rad in 2 s. The simplest plan speeds up for 0.5 s, cruises, then slows down for 0.5 s:

```text
cruise:        1 / (2 - 0.5) = 0.6667 rad/s
acceleration:  0.6667 / 0.5  = 1.333 rad/s^2
```

Before the start the acceleration was 0. One control tick later, 0.002 s, it is 1.33. That jump is the knock:

```text
trapezoid jerk:  1.333 / 0.002 = 667
quintic jerk:    60 x 1 / 2^3 = 7.5
```

The quintic builds up its acceleration slowly.

![One arm move planned three ways: cubic, quintic, trapezoid](../assets/diagram-profile-choice.png)

*Blue: three plans. Red: the acceleration jumps. Green: it starts and ends at 0.*

![Cubic, quintic and trapezoid profiles compared from rest to rest](../assets/fig-profiles.png)

*Orange: cubic. Green: quintic. Grey dashes: trapezoid. On the right only green starts at 0.*

[![Two arms](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Red arrows: the acceleration. Blue arm: trapezoid, on and off at once. Green arm: quintic, grows and fades.*

![Jerk chain](../assets/diagram-jerk-chain.png)

*Red and yellow: a cubic's jump becomes a knock. Green: the quintic has none.*

![Peak jerk against sample period for three profiles](../assets/fig-jerk-vs-dt.png)

*Shorter ticks, on the left, make the jumps look worse. The green quintic stays flat.*

<details><summary>The math (optional)</summary>

With `s = t / T` and `d` the distance, the quintic is `q0 + d (10 s^3 - 15 s^4 + 6 s^5)`: six numbers for position, speed and acceleration at both ends. A cubic has only four, so its acceleration is free to jump. The quintic's peak jerk is `60 d / T^3`.

</details>

## Build It

```python
# 0 to 1 rad in 2 s -> 0, 0, 0, 1.25, -0.9375, 0.1875
def quintic(q0, qf, T):
    d = qf - q0
    return np.array([q0, 0.0, 0.0, 10 * d / T**3, -15 * d / T**4, 6 * d / T**5])

# trapezoid(0, 1, 2, 0.5)(0.25) -> position 0.04, speed 0.33, acceleration 1.33
def trapezoid(q0, qf, T, ta):
    d = qf - q0
    vm = d / (T - ta)       # cruising speed
    a = vm / ta             # acceleration while speeding up

    def f(t):
        t = np.asarray(t, float)
        up, down = t < ta, t > T - ta
        acc = np.where(up, a, np.where(down, -a, 0.0))
        vel = np.where(up, a * t, np.where(down, a * (T - t), vm))
        pos = np.where(up, q0 + 0.5 * a * t**2, np.where(down, qf - 0.5 * a * (T - t) ** 2, q0 + vm * (t - ta / 2)))
        return pos, vel, acc

    return f

# a cubic starts at once with 1.5: checked every 0.002 s -> 750
def peak_jerk(acc, dt):
    return float(np.abs(np.diff(np.concatenate([[0.0], acc, [0.0]]))).max() / dt)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/09-motion-planning/01-trajectory-profiles -q
python3 phases/09-motion-planning/01-trajectory-profiles/code/main.py
```

## Use It

SciPy, a Python maths library, can build the same quintic, and the last test compares them.

Sources: Craig, *Introduction to Robotics*, 3rd ed., ch. 7.

## Ship It

`outputs/skill-trajectory-profile-check.md` checks a profile's end conditions and jerk before it reaches a joint.

## Exercises

1. The trapezoid now turns 2 rad in the same time. What are its cruising speed and acceleration?
2. The program ticks twice as fast, every 0.001 s. What are the trapezoid and quintic jerks?
3. In `code/main.py` change `T, dt = 2.0, 0.002` to `T, dt = 4.0, 0.002`. How does the quintic's peak acceleration change?

<details><summary>Answers</summary>

1. 1.33 rad/s and 2.67 rad/s^2, both doubled.
2. Trapezoid: 1.333 / 0.001 = 1333, doubled. Quintic: still 7.5, since it has no jump.
3. From 1.44 to 0.36, a quarter. Twice the time, a quarter of the acceleration.

Site mission: 59.6, about eight times as much, because the time is cubed: 2^3 = 8.

</details>
