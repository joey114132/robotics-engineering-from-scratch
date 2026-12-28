# Failure Modes

> Learn the ways a robot joint can fail quietly, and how to spot each one early.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A bench arm moves toward its target when its sensor freezes. The frozen reading keeps saying the arm is fast, so the controller (the program that drives the motor) keeps braking, and the brake pushes the arm back into the hard stop. The controller never broke. It obeyed a bad reading.

## Key Terms

- **Fault injection**: deliberately breaking a sensor, command or timing to see what happens.
- **PD controller**: a program that pulls a joint toward its target like a spring and brakes it by its speed.
- **Hard stop**: a block that ends the joint's travel.
- **Torque**: the twisting push a motor gives a joint.
- **Saturation**: a command cut off at the motor's maximum, so the motor cannot push as hard as asked.
- **Monitor**: a cheap check on signals the controller can see that raises an alarm.

## The Problem

A robot arm that worked well all week suddenly slams into its hard stop, and the log shows no error.

## The Concept

The controller pushes by one rule: 40 times the distance to the target, minus 4 times the speed. The target is 1 rad. At 0.3 s the sensor freezes at angle 0.795 and speed 3.71:

```text
pull    40 x (1 - 0.795) =  8.2
brake    4 x 3.71        = 14.8
push     8.2 - 14.8      = -6.6 Nm
```

The arm soon slows down, but the reading does not. So the push stays at -6.6 and drives the arm backward into its hard stop.

A robot arm can hurt people and itself, so learn how it fails before you decide what to guard. We break this one five ways and time a cheap alarm:

```text
fault        what breaks                  hits stop   alarm    ends off by
wrong sign   the push points backwards    0.46 s      0.21 s   3.00 rad
stuck        the reading freezes          1.30 s      0.35 s   3.00 rad
dropout      the reading briefly vanishes 0.51 s      0.30 s   0.00 rad
delay        the reading arrives late     never       0.30 s   0.45 rad
weak motor   the push is capped low       never       2.00 s   0.19 rad
```

![Fault points](../assets/diagram-fault-points.png)

*Red: where each fault enters. Purple: controller. Grey: motor and sensor. Yellow: joint.*

[![Wrong sign](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: the target. Blue has the wrong sign and runs to the black stop. The red lamp warns first. Green is healthy.*

![Fault responses](../assets/fig-fault-responses.png)

*Orange: with the fault. Blue first panel: no fault. Dashed: healthy. Blue upright line: the alarm. Black: the stops.*

![Damage and warning](../assets/fig-fault-ranking.png)

*Orange: the error left at the end. Blue: the alarm. Grey: the arm reaches its stop. Blue is always first.*

![Which cheap check catches which sensor fault](../assets/diagram-fault-checks.png)

*Purple: four cheap checks. Red: the faults they catch.*

<details><summary>The math (optional)</summary>

The joint follows `J qdd = tau - b qd`, with torque cut at 10 Nm and stops at 2 and -2 rad. With a wrong sign the spring pushes away from the target, so the error feeds itself.

</details>

## Build It

```python
# in simulate(): a stuck sensor repeats its last angle and speed for ever
if fault == "stuck" and on:
    held = held or (q, qd)
    qm, qdm = held                  # frozen at (0.795, 3.71) -> push -6.6 Nm

# a run that ends 3 rad off at the stop -> peak 2.0, final_err 3.0, hit True
def metrics(run, q_ref=P["q_ref"], q_lim=P["q_lim"]):
    hit = np.nonzero(np.abs(run[:, 1]) >= q_lim)[0]
    return dict(peak=float(np.abs(run[:, 1]).max()), final_err=float(abs(run[-1, 1] - q_ref)),
                hit=bool(len(hit)), t_limit=float(run[hit[0], 0]) if len(hit) else None)

# simulate("stuck") -> 0.35 s, simulate("none") -> None (no alarm)
def alarm_time(run, q_ref=P["q_ref"], dt=1e-3):
    t, tau, r = run[:, 0], run[:, 3], run[:, 4]                     # time, push, sensor reading
    e, w, g = np.abs(q_ref - r), int(0.05 / dt), int(0.1 / dt)
    for i in range(g, len(t)):
        frozen = np.ptp(r[i - w:i + 1]) == 0 and abs(tau[i]) > 0.5  # reading flat while pushing
        jump = abs(r[i] - r[i - 1]) > 0.3                           # reading leaps in one tick
        growing = e[i] - e[i - g] > 0.3                             # much worse than 100 ms ago
        late = t[i] >= 2.0 and e[i] > 0.1                           # not there after 2 s
        if frozen or jump or growing or late:
            return float(t[i])
    return None
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/15-safety-and-deployment/01-failure-modes -q
python3 phases/15-safety-and-deployment/01-failure-modes/code/main.py
```

## Use It

The same injection works in a MuJoCo joint or a ROS 2 node.

## Ship It

`outputs/skill-fault-injection-review.md` lists the five faults and questions for each monitor.

## Exercises

1. Push = 40 x gap - 4 x speed (limit 10). The gap freezes at 0.5, the speed at 2: what push?
2. The alarm comes at 0.21 s, the stop at 0.46 s. How much warning?
3. In `code/main.py` change `ranked()` to `ranked(t_fault=2.0)`, so sensors freeze after the arm has settled. What happens to `stuck`?

<details><summary>Answers</summary>

1. 40 x 0.5 - 4 x 2 = 12 Nm, cut to the motor's 10.
2. 0.25 s.
3. It drops to rank 4 and ends 0.009 rad off. The frozen reading was already right.

Site mission: rank 3, up from 4. With 0.3 s of delay the arm hits the stop and ends 2.577 rad off.

</details>
