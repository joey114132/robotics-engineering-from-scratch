# Force and Hybrid Control

> Learn how a robot presses with the right force on a surface of unknown softness.

**Type:** Build   **Prerequisites:** 11/01 Contact Models   **Time:** ~15 minutes

## In Plain Words

Wiping a desk means moving a sponge across while pressing down. A softer sponge gives a different force at the same depth.

Force control measures the push, going deeper when it is weak and backing off when it is strong. Hybrid control gives the sliding direction a position target and the pressing direction a force target.

## Key Terms

- **Force control**: moving the tool according to the measured force, not a planned position.
- **Hybrid control**: position control on some axes and force control on the others.
- **Stiffness (`ke`)**: how much force a surface pushes back for each metre you squeeze it.
- **Gain (`ki`)**: the factor that turns a force error into a tool speed.
- **Time constant**: the time in which an error shrinks by about two thirds.
- **Selection matrix (`S`)**: a switch for each direction that chooses force control or position control.

## The Problem

Picture a robot told to press a sponge with a steady force. It guesses how soft the sponge is and presses to a fixed depth. If the sponge is stiffer than guessed, it pushes too hard.

[![Three arms](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Same depth: soft (pale), guessed (amber), stiff (dark). Red: force.*

## The Concept

The robot wants 10 N, guesses 5000 N/m and pushes 2 mm deep. But the sponge top sits 0.4 mm lower:

```text
real squeeze: 2.0 - 0.4 = 1.6 mm

soft     1000 N/m x 0.0016 m =  1.6 N
guessed  5000 N/m x 0.0016 m =  8 N
stiff   25000 N/m x 0.0016 m = 40 N
```

![Position miss](../assets/diagram-position-miss.png)

*Blue: the wish. Grey: the guess. Purple: push. Yellow: the real sponge. Red: 1.6 N.*

Force control measures instead. It moves 0.01 m/s for each missing newton. On 5000 N/m, with 0.5 N missing:

```text
speed:  0.01 x 0.5         = 0.005 m/s
in 1 ms it goes deeper by    0.005 mm
force:  5000 x 0.000005    = 0.025 N more
missing now: 0.5 - 0.025   = 0.475 N
```

Every millisecond closes 5% of the gap, until 10 N.

![Force vs stiffness](../assets/fig-force-vs-stiffness.png)

*Orange: position control. Blue: force control, always 10 N.*

Wiping needs both: a position along the desk, a force into it.

![A selection matrix gives each axis one control law](../assets/diagram-hybrid-selection.png)

*Blue: the switch. Green: x follows a position. Red: y follows a force. Purple: the tool's speed.*

![Bumpy surface](../assets/fig-hybrid-bumpy.png)

*Grey: bumps. Orange: position only, 0 to 20 N. Blue: hybrid, 7.3 to 12.7 N.*

<details><summary>The math (optional)</summary>

The tool speed is `v = ki (fd - f)`. Each step multiplies the gap by `1 - ke ki dt`, here 0.95. Above `ke ki dt = 2` the gap grows and the tool shakes.

</details>

## Build It

```python
# "position" on 1000 N/m -> 1.6 N,  "force" on 1000 N/m -> 10 N
def probe(mode, ke, fd=FD, xs=XS, dt=1e-3, T=3.0, vmax=VMAX):
    x, n = 0.09, int(T / dt)
    out = {"t": np.arange(n) * dt, "x": np.zeros(n), "f": np.zeros(n)}
    for i in range(n):
        f = ke * max(x - xs, 0.0)                    # what the sensor reads
        if mode == "position":
            v = KP * (X_EST + fd / K_EST - x)        # go to the guessed depth
        else:
            v = KI * (fd - f)                        # too weak: deeper, too strong: back
        out["x"][i], out["f"][i] = x, f
        x += np.clip(v, -vmax, vmax) * dt
    return out

# S = [0, 1]: x follows a position, y follows a force -> 7.3 to 12.7 N on the bumps
def tool(S, ke, fd=FD, dt=1e-3):
    S, p, n = np.asarray(S, float), np.array([0.0, 0.099]), int(T_TOOL / dt)
    out = {k: np.zeros(n) for k in ("t", "x", "y", "f")}
    for i in range(n):
        t = i * dt
        f = ke * max(p[1] - (Y0 + BUMP * np.sin(2 * np.pi * p[0] / LAM)), 0.0)
        v_pos = KP * (np.array([VX * t, Y0 + fd / K_EST]) - p)
        v_frc = np.array([0.0, KI * (fd - f)])
        lim = np.array([1.0, VMAX if S[1] else 1.0])
        for k, val in zip(out, (t, p[0], p[1], f)):
            out[k][i] = val
        p = p + np.clip((1 - S) * v_pos + S * v_frc, -lim, lim) * dt    # each axis takes one of the two
    return out
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/02-force-and-hybrid-control -q
python3 phases/11-contact-and-manipulation/02-force-and-hybrid-control/code/main.py
```

## Use It

Repeat the press in MuJoCo, a physics simulator, and compare the force with stiffness times depth.

Sources: Craig (chapter 11) and the original hybrid-control paper; neither could be opened, so both are unchecked.

## Ship It

`outputs/skill-force-control-check.md` reviews a contact task for stiffness-sensitive commands and high gain.

## Exercises

1. A 2000 N/m sponge is squeezed by 3 mm. What is the force?
2. On 25000 N/m, 0.5 N is missing and force control goes 0.000005 m deeper in 1 ms. What is missing then?
3. In `code/main.py` change `0.100, 0.1004` to `0.1004, 0.1004`: the robot knows where the sponge starts. Which position forces come out?

<details><summary>Answers</summary>

1. 2000 x 0.003 = 6 N.
2. 25000 x 0.000005 = 0.125 N more, so 0.375 N. Stiffer is faster.
3. 2, 10 and 50 N. Only the guessed stiffness is right.

Site mission: 16 N, because 10000 x 0.0016 = 16. Force control still gives 10.

</details>
