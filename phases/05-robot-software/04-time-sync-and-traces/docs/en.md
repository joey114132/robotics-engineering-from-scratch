# Time Sync and Traces

> Learn how to line up two clocks, and how a step-by-step log shows where a run first went wrong.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A car has an IMU (a motion sensor) and a camera on separate computers. Software that merges their readings trusts each time stamp, so a clock running ahead puts events in the wrong order.

## Key Terms

- **Time stamp**: the time written on a reading by the clock of the computer that took it.
- **Clock offset**: how far one computer's clock runs ahead of another's.
- **Round trip**: the time a request takes to go out plus its reply to come back.
- **Sensor fusion**: merging readings from several sensors into one estimate.
- **Trace**: a log with one record per step, holding the state before and after.
- **Intent**: what a step is supposed to achieve.

## The Problem

A car's tracked position jumps, yet every sensor reading is correct: the two computers' clocks disagree. And a failed run is hard to trace unless each step logged its state.

## The Concept

I ask the other computer for its time. Its clock is 50 ms ahead, and each trip takes 20 ms:

```text
I ask        my clock:   t0 = 0
it hears me  its clock:  t1 = 20 + 50 = 70
it answers   its clock:  t2 = 70
I hear it    my clock:   t3 = 40

out:   t1 - t0 = 70    50 plus the trip
back:  t2 - t3 = 30    50 minus the trip
offset = (70 + 30) / 2 = 50 ms
```

The trips cancel only if they take equally long. With 30 out and 10 back I get (80 + 40) / 2 = 60, 10 too much. So ask several times and trust the shortest round trip.

![Four timestamps](../assets/diagram-offset-exchange.png)

*Blue: my clock. Yellow: its clock. Purple: the result.*

![Offset estimate and order errors](../assets/fig-time-sync.png)

*Left: the error of one try (orange) and of the best of 8 (blue). Right: two sensors take turns 10 ms apart. Past 10 ms of offset their readings swap order (orange); corrected ones don't (blue).*

A trace answers the other question: where did a run go wrong first? Each step should bring the hand to its number:

```text
step 1:  before 0, after 1   ok
step 2:  before 1, after 1   no motion, stop
step 3:  before 1, after 3   not checked
```

Faults: `not_executed`, `no_motion`, `wrong_motion`.

![Trace reader](../assets/diagram-trace-reader.png)

*Blue: the plan. Yellow: the trace. Purple: the reader. Red: the first step that disagrees.*

[![Arm skips target two](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: targets. The reader turns the first green and the second, which the arm missed, red. Then it stops.*

<details><summary>The math (optional)</summary>

The offset is `((t1 - t0) + (t2 - t3)) / 2`. Unequal trips leave half their difference as error, at most half the round trip `(t3 - t0) - (t2 - t1)`. That is why the shortest one is the safest.

</details>

## Build It

```python
# exchange(50, 20, 20) -> (0, 70, 70, 40)      its clock is 50 ahead, each trip takes 20
def exchange(offset, d_fwd, d_back, t0=0.0, proc=0.0):
    t1 = t0 + d_fwd + offset                   # it gets the question, on its clock
    t2 = t1 + proc                             # it answers
    t3 = t0 + d_fwd + proc + d_back            # I get the answer, on my clock
    return t0, t1, t2, t3

# estimate(0, 70, 70, 40) -> (50, 40)          50 ahead, round trip 40
def estimate(t0, t1, t2, t3):
    return ((t1 - t0) + (t2 - t3)) / 2, (t3 - t0) - (t2 - t1)

# several tries -> the offset from the shortest round trip
def best_offset(samples):
    return min((estimate(*s) for s in samples), key=lambda od: od[1])[0]

# the trace in the lesson -> {"step": 2, "kind": "no_motion"}, a good run -> None
def first_mismatch(intents, lines, tol=1e-3, eps=1e-6):
    recs = {r["step"]: r for r in map(json.loads, lines)}
    for it in intents:
        r = recs.get(it["step"])
        if r is None:                          # no line for this step
            return {"step": it["step"], "kind": "not_executed"}
        moved = np.linalg.norm(np.subtract(r["post"], r["pre"])) > eps
        if not moved and np.linalg.norm(np.subtract(it["target"], r["pre"])) > tol:
            return {"step": it["step"], "kind": "no_motion"}
        if np.linalg.norm(np.subtract(r["post"], it["target"])) > tol:
            return {"step": it["step"], "kind": "wrong_motion"}
    return None
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/04-time-sync-and-traces -q
python3 phases/05-robot-software/04-time-sync-and-traces/code/main.py
```

## Use It

`estimate()` follows the standard clock-sync formulas (NTP).

Sources: RFC 5905 (https://datatracker.ietf.org/doc/html/rfc5905) and ROS 2 design article "Clock and Time" (https://design.ros2.org/articles/clock_and_time.html), both read 2026-11-09.

## Ship It

`outputs/skill-trace-first-mismatch.md` names a trace's first failing step.

## Exercises

1. `t0` = 0, `t1` = 20, `t2` = 20 and `t3` = 30 ms. How far ahead is the other clock?
2. A question takes 26 ms to go out and 14 ms to come back. How wrong is the offset?
3. On the last line of `code/main.py` change `0.03` to `0.009`, then to `0.011`. How many readings are out of order?

<details><summary>Answers</summary>

1. (20 - 10) / 2 = 5 ms.
2. (26 - 14) / 2 = 6 ms.
3. 0, then 98 of 100. The sensors are 0.01 s apart, so a smaller offset can't swap them.

Site mission: 0.123, exactly the true offset (Python prints 0.12299999999999998). With 0.03 and 0.01 it was 0.133.

</details>
