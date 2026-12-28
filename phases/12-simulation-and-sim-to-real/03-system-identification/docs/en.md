# System Identification

> Learn how to measure a robot joint's hidden numbers from a recording, and why a boring recording fails.

**Type:** Build   **Prerequisites:** 12/01 What a Simulator Approximates   **Time:** ~15 minutes

## In Plain Words

Turn a hanging arm at one steady speed. Part of your push fights a constant rub and part fights a drag that grows with speed. At one steady speed you cannot tell the rub from the drag.

Now vary the speed. Drag follows the speed and the rub does not, so they separate. Fitting a model to such a recording is called system identification.

## Key Terms

- **Inertia (`J`)**: how hard the arm is to speed up.
- **Drag (`b`)**: a push-back that grows with speed.
- **Rub (`c`)**: a constant push-back against the motion.
- **Motor lag (`Tm`)**: how late the motor's push arrives after the command.
- **Least squares**: a way to pick the numbers so the model misses the recording by as little as possible.
- **Excitation**: how varied the motion in a recording is.

## The Problem

You build a simulated arm from design-file numbers and a guess for friction. It matches one motion, but the real arm's next motion misses.

## The Concept

An arm turns at a steady 0.28 rad/s. The motor pushes 0.056 Nm to keep it going. That push fights a drag, which grows with speed, and a constant rub. Two very different answers fit:

```text
drag x 0.28 + rub = push
 0.02  x 0.28 + 0.05  = 0.056    the truth
-0.345 x 0.28 + 0.153 = 0.056    also fits!
```

Now let the arm also turn at 3 rad/s:

```text
 0.02  x 3 + 0.05  =  0.11
-0.345 x 3 + 0.153 = -0.88    cannot be
```

A second speed settles it. So record a varied motion, and least squares finds the numbers that fit all of it.

![A slow steady run cannot separate friction from drag](../assets/diagram-collinear.png)

*Yellow and red: one slow speed shows only the sum. Green: changing speeds separate the two.*

[![Two recordings](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: the steady recording. Green: the varied one.*

![From a recorded run to fitted motor parameters](../assets/diagram-id-pipeline.png)

*Yellow: the recording. Purple: cut it into short windows. Blue: least squares. Green: try each motor lag, keep the best.*

![Varied motion fits well; one slow run gives wrong estimates](../assets/fig-id-fit.png)

*Left: the model (blue) follows the data (grey). Middle: the slow run (orange) puts the drag at -17 times the truth. Right: the errors of drag (orange), rub (blue) and inertia (grey) shrink with more variety.*

<details><summary>The math (optional)</summary>

Over a short window, the summed motor push minus gravity, drag and rub equals `J` times the speed change. That is linear in `1/J`, `b/J` and `c/J`. Only the lag `Tm` needs a search. The condition number tells how blurred the answers are: 361 for the slow run, 4 for the varied one.

</details>

## Build It

```python
# adds the pushes up over short windows: speed change = motor part - drag part - rub part
def design(d, Tm, n=25):
    t, u, q, w = d.T
    dt = t[1] - t[0]
    cum = lambda y: np.concatenate([[0.0], np.cumsum(0.5 * (y[1:] + y[:-1]) * dt)])
    ig, iw, isg = cum(lag(u, dt, Tm) - K * np.sin(q)), cum(w), cum(np.tanh(w / EPS))
    i = np.arange(0, len(t) - n, n)
    return np.stack([ig[i + n] - ig[i], -(iw[i + n] - iw[i]), -(isg[i + n] - isg[i])], 1), w[i + n] - w[i]

# varied recording -> J 0.05, b 0.0206, c 0.0514, Tm 0.03 (true: 0.05, 0.02, 0.05, 0.03)
def fit(d, grid=np.linspace(0, 0.1, 51)):
    fits = []
    for Tm in grid:                                         # try every motor lag
        X, y = design(d, Tm)
        th = np.linalg.lstsq(X, y, rcond=None)[0]           # least squares finds the other three
        fits.append((float(np.sum((y - X @ th) ** 2)), Tm, th, np.linalg.cond(X / np.linalg.norm(X, axis=0))))
    res, Tm, th, cond = min(fits, key=lambda z: z[0])       # keep the best match
    return dict(J=1 / th[0], b=th[1] / th[0], c=th[2] / th[0], Tm=Tm), cond, res
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/12-simulation-and-sim-to-real/03-system-identification -q
python3 phases/12-simulation-and-sim-to-real/03-system-identification/code/main.py
```

## Use It

SciPy's `scipy.optimize.least_squares` can fit all four numbers at once.

Sources: SciPy 1.11.4 docstring, checked 2026-11-09.

## Ship It

`outputs/skill-excitation-check.md` checks a recording before you fit it.

## Exercises

1. At 1 rad/s the push is 0.07, at 2 rad/s it is 0.09. What are drag and rub?
2. You only know the push at 1 rad/s, 0.07. Name two pairs that fit.
3. In `code/main.py` change `0.01, 1e-4, 1)` to `0.3, 1e-4, 1)`, a much noisier speed sensor. In the varied run (`a=1.0`), which number fails first, `J` or `b`?

<details><summary>Answers</summary>

1. One more rad/s costs 0.02, so drag 0.02. Then 0.07 - 0.02 = 0.05 is the rub.
2. For example 0.02 and 0.05, or 0.07 and 0.
3. `b`: -0.0353 instead of 0.02. `J` is still close, 0.0526 instead of 0.05.

Site mission: `a=1.0` finds 0.0206. `a=0.0` says -0.3449. The `cond` numbers warn you: 4 against 361.

</details>
