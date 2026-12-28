# Contact Models

> Learn why a gripped part slides out when the wrist tilts, and how to predict the angle.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Place an eraser on a textbook and slowly tilt the book. Gravity pulls the eraser downhill. Friction, the grip between the surfaces, pulls it back uphill.

Friction has a cap: at most `mu` times the force pressing the eraser into the book. The allowed pairs of pressing force and friction force form the friction cone. When the needed friction passes the cap, the eraser slides.

## Key Terms

- **Contact model**: the rule a simulator uses to compute the forces where two bodies touch.
- **Normal force**: the push of a surface straight out of itself, perpendicular to the surface.
- **Friction coefficient (`mu`)**: how grippy the surfaces are.
- **Friction cone**: the allowed combinations of normal force and sideways friction force at a contact.
- **Stick and slip**: two states of a contact; holding still, or sliding.
- **Penetration**: how far a simulated body sinks into a surface.

## The Problem

Picture a robot hand holding a part. Tilt the wrist a few degrees and the part slides out, though held flatter it would have stayed.

## The Concept

A 1 kg block sits on a ramp. Friction can hold at most 0.5 times the force that presses it on:

```text
              25 degrees    35 degrees
presses on    8.9 N         8.0 N
pulls down    4.1 N         5.6 N
limit x 0.5   4.4 N         4.0 N
              holds         slides
```

The shortcut is the tangent of the angle, pull divided by press: 0.47 and 0.70. Below 0.5 it holds. The switch is at 26.6 degrees.

[![Tilting plank](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: the plank, rising. Amber: the block. The pale plank marks 26.6 degrees; past it the block slides.*

![Stick or slip](../assets/diagram-stick-slip.png)

*Blue: the friction needed. Grey: is it within the limit? Green: stays. Red: slides.*

A simulator lets the block sink in a little, about 0.9 mm here. A stiff spring pushes it out; a sideways spring holds it, up to the limit.

![Penalty contact has two layers: spring force and friction cap](../assets/diagram-penalty-layers.png)

*Blue: sinks in. Purple: the push out. Red: the limit. Yellow: the sideways spring. Green: the friction.*

![Friction cone: sticking inside, sliding on its edge](../assets/fig-stick-slip.png)

*Left: grey is the allowed friction. Blue blocks stick inside, the orange one slides on the edge. Right: sliding starts at 0.5.*

<details><summary>The math (optional)</summary>

On a ramp `fn = m g cos(theta)` and the friction needed is `m g sin(theta)`, so the block holds while `tan(theta) <= mu`. Beyond that it speeds up by `g (sin(theta) - mu cos(theta))`, 1.6 m/s^2 at 35 degrees. The mass cancels.

</details>

## Build It

```python
# mu 0.5 -> 0.464 rad, which is 26.6 degrees
def critical_angle(mu: float) -> float:
    return float(np.arctan(mu))

# 25 degrees, mu 0.5 -> stays, fn 8.9 N, friction -4.1 N. 35 degrees -> 3.2 m/s after 2 s
def simulate(theta: float, mu: float, T: float = 2.0) -> dict:
    s = v = n = nv = anchor = 0.0                                 # s down the slope, n above it
    out = {k: np.zeros(int(T / DT)) for k in ("t", "s", "v", "fn", "ft")}
    for i in range(out["t"].size):
        pen = max(-n, 0.0)                                        # how deep the block sinks
        fn = max(K * pen - C * nv, 0.0) if pen > 0 else 0.0       # stiff spring pushes it out
        ft = 0.0
        if pen > 0:
            ft = -KT * (s - anchor) - CT * v                      # sideways spring holds it
            cap = mu * fn
            if abs(ft) > cap:                                     # too much: it slips
                ft = np.sign(ft) * cap
                anchor = s + ft / KT
        else:
            anchor = s
        v += (G * np.sin(theta) + ft / M) * DT
        nv += (-G * np.cos(theta) + fn / M) * DT
        s, n = s + v * DT, n + nv * DT
        for k, x in zip(out, (i * DT, s, v, fn, ft)):
            out[k][i] = x
    return out
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/01-contact-models -q
python3 phases/11-contact-and-manipulation/01-contact-models/code/main.py
```

## Use It

MuJoCo, a physics simulator, uses a different soft-contact solver. Build the same block there and compare sliding angles.

Sources: MuJoCo documentation, Computation chapter (opened 2026-11-09).

## Ship It

`outputs/skill-contact-model-check.md` checks a contact setup for a stick/slip surprise before you blame the robot's control code.

## Exercises

1. The block weighs twice as much. Does it now slide at 25 degrees?
2. The surface has `mu` = 0.3. The tangent of 20 degrees is 0.36. Does the block hold?
3. In `code/main.py` change `(15, 25, 28, 35)` to `(26, 27)`. What happens at each angle?

<details><summary>Answers</summary>

1. No. Press, pull and limit all double: 8.3 N is still below 8.9 N.
2. No, 0.36 is more than 0.3. It slides.
3. 26 is stuck, 27 slides at 0.17 m/s after 2 s. The switch, 26.6, lies between them.

Site mission: 25, 28 and 35 slide, 15 holds. The switch is now at 16.7 degrees.

</details>
