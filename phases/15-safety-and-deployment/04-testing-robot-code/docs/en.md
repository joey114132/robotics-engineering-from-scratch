# Testing Robot Code

> Learn how to test robot code without waiting for real time and without risking a real robot.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Testing a timer app does not mean waiting for the alarm: you jump its pretend clock ahead. A robot test does the same with a fake clock.

## Key Terms

- **Fake clock**: a clock the test moves forward by hand.
- **Mock joint**: a pretend arm that refuses a bad push (torque): one over its limit, or not a real number (NaN).
- **Unit test**: moves the fake clock and checks one simple rule.
- **Replay test**: feeds a recording back in and compares the output with the trusted recording.
- **Property test**: throws many random inputs at one rule.
- **Golden trace**: a trusted recording from a healthy run.

## The Problem

You change a robot controller (the program steering the arm) and want to know if it still works. Trying it on a real arm takes time and risks damage.

## The Concept

A bug flips the controller's sign. Three tests look at it.

The unit test moves the target to 1.0 rad, jumps the fake clock 0.3 s ahead and asks: is the arm within 0.7 of it?

```text
              angle    off by   verdict
healthy        0.81     0.19    PASS
wrong sign    -0.90     1.90    FAIL
```

The replay test feeds in a recording. Its first line says: angle 0, target 1.0, push 10.

```text
healthy       40 x 1.0 = 40, cut to  10   same
wrong sign                          -10   FAIL
```

The property test throws in nonsense such as NaN and only asks for a safe push. Both controllers pass, so it cannot see the sign. You want all three.

![Test kinds](../assets/diagram-test-kinds.png)

*Purple: the three tests. Red: the bugs each one catches.*

![Fake clock](../assets/diagram-fake-clock.png)

*Blue: the test. Green: the fake clock it moves. Purple: the controller. Yellow: the pretend arm. Grey: the real clock, used only on the robot.*

![Wrong-way bug](../assets/fig-sign-bug.png)

*Blue: healthy. Orange: wrong sign. Left: at 0.3 s (black line) orange is far off. Right: the push is the mirror of the recording.*

[![Same recording, two controllers; the wrong-sign one pushes away](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Both arms replay one motion; the blue (wrong sign) push always opposes green's. Amber: target.*

![Property torque](../assets/fig-property-torque.png)

*Blue: the pushes for 3000 random inputs. None passes the limit (orange). The bar at 0: long gaps, no push.*

<details><summary>The math (optional)</summary>

The push is `clip(kp * (q_ref - q) - kd * dq, -10, 10)` with `kp` 40. A flipped sign turns every recorded torque `tau` into `-tau`, so the replay test fails at the first sample.

</details>

## Build It

```python
# now() -> 0.0, after advance(0.3) -> 0.3, with no waiting
class FakeClock:
    def __init__(self):
        self.t = 0.0

    def now(self):
        return self.t

    def advance(self, dt):
        self.t += dt

# first update, angle 0, target 1 -> 10.0 (wrong sign: -10.0). Angle NaN -> 0.0
def update(self, q_meas, q_ref):
    now, last_t, last_q = self.clock.now(), self.last_t, self.last_q
    self.stale = not (np.isfinite(q_meas) and np.isfinite(q_ref)) or (last_t is not None and now - last_t > self.timeout)
    if np.isfinite(q_meas):
        self.last_t, self.last_q = now, q_meas
    if self.stale:                                          # broken input or a long gap: no push
        return 0.0
    dq = (q_meas - last_q) / (now - last_t) if last_t is not None and now > last_t else 0.0   # speed
    tau = self.kp * (q_ref - q_meas) - self.kd * dq
    return self.polarity * float(np.clip(tau, -self.tau_max, self.tau_max))   # polarity -1 is the bug
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/15-safety-and-deployment/04-testing-robot-code -q
python3 phases/15-safety-and-deployment/04-testing-robot-code/code/main.py
```

## Use It

In a ROS 2 node, pass the clock in the same way. Replay real recordings of a good run through new code.

## Ship It

`outputs/skill-robot-test-plan.md` turns a controller into unit, replay and property tests.

## Exercises

1. Push = 40 x error. The arm rests at 0.9 rad, the target is 1.0. What push does each controller give?
2. A test runs 300 updates, 10 ms apart. How much robot time, and how long do you wait?
3. In `code/main.py` change `q_ref=1.0, T=0.3)` to `q_ref=1.0, T=0.05)`. What happens to the healthy controller?

<details><summary>Answers</summary>

1. 40 x 0.1 = 4, and -4 with the wrong sign.
2. 3 s of robot time. The clock is fake, so almost no waiting.
3. Its unit test says FAIL. After 0.05 s even a good arm has barely moved: the test looks too early.

Site mission: only the replay test fails. The arm still settles, but the pushes no longer match the recording.

</details>
