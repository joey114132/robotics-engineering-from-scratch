# Scan Matching with ICP

> Learn how a robot lines up two laser scans to work out how far it moved.

**Type:** Build   **Prerequisites:** 08/01 Differential Drive and Odometry   **Time:** ~15 minutes

## In Plain Words

A rover scans an L-shaped room and gets wall dots. It moves a little and scans again, and the new dots do not line up with the old ones. ICP pairs each new dot with the nearest old one, moves the new set to close the gaps, and repeats.

If the second scan starts far off, nearest dots belong to the wrong walls. The move comes out wrong.

## Key Terms

- **ICP**: iterative closest point, the loop of pairing nearest dots and fitting a move.
- **Rigid move**: a turn plus a slide that does not stretch or bend the shape.
- **Nearest neighbour**: the closest dot in the other scan.

- **Local minimum**: a dead end where small moves no longer reduce the error, although the answer is wrong.

## The Problem

Picture a robot that scans a room, drives a little, and scans again. Its wheel counts drift, so you want the real move from the two dot clouds alone.

## The Concept

Three old wall dots sit at 1, 2 and 3 m on a line. Start the new dots close:

```text
new dots:     1.2   2.2   3.2
nearest old:  1     2     3
gaps:        -0.2  -0.2  -0.2
move: the average, -0.2.  A perfect fit.
```

Now start them farther off. The right move is -0.7:

```text
new dots:     1.7   2.7   3.7
nearest old:  2     3     3     wrong partners
gaps:         0.3   0.3  -0.7
move: -0.1 / 3 = -0.03.  Stuck next time.
```

In a room, ICP also turns the scan. One straight wall alone cannot fix sliding along it.

![ICP loop](../assets/diagram-icp-loop.png)

*Yellow: two scans. Purple: pair and fit. Blue: move. Grey: go on while the error falls. Green: done.*

[![Near start, far start](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green: started 0.2 rad off, settles on the walls. Blue: 2.6 rad off, stuck.*

![Why a big offset fails](../assets/diagram-icp-failure.png)

*Red: a far start and wrong partners. Purple: the best fit for them. Yellow: stuck, 0.54 m off.*

![ICP in four views](../assets/fig-icp-basin.png)

*Grey: the first scan. Orange: the second. Bottom right: past about 70 degrees the error jumps.*

<details><summary>The math (optional)</summary>

Subtract each set's average. The SVD of the paired dots gives the best turn `R`, with a sign fix against mirror images. The shift is `t = q_mean - R p_mean`. No round raises the error, but the loop can stop at a wrong answer.

</details>

## Build It

```python
# new dot 1.7 against old dots 1, 2, 3 -> index 1, the dot at 2
def nearest(A, B):
    return np.argmin(((A[:, None, :] - B[None, :, :]) ** 2).sum(-1), axis=1)

# (0, 0), (1, 0) onto (0, 0), (0, 1) -> R turns 90 degrees left, t = (0, 0)
def kabsch(P, Q):
    pc, qc = P.mean(0), Q.mean(0)
    U, _, Vt = np.linalg.svd((P - pc).T @ (Q - qc))
    D = np.diag([1.0, np.sign(np.linalg.det(Vt.T @ U.T))])  # forbid a mirror image
    R = Vt.T @ D @ U.T
    return R, qc - R @ pc

# dots 1.2, 2.2, 3.2 onto 1, 2, 3 -> t = -0.2
def icp(src, dst, iters=60, tol=1e-12):
    R, t, cur = np.eye(2), np.zeros(2), src.copy()
    errs = []
    for _ in range(iters):
        match = dst[nearest(cur, dst)]                      # pair
        errs.append(np.sqrt(((cur - match) ** 2).sum(1).mean()))
        dR, dt = kabsch(cur, match)                         # fit one move
        cur, R, t = cur @ dR.T + dt, dR @ R, dR @ t + dt    # move
        if len(errs) > 1 and errs[-2] - errs[-1] < tol:
            break
    errs.append(np.sqrt(((cur - dst[nearest(cur, dst)]) ** 2).sum(1).mean()))
    return R, t, np.array(errs)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/05-icp-scan-matching -q
python3 phases/08-mobile-robots/05-icp-scan-matching/code/main.py
```

## Use It

Open3D, a 3D library, has a ready-made ICP that takes a rough starting guess, such as the one from the wheels.

Sources: Open3D ICP registration tutorial, https://www.open3d.org/docs/latest/tutorial/pipelines/icp_registration.html (opened 2026-11-10).

## Ship It

`outputs/skill-icp-check.md` audits a scan-matching step for bad starts, flat walls and false confidence.

## Exercises

1. The old dots are at 1, 2 and 3, the new dots at 1.4, 2.4 and 3.4. What is the first move, and is it right?
2. Same old dots, new dots at 1.9, 2.9 and 3.9. What is the first move?
3. In `code/main.py` change `[0.3, -0.2]` to `[1.3, -0.2]`, one metre more shift. Do turns 0.2 and 1.0 still line up?

<details><summary>Answers</summary>

1. The nearest are 1, 2 and 3, so -0.4. That is right.
2. The nearest are 2, 3 and 3. (0.1 + 0.1 - 0.9) / 3 = -0.23, not -0.9. It stops at 1.67 and stays wrong.
3. Yes, both end at 0.016 m. They need more rounds: 16 and 30.

Site mission: 1.4 is the first that fails, at 0.601 m. 1.0 and 1.2 end at 0.016 m.

</details>
