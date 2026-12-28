# Numerical Inverse Kinematics

> Learn how to find joint angles by trial and correction, with limits and restarts.

**Type:** Build   **Prerequisites:** 02/03 Jacobian and Velocity, 02/04 Singularities   **Time:** ~15 minutes

## In Plain Words

A three-link desk arm must touch a ball. Bend the joints a little, see where the hand went, correct. A big bend can shoot past the ball; a joint at its stop cannot bend further.

Numerical inverse kinematics repeats this, using the Jacobian to predict each correction. The starting pose decides which answer it finds, so it restarts from several.

## Key Terms

- **Numerical IK**: finding joint angles by repeated small corrections instead of a formula.
- **Seed**: the starting pose of one run.
- **Joint limit**: how far a joint may turn; the joint stops there.
- **Clamp**: cut a value back to the allowed range.
- **Converged**: the error has fallen below the tolerance, here one millionth of a metre.
- **Jacobian**: a table of numbers that predicts how the tip moves for a small joint change.

## The Problem

You want a robot arm's hand at a point without deriving a new formula for each arm. Angles must respect the joint limits, and a start can get stuck.

## The Concept

One joint first: a 1 m arm lies flat and must raise its tip to 0.2 m. The height is sin(angle); near flat, 1 radian lifts it about 1 m.

```text
nudge = miss / (lift per radian)

angle 0:       height 0
miss 0.2,      nudge 0.2 / 1 = 0.2

angle 0.2:     height 0.1987
miss 0.0013,   nudge 0.0013 / 0.98 = 0.0014

angle 0.2014:  height 0.2000, done
```

With three joints the Jacobian does this. Two guards run every step, so each miss is measured from a real pose.

```text
cap at 0.3:    nudge (0.9, -0.3)
               becomes (0.3, -0.1)
limit at 2.5:  2.4 + 0.3 = 2.7
               becomes 2.5
```

![One step of the iteration](../assets/diagram-ik-loop.png)

*Red: the miss. Purple: the nudge. Yellow: the limits. Blue: the new hand position. Green: done.*

[![Two start poses reach the same ball](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Two starts, two shapes, the same ball (amber).*

![Random start poses converge to several different answers](../assets/diagram-ik-restarts.png)

*Gray: 20 starts. Blue: 17 arrive, 3 get stuck at a limit. Green: pick the closest to now.*

![Faint arms and convergence](../assets/fig-numerical-ik.png)

*Left: elbow one way (blue) or the other (orange). Right: the miss shrinks for a reachable ball (blue), not for an unreachable one (orange).*

<details><summary>The math (optional)</summary>

The nudge is the damped solve of lesson 19: `dq = J^T (J J^T + lam^2 I)^-1 e`, where `e` is the miss. Damping keeps it finite when the arm is straight or folded.

</details>

## Build It

`solve_ik()` returns the angles and whether it converged. On failure you get the best pose it saw, perhaps not the closest possible.

```python
def solve_ik(target, L, q0, lo, hi, lam=0.05, iters=300, tol=1e-6, max_step=0.3):   # returns (angles, True or False)
    target, q = np.asarray(target, float), np.clip(q0, lo, hi).astype(float)
    best_q, best_error = q.copy(), np.inf
    for i in range(iters + 1):
        e = target - fk(q, L)                # the miss: hand at (0.4, 0.3), ball at (0.5, 0.3) gives (0.1, 0)
        error = np.linalg.norm(e)            # its length: 0.1
        if error < best_error:
            best_q, best_error = q.copy(), error
        if error < tol:
            return q, True                   # converged
        if i == iters:
            break
        J = jacobian(q, L)
        dq = J.T @ np.linalg.solve(J @ J.T + lam**2 * np.eye(2), e)          # the nudge, damped as in lesson 19
        q = np.clip(q + dq * min(1.0, max_step / np.abs(dq).max()), lo, hi)  # nudge (0.9, -0.3) becomes (0.3, -0.1)
    return best_q, False                     # not reached: the best pose seen

def ik_restarts(target, L, lo, hi, n=20, seed=0):   # one (angles, True or False) for each of n random starts
    rng = np.random.default_rng(seed)
    return [solve_ik(target, L, rng.uniform(lo, hi), lo, hi) for _ in range(n)]
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/05-numerical-inverse-kinematics -q
python3 phases/02-manipulator-kinematics/05-numerical-inverse-kinematics/code/main.py
```

## Use It

Compare with `scipy.optimize.least_squares`, joint limits as bounds.

## Ship It

`outputs/skill-ik-solver-check.md` reviews an IK solver for limits, restarts and failure flags.

## Exercises

1. Same one-joint arm, flat, but the tip must rise to 0.1 m. What is the first nudge, and what miss is left? (sin 0.1 = 0.0998)
2. The solver wants a nudge of (0.6, -0.2) and the cap is 0.3. What does it use?
3. The links are 0.4, 0.3 and 0.2 m. In `code/main.py`, change `[0.5, 0.3]` to `[0.8, 0.6]`, which is 1 m away. How many of the 20 starts converge?

<details><summary>Answers</summary>

1. 0.1 / 1 = 0.1 radian. The miss left is 0.1 - 0.0998 = 0.0002 m.
2. Half of it, (0.3, -0.1). Both joints shrink together, so the direction stays the same.
3. None: the arm reaches 0.4 + 0.3 + 0.2 = 0.9 m. Put the target back afterwards.

Site mission: down, from 17 to 5. The arm must fold tightly, and many starts get stuck at a joint limit.

</details>
