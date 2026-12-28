# Inverted Pendulum and ZMP

> Learn how a walking robot knows early that it will fall, and where to step.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Someone shoves you from behind. You can lean on your toes, but only for a small shove. The spot under your foot where the floor pushes up can move only as far as your foot is long. That spot is the ZMP.

After a bigger shove your body would come to rest farther out, beyond your toes. That spot is the capture point; a foot placed there stops you.

## Key Terms

- **Inverted pendulum**: a weight balanced on top of a leg, like a pencil on its tip; it falls if not held.
- **Acceleration**: how fast the speed changes. Here it is how quickly gravity speeds up the tipping.

- **ZMP**: zero-moment point, the spot under the foot where the ground's push acts.
- **Capture point**: the spot where placing the foot stops the fall.


## The Problem

A walking robot is shoved from behind. Its ankles push back hard, yet it keeps tipping, because ankles can only shift the push inside the foot. Is a step needed, and where?

## The Concept

A walker with its weight 0.9 m up stands on a foot that reaches 0.05 m ahead of the ankle. How far will a shove carry it?

```text
tipping time:  sqrt(0.9 / 9.81) = 0.30 s
shove 0.1 m/s: 0.1 x 0.30 = 0.03 m   inside
shove 0.4 m/s: 0.4 x 0.30 = 0.12 m   beyond
```

That spot is the capture point. Inside the foot, the ankle can hold the body. Beyond the toes, only a step helps, and soon:

```text
beyond the toes:  0.12 - 0.05 = 0.07 m
0.30 s later:     0.07 x 2.7  = 0.19 m
the step is now:  0.05 + 0.19 = 0.24 m
```

![Leg to time constant](../assets/diagram-lipm-flow.png)

*Blue: the body, one weight. Yellow: the foot. Purple: gravity pulls it over. Green: the tipping time.*

[![Two shoves](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Purple post: the capture point. Grey posts: heel and toes. Red arrow: the shove. Green: 0.1 m/s, holds. Blue: 0.4 m/s, falls.*

![Ankle or step](../assets/diagram-capture-decision.png)

*Blue: find the capture point. Grey: is it inside the foot? Green: ankle. Red: step.*

![Fall and recovery](../assets/fig-fall-and-recovery.png)

*Orange: ankle only, falls. Green: a step at 0.1 s, stops. Grey band: the foot.*

<details><summary>The math (optional)</summary>

With the push point (ZMP) at `p`, the body obeys `x'' = (g / h)(x - p)`. Its lean grows 2.7 times every `Tc = sqrt(h / g)`. The capture point is `x + v Tc`, and it stands still once the foot is on it.

</details>

## Build It

```python
# 0.9 m -> 0.30 s,  3.6 m -> 0.61 s
def time_constant(h, g: float = G):
    return np.sqrt(h / g)

# body over the ankle, 0.4 m/s, 0.9 m high -> 0.12 m ahead
def capture_point(x, v, h, g: float = G):
    return x + v * time_constant(h, g)

# push 0.4, foot 0.05, step=True -> the foot lands at 0.149 m and the body stops there
def fall_or_recover(v0, h, half_foot, step, t_step=0.1, T=2.0, dt=1e-3):
    state = {}

    def foot(t, x, v):
        xi = capture_point(x, v, h)
        if step and t >= t_step:
            state.setdefault("p", xi)                       # the foot lands and stays
            return state["p"]
        return float(np.clip(xi, -half_foot, half_foot))    # the ankle: only inside the foot

    return simulate(0.0, v0, foot, h, dt, T)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/10-legged-and-aerial/01-inverted-pendulum-and-zmp -q
python3 phases/10-legged-and-aerial/01-inverted-pendulum-and-zmp/code/main.py
```

## Use It

The last test checks the model against a ready-made SciPy solver.

## Ship It

`outputs/skill-capture-point-check.md` reviews balance code for the ZMP, capture-point and step logic.

## Exercises

1. The foot reaches 0.05 m ahead and the tipping time is 0.303 s. What is the biggest shove the ankle can hold?
2. A giant has its weight 3.6 m up, four times higher, and the same 0.05 m foot. Can its ankle hold a shove of 0.1 m/s?
3. In `code/main.py` change `0.4, 0.9, 0.05` to `0.4, 0.9, 0.15`, a foot three times longer. Does the ankle hold now?

<details><summary>Answers</summary>

1. 0.05 / 0.303 = 0.165 m/s.
2. No. Its tipping time doubles to 0.61 s, so the capture point is 0.06 m ahead, beyond 0.05. It falls more slowly but travels farther.
3. Yes. 0.12 is inside 0.15, and the body stops at 0.121 m.

Site mission: yes, it stops 0.030 m ahead without a step.

</details>
