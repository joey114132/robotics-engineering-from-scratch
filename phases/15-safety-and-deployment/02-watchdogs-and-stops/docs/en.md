# Watchdogs and Stops

> Learn how to make a robot stop safely when its control program crashes.

**Type:** Build   **Prerequisites:** 15/01 Failure Modes   **Time:** ~15 minutes

## In Plain Words

A watchdog listens for a regular "still here" message from the program steering a bench arm. If the messages stop for too long, it orders a stop. That wait is the timeout.

The arm keeps moving during that timeout, and braking needs distance too. Cutting power is not braking. Like a bike when you stop pedalling, the arm keeps coasting.

## Key Terms

- **Watchdog**: a monitor that orders a stop when expected messages stop arriving.
- **Heartbeat**: a regular "still here" message from the program that commands the joint.
- **Timeout `T`**: how long silence is tolerated before the watchdog acts.
- **Deceleration `a`**: how fast the speed drops while braking.
- **Hard stop**: a block that ends the joint's travel.
- **Timing jitter**: how much message arrival times wobble.

## The Problem

Your control program crashes while the arm is moving, and the arm keeps its last speed. The watchdog notices, but stopping takes time and distance, so the arm may reach its hard stop first.

## The Concept

The arm keeps moving during the timeout, then needs more distance to brake. Both together must fit in the room left before the hard stop. Braking takes `v x v / (2a)`: at 2 rad/s with `a = 8` that is 0.25 rad. With 0.5 rad of room, 0.25 rad is left: at most 0.125 s of timeout. A long timeout is dangerous, and a very short one stops the arm for no reason.

![Watchdog flow](../assets/diagram-watchdog-flow.png)

*A quiet heartbeat past the timeout triggers a stop.*

![Stop budget](../assets/diagram-stop-budget.png)

*Distance during the timeout plus braking distance must fit in the room left.*

[![Two timeouts](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green trips quickly and stops short. Blue waits too long and hits the stop.*

![Cut vs ramp](../assets/fig-cut-vs-ramp.png)

*Switching the motor off lets the joint coast through the limit. A steady brake stops it short.*

![Timeout budget](../assets/fig-timeout-budget.png)

*A longer timeout means the arm ends further past the limit, growing evenly.*

<details><summary>The math (optional)</summary>

Braking at constant deceleration `a` from speed `v` covers `v^2 / (2a)`. The timeout must satisfy `v T + v^2 / (2a) <= room`, so `max_timeout = (room - v^2/(2a)) / v`. Example: the joint is at 1.0 rad moving at 2 rad/s and the stop is at 1.5 rad, so the room is 0.5 rad. Braking at 8 rad/s^2 needs 2^2 / (2 * 8) = 0.25 rad, leaving 0.25 rad for the timeout: T <= 0.25 / 2 = 0.125 s. A 0.05 s timeout stops at 1.30 rad in simulation. A 0.2 s timeout travels 0.4 rad first and hits the stop. Each 10 ms of timeout adds 0.02 rad. A timeout must also exceed the heartbeat period plus jitter, or one late message stops the joint.

</details>

## Build It

`stop_distance` gives the braking distance and `max_timeout` the longest timeout that still fits the room left.

```python
def stop_distance(v, a):
    return v * v / (2.0 * a)

def max_timeout(room, v, a):
    t = (room - stop_distance(v, a)) / v
    if t <= 0:
        raise ValueError(f"braking alone needs {stop_distance(v, a):.3f} but only {room:.3f} is free")
    return t
```

`simulate()` kills the command program at 0.5 s, then either switches the motor off (`"cut"`) or brakes steadily (`"ramp"`).

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/15-safety-and-deployment/02-watchdogs-and-stops -q
python3 phases/15-safety-and-deployment/02-watchdogs-and-stops/code/main.py
```

## Use It

Put a real drive's documented brake values into `max_timeout`.

## Ship It

`outputs/skill-watchdog-budget.md` checks a timeout against the stopping budget and heartbeat period.

## Exercises

1. Double the speed. Does the same room still work?
2. Lower the braking until `max_timeout` raises an error. What does that mean?
3. Add heartbeat jitter. What timeout avoids false stops?
