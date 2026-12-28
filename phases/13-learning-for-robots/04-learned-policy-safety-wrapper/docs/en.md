# A Safety Wrapper for Learned Policies

> Learn how to put a simple, checkable guard between a learned model and a motor.

**Type:** Build   **Prerequisites:** 13/02 Behaviour Cloning Pitfalls   **Time:** ~15 minutes

## In Plain Words

A toy car takes speed commands from a learned policy (a model trained on examples) that sometimes shouts nonsense. A safety wrapper before the motor keeps the command small and slow to change.

If the camera frame is old, the wrapper repeats the last command, then eases the car to a stop.

## Key Terms

- **Safety wrapper**: a fixed layer between a policy and the motor that limits every command.
- **Tick**: one control step, one round of look, decide, command.
- **Clip**: cut a value so it stays inside a range.
- **Rate limit**: a cap on how much a command may change in one tick.
- **Fallback**: the safe command used when the picture is too old or the output is NaN. Here it is a stop.
- **Fuzzing**: throwing many random inputs at code to see if it breaks.

## The Problem

A learned model drives a toy car. Now and then it outputs nonsense such as NaN (not a number) or a huge speed, or the camera freezes and it acts on an old picture. That command reaches the motor at full speed.

## The Concept

At tick 20 the policy, until then steering home, shouts 8.0 the wrong way. The wrapper does two sums:

```text
last command                  -0.48
policy shouts                  8.0
clip to between -1 and 1       1.0
at most 0.2 from the last     -0.28
```

The shouting lasts 8 ticks of 0.05 s. Without a wrapper that throws the car 8.0 x 8 x 0.05 = 3.2 m back. With it, 0.16 m then.

The wrapper is plain code: same input, same output, so you can test it.

![Wrapper pipeline](../assets/diagram-wrapper-pipeline.png)

*Follow the numbers. Yellow: the picture. Purple: the wrapper's checks. Red: the policy. Green: the safe command.*

![Wrapper ladder: run, hold last command, then ramp to stop](../assets/diagram-wrapper-ladder.png)

*Green: fresh picture, use the policy. Yellow: a little late, repeat the last command. Red: too late, slow to a stop.*

![Reversed command burst with and without the wrapper](../assets/fig-wrapper-containment.png)

*Orange: without the wrapper. Blue: with it. Top: commands, limits in grey. Bottom: position. Right: how often each rule stepped in.*

[![Cars with arrows](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber arrow: the command the motor gets. Blue gets it raw and lands in the red zone. Green is wrapped.*

<details><summary>The math (optional)</summary>

With limits `lo`, `hi` and step `s`, the output is `clip(clip(raw, lo, hi), last - s, last + s)`. If the last output was within the limits, so is the new one, whatever `raw` is.

</details>

## Build It

```python
# last command -0.48, policy says 8.0 -> returns -0.28 and logs "clip"
def act(self, t, obs, stamp, policy):
    raw, kind = None, None
    if obs is not None and t - stamp <= self.max_age:           # fresh picture: ask the policy
        self.last_good = t
        raw = policy(obs)
        if not np.isfinite(raw):                                # NaN or infinity
            target, kind = self.fallback, "nonfinite"
        else:
            target = float(np.clip(raw, self.lo, self.hi))      # 8.0 -> 1.0
            kind = "clip" if target != raw else None
    elif t - self.last_good > self.deadline:                    # no picture for more than 10 ticks
        target, kind = self.fallback, "fallback"
    else:
        target, kind = self.last_out, "hold"                    # a short gap: repeat the last command
    out = float(np.clip(target, self.last_out - self.max_step, self.last_out + self.max_step))   # 1.0 -> -0.28
    if out != target and kind is None:
        kind = "rate"
    if kind:
        self.log.append(dict(t=t, kind=kind, raw=raw, out=out))
    self.last_out = out
    return out
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/04-learned-policy-safety-wrapper -q
python3 phases/13-learning-for-robots/04-learned-policy-safety-wrapper/code/main.py
```

## Use It

Real controllers include limiters, such as `joint_limits` in ROS 2 (the robot software framework).

Sources: ROS Index, `joint_limits` (index.ros.org/p/joint_limits), opened 2026-11-09.

## Ship It

`outputs/skill-policy-safety-wrapper.md` reviews a policy-to-motor layer.

## Exercises

1. Limits: -1 to 1, change 0.2. Last command 0.5, the policy says -3. What goes out?
2. The fallback takes 0.2 off per tick. From a command of 1.0, how many ticks until 0?
3. In `code/main.py` change `deadline=10)` to `deadline=5)`. The camera is gone for 15 ticks. How do the `hold` and `fallback` counts change?

<details><summary>Answers</summary>

1. Clip gives -1, but only 0.2 of change is allowed: 0.3.
2. 1.0 / 0.2 = 5.
3. From 10 and 5 to 5 and 10. It gives up on the old command sooner.

Site mission: up, from 9 to 11. `clip` rises too, from 20 to 28. A tighter limit steps in more often.

</details>
