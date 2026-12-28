# A Learned Policy with a Safety Wrapper

> Put a plain safety layer around a learned model and limit how hard it can push a robot arm.

**Type:** Build   **Prerequisites:** none   **Time:** ~30 minutes

## In Plain Words

A learned policy picks an arm's push from what a camera sees. If the camera freezes, the arm acts on the last picture and pushes past its safe limit.

A wrapper is plain code between the policy and the motor. It notices an old picture and eases the push to zero. It also clips any huge push.

## Key Terms

- **Learned policy**: a trained model that turns what the robot sees into an action.
- **Safety wrapper**: plain code between the policy and the motor. It limits every command, turns a not-a-number output into zero and counts each fix.
- **Clip**: cut a value so it stays inside a range.
- **Rate limit**: a cap on how much a command may change per step.
- **Stale observation**: a camera picture older than the wrapper allows.

## The Problem

A trained model picks how hard an arm pushes. It passes every test, then one wild output or lost camera frame sends the arm into its limit. 

## The Concept

One wild output, two rules:

```text
the model asks for              39.9 Nm
never more than 3                3.0 Nm
last push 0.31, change <= 0.5    0.81 Nm
```

The arm hardly notices. A third rule is for a frozen camera: if its picture is over 3 steps old, ask for zero. The change rule eases it in:

```text
3.0  2.5  2.0  1.5  1.0  0.5  0.0
```

The model averages the pushes of the five most similar demonstrations. Nobody knows what it says next. The wrapper's rules you can test.

But they limit the push, not the place. A model that keeps asking for 3 Nm still drives the arm past its limit.

![Policy system](../assets/diagram-policy-system.png)

*Blue: demonstrations. Purple: the model. Green: the wrapper. Yellow: arm and camera.*

![Two faults](../assets/diagram-policy-broken.png)

*Red: the faults. Green: what the wrapper makes of them.*

[![Two arms](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Red arrow: the push. Red bar: the limit. Blue, without a wrapper, passes the bar. Green has one.*

![Wrapper barely changes a clean cloned-policy run](../assets/fig-policy-result.png)

*A clean run. Dashed: the expert. Blue: the model. Dotted orange: with the wrapper, almost the same.*

![Wrapper keeps the joint under its limit after faults](../assets/fig-policy-faults.png)

*Orange: no wrapper. Blue: with it. Dashed: the limit, 1.3 rad. Grey: when the fault happens.*

<details><summary>The math (optional)</summary>

A step is 0.02 s. The output is `u + clip(clip(raw, -3, 3) - u, -0.5, 0.5)`, where `u` is the last push. Drag stops the arm once the push is zero. An arm under gravity would need its holding push instead.

</details>

## Build It

```python
# the model: average the pushes of the 5 closest demonstrations
def fit(X, Y, k=5):
    def policy(obs):
        d = ((X - obs) ** 2).sum(1)
        return float(Y[np.argpartition(d, k)[:k]].mean())
    return policy

# the wrapper, last push 0.31: (39.9, age 0) -> 0.81. Last push 3.0: (3.0, age 4) -> 2.5
def __call__(self, raw, age):
    if age > self.max_age or not np.isfinite(raw):                # old picture or NaN: ask for zero
        raw, self.n["hold"] = 0.0, self.n["hold"] + 1
    c = float(np.clip(raw, -self.umax, self.umax))                # never harder than 3
    r = self.u + float(np.clip(c - self.u, -self.du, self.du))    # never change by more than 0.5
    self.n["clip"] += c != raw
    self.n["rate"] += r != c
    self.u = r
    return r
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/16-capstones/03-learned-policy-with-safety-wrapper -q
python3 phases/16-capstones/03-learned-policy-with-safety-wrapper/code/main.py
```

## Use It

ros2_control, a ROS 2 package for driving robot hardware, also limits joint commands.

Sources: [ros2_control joint limiting](https://control.ros.org/rolling/doc/ros2_control/hardware_interface/doc/joint_limiting.html), 2026-11-09.

## Ship It

`outputs/skill-policy-wrapper-audit.md` checks range, rate and staleness.

## Exercises

1. The push may change by 0.5 a step. It was 0.81, the model asks for 3. What goes out?
2. The push is 2 Nm when the picture gets too old. How many steps until zero?
3. In `code/main.py` change `umax=UMAX` to `umax=1.0`. What does the `clip` count in the clean run tell you?

<details><summary>Answers</summary>

1. 0.81 + 0.5 = 1.31 Nm.
2. 2 / 0.5 = 4.
3. It jumps from 0 to 53. The wrapper now steps in on a healthy run, so this limit is too tight.

Site mission: `hold` is 0 and peak q is 1.55, worse than 1.47 without a wrapper. The arm trusts the old picture, and the change rule makes it slow to stop pushing.

</details>
