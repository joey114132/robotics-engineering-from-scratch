# LQR: Gains from Cost, Not from Guessing

> Learn how to get a robot's push and brake strengths (gains) by saying how much you mind error and effort, instead of guessing.

**Type:** Build   **Prerequisites:** 03/04 PID and Tuning   **Time:** ~15 minutes

## In Plain Words

Imagine pushing a toy car to a stop line. A hard push gets it there quickly but costs effort. A gentle push saves effort but takes longer.

LQR weighs error against effort using a model of the car (equations for how it moves). Q says how much error hurts, R how much effort hurts; a larger R softens the response.

## Key Terms

- **State**: the values that predict future motion, such as position and speed.
- **Cost weights**: numbers saying how much error hurts and how much effort hurts.
- **Feedback gain**: the numbers that turn the state into a push (the push is minus the gain times the state).
- **LQR**: a method that computes a feedback gain from a model and the cost weights.
- **Riccati recursion**: a repeated calculation that turns the model and the weights into the feedback gain.
- **Double integrator**: a car steered by acceleration; position changes by speed, speed by push.

## The Problem

You tune a robot's push and brake gains by feel. The result is slow or violent, and you cannot say why. With more joints there are many more gains to guess.

## The Concept

A tiny car is 1 m away, and a push of 0.5 moves it 0.5 m. Score each push; lower is better.

```text
score = error x error + R x push x push

push   error   R = 1        R = 10
0      1       1            1
0.1    0.9     0.82         0.91
0.5    0.5     0.25+0.25    2.75
               = 0.5 best
1      0       1            10
```

Best push: 0.5 with R = 1, about 0.1 with R = 10.

![R sets the trade](../assets/diagram-lqr-tradeoff.png)

*Red: cheap effort, a hard first push. Blue: costly effort, a gentle one.*

A real car goes on moving, so LQR counts every later step too, by repeating two lines. For the tiny car, `P` starts at 1:

```text
gain = P / (R + P)
new P = 1 + P x (1 - gain)

gain                  new P
1 / 2 = 0.5           1 + 1 x 0.5   = 1.5
1.5 / 2.5 = 0.6       1 + 1.5 x 0.4 = 1.6
1.6 / 2.6 = 0.615     ... settles at 0.618
```

![Weights to a gain](../assets/diagram-lqr-flow.png)

*Blue: your two weights. Yellow: the car's model. Purple: the repeats. Green: the gain, then the push.*

Stop early and the gain is weak.

[![More loops](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue, far: 1 repeat, it creeps. Blue, middle: 10, it crosses the line. Green: finished, it settles.*

The full car has position and speed, so it has two gains:

```text
push = -(0.96 x position + 1.42 x speed)
1 m away, at rest: -(0.96 + 0) = -0.96
```

![Four values of R](../assets/fig-lqr-r-sweep.png)

*Orange: R 0.01, fastest, first push 8.7. Blue 0.1, gray 1. Green: R 10, slowest, first push 0.3.*

<details><summary>The math (optional)</summary>

Minimise the sum of `x'Qx + u'Ru` for `x+ = A x + B u`. Repeat `K = (R + B'PB)^-1 B'PA`, then `P = Q + A'P(A - BK)`. Then `u = -Kx`, and the whole run from `x0` costs `x0' P x0`.

</details>

## Build It

```python
def dare(A, B, Q, R, tol=1e-12, max_iter=100000):   # all four 1: K goes 0.5, 0.6, 0.615 ... 0.618
    P = Q.copy()
    for _ in range(max_iter):
        K = np.linalg.solve(R + B.T @ P @ B, B.T @ P @ A)   # 1 / (1 + 1) = 0.5
        P_new = Q + A.T @ P @ (A - B @ K)                   # 1 + 1 x (1 - 0.5) = 1.5
        done = np.abs(P_new - P).max() < tol
        P = P_new
        if done:
            break
    return np.linalg.solve(R + B.T @ P @ B, B.T @ P @ A), P

def rollout(A, B, K, x0, n, Q, R, umax=np.inf):   # drives the car n steps and adds up the cost
    x, xs, us, cost = np.array(x0, float), [], [], 0.0
    for _ in range(n):
        u = np.clip(-K @ x, -umax, umax)
        xs.append(x), us.append(u)
        cost += float(x @ Q @ x + u @ R @ u)
        x = A @ x + B @ u
    return np.array(xs), np.array(us), cost
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/06-lqr -q
python3 phases/03-dynamics-and-control/06-lqr/code/main.py
```

## Use It

SciPy's `solve_discrete_are` finds `P` directly. LQR knows no motor limit, so check the push.

## Ship It

`outputs/skill-lqr-gain-review.md` reviews a choice of Q and R.

## Exercises

1. The tiny car is 2 m away and R is 1. Score the pushes 0, 1 and 2. Which is best?
2. The full car is 2 m away, moving at speed -1 toward the line. What push does it get?
3. This prints the biggest push. Change `[[1.0]]` to `[[0.01]]`.

```bash
(cd phases/03-dynamics-and-control/06-lqr/code && python3 -c "from main import *; A,B=double_integrator(0.05); Q=np.diag([1,0.1]); R=np.array([[1.0]]); K,P=dare(A,B,Q,R); print(round(float(abs(rollout(A,B,K,[1,0],120,Q,R)[1]).max()),2))")
```

<details><summary>Answers</summary>

1. 4, then 1 + 1 = 2, then 4. Push 1 is best.
2. -(0.96 x 2 - 1.42 x 1) = -0.5.
3. From 0.96 to 8.72: cheap effort, nine times the push.

Site mission: 8.72, 0.96 and 0.1. The cheapest effort has the biggest first number.

</details>
