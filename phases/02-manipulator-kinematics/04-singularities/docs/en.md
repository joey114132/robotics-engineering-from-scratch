# Singularities and Damped Least Squares

> Learn why a nearly straight arm makes joints spin wildly, and the small trick that calms them.

**Type:** Build   **Prerequisites:** 02/03 The Jacobian   **Time:** ~15 minutes

## In Plain Words

A desk arm straightens its elbow to move the hand outward. Near full stretch the links line up, so an elbow turn moves the hand mostly sideways. The elbow must spin ever faster, and at full stretch no turn moves the hand outward.

That pose is a singularity. The plain way of finding joint speeds then asks for a huge speed. A trick called damped least squares caps it.

## Key Terms

- **Singularity**: a pose where the arm loses a direction of tip motion, such as a fully straight arm.
- **Jacobian inverse**: the table that turns a wanted hand motion back into joint speeds.
- **Manipulability**: a score for how freely the tip can move.
- **Damped least squares**: a way of finding joint speeds that gives up some accuracy so the speeds never pass a cap.

## The Problem

You tell a robot's hand to move gently straight outward. Near full stretch, the program demands a wildly fast elbow, the motor hits its limit, and the hand leaves the path.

## The Concept

[![Two arrows merge](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Where the hand goes when the shoulder turns (amber) or the elbow turns (blue). At full stretch both point sideways.*

Let `s` say how far the hand moves outward for one unit of joint turn. You want 0.1 m/s.

```text
plain: joint speed = 0.1 / s
arm bent,      s = 0.5    0.1 / 0.5  = 0.2
near straight, s = 0.01   0.1 / 0.01 = 10
straight,      s = 0      no answer
```

![The chain of events](../assets/diagram-chain.png)

*Follow the numbers. Yellow: the elbow straightens. Purple: a score shrinks to 0. Red: a direction is lost, speeds explode, the hand leaves the path.*

That score, `det J`, warns you early. It is 0 when the arm is straight or folded.

```text
0.5 x 0.4 x sin(elbow)
90 degrees    0.2 x 1   = 0.2   best
30 degrees    0.2 x 0.5 = 0.1
0 or 180      0.2 x 0   = 0
```

Damping adds a small number, `lam`, that stops the division from exploding.

```text
damped: joint speed
      = 0.1 x s / (s x s + lam x lam)
lam = 0.05, s = 0.01
0.001 / (0.0001 + 0.0025) = 0.38, not 10
hand: 0.01 x 0.38 = 0.004 m/s, not 0.1

cap: 0.1 / (2 x lam) = 0.1 / 0.1 = 1
```

The price: the hand almost stops in the lost direction.

![Damped least squares](../assets/diagram-damping.png)

*Red: plain, no limit. Green: damped, under the cap.*

![Joint speed and tip error](../assets/fig-speed-blowup.png)

*Straight is at the left. Orange: plain. Blue: damped, `lam` 0.05 (solid) and 0.15 (dashed). Left: joint speed. Right: hand error, 100% when it stops.*

<details><summary>The math (optional)</summary>

`det J = L1 L2 sin q2` (Craig, ch. 5, sec. 5.8). Manipulability is `sqrt(det(J J^T))`, here the size of `det J`. `s` is a singular value: how much `J` stretches one direction. The damped formula is largest at `s = lam`, which gives the cap `|v| / (2 lam)`.

</details>

## Build It

```python
def manipulability(J):   # elbow at 90 degrees gives 0.2, a straight arm gives 0
    return float(np.sqrt(max(np.linalg.det(J @ J.T), 0.0)))

def solve(J, v, lam):   # solve([[0.01]], [0.1], 0.0) gives 10.  solve([[0.01]], [0.1], 0.05) gives 0.38
    J, v = np.asarray(J, float), np.asarray(v, float)
    if lam == 0.0:
        return np.linalg.solve(J, v)   # plain division
    return J.T @ np.linalg.solve(J @ J.T + lam**2 * np.eye(len(v)), v)   # damped: never above |v| / (2 lam)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/04-singularities -q
python3 phases/02-manipulator-kinematics/04-singularities/code/main.py
```

## Use It

Compare a robot library's safeguard with `solve` near an elbow angle of 0.01 radians.

## Ship It

`outputs/skill-singularity-guard.md` guards speed commands with a manipulability monitor.

## Exercises

1. `s` is 0.002 and you want 0.1 m/s. What joint speed does the plain way ask for?
2. What is the cap with `lam` = 0.1? Does the hand follow more or less closely than with 0.05?
3. In `code/main.py`, change `(0.5, 0.1, 0.02, 0.005)` to `(3.0, 3.1, 3.14)`. The arm folds up. What happens to the plain speed?

<details><summary>Answers</summary>

1. 0.1 / 0.002 = 50 radians per second.
2. 0.1 / (2 x 0.1) = 0.5. Less closely: a lower cap gives up more of the command.
3. It explodes again: 1.45, 4.95, then 129.44. The damped speed stays under 1. Put the numbers back afterwards.

Site mission: it falls, from 0.04 to 0.00. The hand gives up nearly all of its outward motion.

</details>
