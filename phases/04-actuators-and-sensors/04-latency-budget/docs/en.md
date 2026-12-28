# Latency Budget

> Learn why a controller that is smooth on the bench can buzz on the real robot, and how much delay it can take.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A robot arm pulls its hand toward a target using an angle measured a few milliseconds ago. By then the hand has moved on, so the pull arrives late and overshoots. Every stage from sensor to motor adds delay.

## Key Terms

- **Latency**: the delay between measuring something and the motor acting on it.
- **PD loop**: control code that pulls toward a target and brakes in proportion to speed.
- **Damping gain (`kd`)**: the brake force per unit of speed.
- **Delay margin**: the longest delay the loop can take before it starts to swing.

## The Problem

A joint is smooth on the bench. On the real robot, with the same settings, it buzzes. The only change is that commands now take a few milliseconds to reach the drive.

## The Concept

First add up the delays, in milliseconds:

```text
sensor 0.5 + filter 2 + bus 1     = 3.5
compute 0.5 + drive 1 + hold 0.5  = 2
total                               5.5 ms
```

Hold: each command stays for 1 ms, so on average it is 0.5 ms old.

![Delay budget](../assets/diagram-latency-budget.png)

*Yellow: the stages. Purple: the hold. Red: the total. The numbers are made up.*

Then ask how long the loop can wait. That is the room it has, as an angle, divided by how fast it reacts:

```text
gentle brake, kd = 2:
  0.827 / 54.4 = 0.0152 s = 15.2 ms
  15.2 - 5.5 = 9.7 ms to spare
hard brake, kd = 30:
  1.565 / 600 = 0.0026 s = 2.6 ms
  5.5 is too much: the arm swings
```

The hard brake has more room, but the loop reacts 11 times faster and uses it up sooner.

![Delay spends margin](../assets/diagram-delay-margin.png)

*Green: the room at the start. Red: what the delay takes, and no room left. Purple: what remains. Blue: the fix, a lower `kd`.*

[![Same delay, different kd](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Both have 5.5 ms of delay. Green, `kd` 2, settles on the amber target. Blue, `kd` 30, swings wider and wider.*

![Margin against kd](../assets/fig-latency-margin.png)

*Left, blue: how long the loop can wait. Dashed orange: 5.5 ms. Shaded: too weak or too strong a brake fails. Right: no delay (grey), 0.6 of the delay margin (blue), 1.5 times it (orange).*

<details><summary>The math (optional)</summary>

The speed of reaction is the crossover `wc`, which solves `J^2 wc^4 = kd^2 wc^2 + kp^2`. The room is the phase margin `PM = atan(kd*wc/kp)`. A delay `T` leaves the signal's size alone but cuts the room to `PM - wc*T`, so the delay margin is `PM / wc`. Here `J = 0.05` and `kp = 100`.

</details>

## Build It

```python
# total_latency({"sensor": 0.0005, "filter": 0.002}, 0.001) -> 0.003   the 0.0005 extra is half a hold
def total_latency(stages, period):
    return sum(stages.values()) + period / 2

# crossover(100, 2, 0.05) -> 54.4      how fast the loop reacts, in rad/s
def crossover(kp, kd, J):
    return np.sqrt((kd**2 + np.sqrt(kd**4 + 4 * J**2 * kp**2)) / (2 * J**2))

# phase_margin(100, 2, 0.05) -> 0.827  room left, in rad. A delay eats some of it
def phase_margin(kp, kd, J, delay=0.0):
    wc = crossover(kp, kd, J)
    return np.arctan(kd * wc / kp) - wc * delay

# delay_margin(100, 2, 0.05) -> 0.0152   (100, 30, 0.05) -> 0.0026     seconds
def delay_margin(kp, kd, J):
    return phase_margin(kp, kd, J) / crossover(kp, kd, J)

# kd_max(0.0055, 100, 0.05) -> 14.0    the strongest brake that still works with 5.5 ms
def kd_max(delay, kp, J):
    kds = np.geomspace(0.01, 1000, 20001)
    ok = [k for k in kds if delay_margin(kp, k, J) >= delay]
    return max(ok) if ok else None
```

`simulate()` runs the delayed loop.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/04-actuators-and-sensors/04-latency-budget -q
python3 phases/04-actuators-and-sensors/04-latency-budget/code/main.py
```

## Use It

Compare your delay margin with the one a control-design tool reports for the same loop.

## Ship It

`outputs/skill-latency-budget-check.md` sums a loop's delays and returns the largest safe `kd`.

## Exercises

1. The filter drops from 2 ms to 0.5 ms. What is the total, and does `kd` 30 work now?
2. A loop has 0.9 rad of room and reacts at 60 rad/s. How long can it wait?
3. This prints the largest safe `kd` for a delay of `0.0055` s. Change it to `0.004`.

```bash
(cd phases/04-actuators-and-sensors/04-latency-budget/code && python3 -c "from main import *; print(round(float(kd_max(0.0055, 100, 0.05)), 1))")
```

<details><summary>Answers</summary>

1. 4 ms. No, `kd` 30 can wait only 2.6 ms.
2. 0.9 / 60 = 0.015 s, 15 ms.
3. From 14.0 to 19.5. Less delay allows a stronger brake.

Site mission: 15.2, 15.3, 5.5 and 2.6 ms. `kd` = 4 leaves the most room, just ahead of 2. More braking then makes it worse.

</details>
