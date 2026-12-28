# Walking by Foot Placement

> Learn how a walking robot controls its speed just by choosing where each foot lands.

**Type:** Build   **Prerequisites:** 10/01 Inverted Pendulum and ZMP   **Time:** ~15 minutes

## In Plain Words

You control walking speed with where each foot lands. Put a foot well ahead and your body stays behind it. The leg pushes you back, so you slow down. Put a foot too close and your body passes over it. The leg pushes you forward, so you speed up.

## Key Terms

- **Foot placement**: choosing where the next foot lands in order to control speed.
- **Stance**: the time one foot stays on the ground.
- **Touchdown**: the moment a swinging foot lands.
- **Deadbeat**: a rule that hits the target speed in one step and stays there.
- **Time constant (`Tc`)**: how quickly the body tips over, the same number as in 10/01.

## The Problem

Picture a walking robot told to walk at a steady speed with a plausible fixed step. It speeds up every step until its body is far ahead of its feet. The steps were a little short.

## The Concept

Our walker stands 0.4 s on each foot. For its height, the tipping rule of 10/01 gives a simple sum:

```text
speed at the end = 2.0 x speed now
                 - 5.7 x (foot ahead of body)
```

It walks at 0.6 m/s. Try three places for the foot, two steps each:

```text
foot ahead  after 1 step         after 2
0.105 m     1.2 - 0.60 = 0.60    0.60
0.08 m      1.2 - 0.456 = 0.744  1.03
0.13 m      1.2 - 0.74 = 0.46    0.18
```

Too close, and it speeds up more at every step. Too far, and it slows, then falls back. So the robot measures itself at every step and works out the next foot.

![Foot placement loop: read, solve, step, roll over](../assets/diagram-foot-placement-loop.png)

*Blue: read position and speed. Purple: find the foot. Yellow: land there. Green: roll over it.*

[![Two walkers](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green: the right steps. Blue: steps 1.5 times too long. Amber: where the feet land.*

![Speed grows with short steps and swings with long steps](../assets/diagram-step-length-outcomes.png)

*Red: too short, it runs away. Green: right. Yellow: too long, it swings and turns back.*

![Speed over steps](../assets/fig-com-over-steps.png)

*Blue: the right steps. Orange: 40% too short. Squares: the feet. Dashes: the target.*

<details><summary>The math (optional)</summary>

With the body `u` ahead of the foot, the speed after `T` is `(u / Tc) sinh(T / Tc) + v cosh(T / Tc)`. Here `cosh` is 2.0 and `sinh / Tc` is 5.7. Set the result to the target, solve for `u`, and the foot goes to `x - u`.

</details>

## Build It

```python
# body at 0, speed 0.6, target 0.6 -> foot 0.105 m ahead
def next_foot(x, v, v_target, T, h):
    tc = time_constant(h)
    u = (v_target - v * np.cosh(T / tc)) * tc / np.sinh(T / tc)     # how far the body is ahead of the foot
    return x - u

# x0=-0.05, v0=0.3, target 0.6: speeds 0.31, 0.60, 0.60, 0.60 (the first foot was already down)
def walk(n_steps, T, h, v_target, step_scale=1.0, x0=0.0, v0=0.0, p0=0.0, samples=20):
    foot, x, v = p0, x0, v0
    feet, t_all, x_all, v_end, x_end = [p0], [], [], [], []
    for k in range(n_steps):
        for t in np.linspace(0, T, samples, endpoint=False):        # points for the picture
            t_all.append(k * T + t)
            x_all.append(lipm_state(x, v, foot, t, h)[0])
        x, v = lipm_state(x, v, foot, T, h)                         # the body at the end of the step
        v_end.append(v)
        x_end.append(x)
        foot = foot + step_scale * (next_foot(x, v, v_target, T, h) - foot)
        feet.append(foot)
    return dict(t=np.array(t_all), x=np.array(x_all), feet=np.array(feet), v_end=np.array(v_end), x_end=np.array(x_end))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/10-legged-and-aerial/02-walking-by-foot-placement -q
python3 phases/10-legged-and-aerial/02-walking-by-foot-placement/code/main.py
```

## Use It

The last test checks the first step against a ready-made SciPy solver.

## Ship It

`outputs/skill-foot-placement-check.md` reviews a foot-placement rule for deadbeat consistency and reach limits.

## Exercises

1. Speed at the end = 2.0 x speed now - 5.7 x (foot ahead). The walker goes 0.3 m/s and wants 0.6. Where does the foot go?
2. Same rule: it goes 0.5 m/s and wants to keep that. How far ahead is the foot?
3. In `code/main.py` change `0.9, 0.6,` to `0.9, 0.9,`, a target of 0.9 m/s. How long are the steady steps in the first row?

<details><summary>Answers</summary>

1. 2.0 x 0.3 is already 0.6, so right under the body.
2. 1.0 - 0.5 = 0.5, and 0.5 / 5.7 = 0.088 m.
3. 0.32 m instead of 0.21. The speed is 1.5 times higher and so is the step.

Site mission: no. The speed settles at 0.67 m/s, a bit fast, because the robot measures again at every step.

</details>
