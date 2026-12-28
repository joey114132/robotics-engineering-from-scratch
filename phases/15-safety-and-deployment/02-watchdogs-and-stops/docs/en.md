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

The arm swings at 2 rad/s, and the hard stop is 0.5 rad ahead when the program dies. The brakes take off 8 rad/s every second. How long may the watchdog wait?

```text
braking     2 x 2 / (2 x 8) = 0.25 rad
left over   0.5 - 0.25      = 0.25 rad
timeout     0.25 / 2        = 0.125 s
```

Try two timeouts:

```text
0.05 s   2 x 0.05 + 0.25 = 0.35   stops short
0.2 s    2 x 0.2  + 0.25 = 0.65   hits it
```

Do not go too short either. If messages come every 0.01 s and one is late, a tiny timeout stops the arm for nothing.

![Watchdog flow](../assets/diagram-watchdog-flow.png)

*Blue: the program and its heartbeat. Yellow: the arm. Purple: the watchdog. Green: the brake takes over.*

![Stop budget](../assets/diagram-stop-budget.png)

*Red: the program dies. Yellow: travel while waiting. Purple: travel while braking. Green: at rest before the stop.*

[![Two timeouts](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber lamp: the watchdog acts. Green waits 0.05 s and stops short. Blue waits 0.2 s and hits the black stop.*

![Cut vs ramp](../assets/fig-cut-vs-ramp.png)

*Orange: power cut, the arm coasts past the limit (black). Blue: a steady brake stops it in time.*

![Timeout budget](../assets/fig-timeout-budget.png)

*Blue: simulated travel. Dashed: the sum above. Black: the room. Orange: the longest safe timeout.*

<details><summary>The math (optional)</summary>

Braking from speed `v` at deceleration `a` takes `v / a` seconds at average speed `v / 2`, so `v^2 / (2a)` in all. The rule is `v T + v^2 / (2a) <= room`. Friction helps a little, so the simulated arm stops slightly sooner.

</details>

## Build It

```python
# timeout 0.05, last message at 0.49 s -> not tripped at 0.53 s, tripped at 0.55 s
class Watchdog:
    def __init__(self, timeout):
        self.timeout, self.last = timeout, 0.0

    def beat(self, t):                          # a heartbeat arrived
        self.last = t

    def tripped(self, t):
        return t - self.last > self.timeout

# speed 2, braking 8 -> 0.25 rad
def stop_distance(v, a):
    return v * v / (2.0 * a)

# room 0.5, speed 2, braking 8 -> 0.125 s
def max_timeout(room, v, a):
    t = (room - stop_distance(v, a)) / v
    if t <= 0:                                  # even with no waiting it cannot stop in time
        raise ValueError(f"braking alone needs {stop_distance(v, a):.3f} but only {room:.3f} is free")
    return t
```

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

1. Brakes 8 rad/s^2, room 0.5 rad, speed 1 rad/s. What is the longest timeout?
2. At 2 rad/s with a 0.1 s timeout, braking takes 0.25 rad. How much of the 0.5 rad is left?
3. In `code/main.py` change `v0=2.0, a=8.0` to `v0=2.0, a=4.0`, half the braking. Does `ramp` still stop in time?

<details><summary>Answers</summary>

1. Braking 1 / 16 = 0.0625, then (0.5 - 0.0625) / 1 = 0.44 s. Half the speed, 3.5 times the timeout.
2. 0.5 - 0.2 - 0.25 = 0.05 rad.
3. No, it prints `True`. Braking alone needs 4 / 8 = 0.5 rad, the whole room.

Site mission: no timeout works. It prints `braking alone needs 1.000 but only 0.500 is free`.

</details>
