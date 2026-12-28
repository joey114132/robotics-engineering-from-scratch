# Model Predictive Control

> Learn how a controller can plan ahead while respecting a motor's limits.

**Type:** Build   **Prerequisites:** 03/06 LQR   **Time:** ~15 minutes

## In Plain Words

Imagine steering a toy car to a stop line with a weak brake. If you brake only at the line, you shoot past it, so you must start early.

Model predictive control plans the next few pushes with that brake limit built in. It applies only the first push, measures the car again, then plans again.

## Key Terms

- **Model predictive control (MPC)**: plan a short future under the limits, apply the first command, then plan again.
- **Horizon (`N`)**: how many steps ahead each plan looks.
- **Cost**: a score for how bad a plan is.
- **Terminal cost**: a price on where the plan ends, so a short plan still sees what comes after.
- **Quadratic**: a cost shaped like a bowl, easy to minimise.
- **Box constraint**: every push must stay within plus or minus the biggest allowed push.

## The Problem

A robot's motor can only push so hard. A controller (the program steering the arm) asks for more, the command is clipped, and since it never knew the limit it brakes too late and overshoots.

## The Concept

A car is 1 m from the line at 1 m/s. Its brake takes at most 0.5 m/s off each second. Two plans:

```text
move in a second = speed - half the brake

brake now
  speed 1:    1   - 0.25 = 0.75 m
  speed 0.5:  0.5 - 0.25 = 0.25 m
  stops after 0.75 + 0.25 = 1 m, on the line

wait one second, then brake
  1 + 0.75 + 0.25 = 2 m, 1 m too far
```

A controller that never heard of the limit makes this mistake: it counts on a stronger brake.

![Clip or plan](../assets/diagram-mpc-clip.png)

*Red: a gain that never saw the limit brakes too late. Blue, green: MPC brakes in time.*

MPC scores many such plans and takes the best one inside the limit.

![The receding-horizon loop](../assets/diagram-mpc-loop.png)

*Yellow: measure. Purple: plan N steps. Green: use only the first push. Then again.*

![Clipped LQR vs MPC](../assets/fig-mpc-vs-clip.png)

*Left: the clipped controller (orange) goes 1.28 m past the line, MPC (blue) 0.31 m. Right: one plan (orange dots) on the real path.*

A plan must look far enough ahead to see the stop.

[![Three plan lengths](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: plans of 2 and 10 steps. Green: 20 steps. Amber bars: the slide past the line, 1.27, 0.78 and 0.31 m.*

<details><summary>The math (optional)</summary>

Stack the next `N` states as `X = Phi x0 + Gam U`, with all the pushes in `U`. The cost is then a bowl in `U`, and `|u| <= umax` is a box. Walk downhill and clip back into the box after each step. With `N = 20` and `dt = 0.1` a plan sees 2 s.

</details>

## Build It

```python
def plan(x0, A, B, Q, R, Pf, N, umax, iters=800):   # returns N pushes, all between -umax and umax
    Phi, Gam = prediction(A, B, N)                  # where the car goes for any list of pushes
    Qb = np.kron(np.eye(N), Q)
    Qb[-2:, -2:] = Pf                               # the price on where the plan ends
    H = Gam.T @ Qb @ Gam + np.kron(np.eye(N), R)
    f = Gam.T @ Qb @ Phi @ x0
    step = 1.0 / np.linalg.eigvalsh(H).max()
    U = Y = np.zeros(N)
    t = 1.0
    for _ in range(iters):
        U_new = np.clip(Y - step * (H @ Y + f), -umax, umax)   # a step downhill, then back inside the limit
        t_new = (1 + np.sqrt(1 + 4 * t * t)) / 2
        Y = U_new + (t - 1) / t_new * (U_new - U)              # keep some of the last step's movement
        U, t = U_new, t_new
    return U

def simulate(x0, steps, A, B, Q, R, N, umax, plan_log=None):
    _, Pf = riccati(A, B, Q, R)
    x, xs, us, cost = np.array(x0, float), [], [], 0.0
    for _ in range(steps):
        U = plan(x, A, B, Q, R, Pf, N, umax)
        if plan_log is not None:
            plan_log.append((x.copy(), U.copy()))
        u = U[0]                                    # only the first push is used
        xs.append(x), us.append(u)
        cost += float(x @ Q @ x + R[0, 0] * u * u)
        x = A @ x + B[:, 0] * u
    return np.array(xs), np.array(us), cost
```

If the limit is never reached, MPC pushes just like LQR.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/08-model-predictive-control -q
python3 phases/03-dynamics-and-control/08-model-predictive-control/code/main.py
```

## Use It

Real systems use a solver such as OSQP. A longer plan means more work at every step.

Sources: [OSQP documentation](https://osqp.org/docs/), checked 2026-11-10.

## Ship It

`outputs/skill-mpc-setup-check.md` reviews horizon, weights, terminal cost and solve time.

## Exercises

1. The same car at 2 m/s. How many seconds and metres does it need to stop?
2. At 2 m/s with a brake of 1, how many metres?
3. This prints how far a car goes past the line with plans of `15` steps. Change `15` to `5`.

```bash
(cd phases/03-dynamics-and-control/08-model-predictive-control/code && python3 -c "from main import *; A,B=double_integrator(0.1); xs=simulate([4,0],60,A,B,np.diag([1,0.1]),np.array([[0.1]]),15,1.0)[0]; print(round(float(-xs[:,0].min()),2))")
```

<details><summary>Answers</summary>

1. 4 seconds: 1.75 + 1.25 + 0.75 + 0.25 = 4 m. Twice the speed, four times the distance.
2. 1.5 + 0.5 = 2 m.
3. From 0.12 to 0.43 m. The short plan sees the stop too late.

Site mission: `N` = 2 goes furthest past, 1.27 m, then 1.12 m for 5 and 0.31 m for 20.

</details>
