# Force and Hybrid Control

> Learn how a robot presses with the right force on a surface of unknown softness.

**Type:** Build   **Prerequisites:** 11/01 Contact Models   **Time:** ~15 minutes

## In Plain Words

Wiping a desk means moving a sponge across it while pressing down. A softer sponge gives a different force at the same depth.

Force control measures the push, going deeper when it is weak and backing off when it is strong. Hybrid control gives the sliding direction a position target and the pressing direction a force target.

## Key Terms

- **Force control**: moving the tool according to the measured force, not a planned position.
- **Hybrid control**: position control on some axes and force control on the others.
- **Stiffness (`ke`)**: how much force a surface pushes back for each metre you squeeze it.
- **Gain (`ki`)**: the factor that turns a force error into a tool speed.
- **Time constant**: the time in which an error shrinks by about two thirds.
- **Selection matrix (`S`)**: a switch for each direction that chooses force control or position control.

## The Problem

Picture a robot told to press a sponge with a steady force. It guesses how soft the sponge is and presses to a fixed depth. If the sponge is stiffer than guessed, it pushes far too hard.

[![Three arms](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Same depth on three sponges: very different forces.*

## The Concept

Force control skips the guess by measuring the push. The force is stiffness times squeeze: 5000 N/m x 0.002 m = 10 N.

Each step:
```text
force gap becomes gap * (1 - ke * ki * dt)
so it settles in about 1 / (ke * ki) seconds
stiffer surface = bigger ke = faster
if ke * ki * dt passes 2, it shakes harder every step
```

![Position miss](../assets/diagram-position-miss.png)

*The command is right only for the guessed stiffness.*

![Force vs stiffness](../assets/fig-force-vs-stiffness.png)

*Force control reaches the target on every surface.*

Real tasks need both. That is hybrid control.

![A selection matrix gives each axis one control law](../assets/diagram-hybrid-selection.png)

*Position along x, force along y.*

![Bumpy surface](../assets/fig-hybrid-bumpy.png)

*Hybrid control cuts the force swings on the bumps.*

<details><summary>The math (optional)</summary>

Pressing with 10 N, the robot assumes 5000 N/m and commands a 2 mm squeeze, but the sponge top sits 0.4 mm lower, so it squeezes only 1.6 mm. 1000 N/m gives 1.6 N, 5000 N/m gives 8 N, 25000 N/m gives 40 N. The force loop moves the tool at `v = ki * (fd - f)`, (`fd` wanted, `f` measured). On a spring surface `f = ke * x` the gap shrinks by about two thirds every `1 / (ke * ki)` seconds. Each step of `dt` multiplies the gap by `1 - ke * ki * dt`. While `ke * ki * dt < 1` the gap shrinks steadily, so a stiffer surface settles faster. Between 1 and 2 it flips sign each step and settles slower; above 2 it shakes. The selection matrix `S` gives each axis one law; the code stores its diagonal, `S = [0, 1]`: position on x, force on y.

</details>

## Build It

Each axis gets its own rule.

```python
v = (1 - S) * v_pos + S * v_frc
p = p + np.clip(v, -lim, lim) * dt
```

Assumptions: the tool moves exactly as told, the sponge acts like a spring, and the force reading has no noise.

`main.py` also slides over a bumpy surface. After 0.5 s, position control alone swings from 0 to 20 N. Hybrid stays between 7.3 and 12.7 N.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/02-force-and-hybrid-control -q
python3 phases/11-contact-and-manipulation/02-force-and-hybrid-control/code/main.py
```

## Use It

Repeat the press in MuJoCo, a physics simulator, and compare the settled force with stiffness times depth.

Sources: Craig (chapter 11) and the original hybrid-control paper; neither could be opened, so both are unchecked.

## Ship It

`outputs/skill-force-control-check.md` reviews a contact task for stiffness-sensitive commands and high gain.

## Exercises

1. Set `X_EST = 0.1004` (true surface); position control hits 10 N at 5000 only.
2. Make the force shake: in `code/main.py` set `KI` to `0.5` and `VMAX` to `1.0`, and add `print(probe("force", 5e3)["f"][-5:])` as the last, indented line.
3. Read force 20 ms late (in `probe`); try `KI` 0.01, 0.02 (`VMAX` 0.01, keep 2's print).
   ```python
   v = KI * (fd - out["f"][max(i - 20, 0)])
   ```
