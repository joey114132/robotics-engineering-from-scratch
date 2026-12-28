# Depth and Point Clouds

> Learn how a robot finds a flat table in a messy 3D scan, even with a box and stray dots.

**Type:** Build   **Prerequisites:** 06/01 Pinhole Camera   **Time:** ~15 minutes

## In Plain Words

A depth camera looks down at a table with a box on it. The arm needs the table's plane to set a block down level. A best-fit rule that counts every point gets pulled toward the box and tilts. RANSAC tries planes through three random points and keeps the one most points agree with: the table.

## Key Terms

- **Depth image**: a photo whose pixels store a distance instead of a colour.
- **Point cloud**: a set of 3D points, here made by turning every depth pixel back into a 3D point.
- **Voxel grid**: small cubes cutting up space. Keeping one averaged point per cube thins the cloud.
- **Least squares**: a best-fit rule where every point pulls on the plane, and far points pull hardest.
- **RANSAC**: try planes from random points, keep the one with most points near it. Half bad points: 35 tries give 99% odds of a clean one.
- **Inlier**: a point close enough to a plane to count as lying on it.

## The Problem

A robot sets a block on a table seen by a depth camera, and the block leans. A box and stray pixels pulled the fitted table plane a few degrees off.

## The Concept

Start with heights only. Four points are on the table, one is on a box 20 cm up:

```text
heights in cm: 0, 0, 0, 0, 20

best fit:  20 / 5 = 4 cm, touches nothing
try 0:     4 points agree, keep it
try 20:    1 point agrees
```

RANSAC does this with planes. It takes three random points, lays a plane through them and counts the points near it.

![One RANSAC round](../assets/diagram-cloud-ransac.png)

*Blue: pick. Purple: plane and count. Green: keep the best. Grey: after 150 rounds, one last fit to the good points.*

How many rounds are enough? Say half the points are on the table:

```text
all three picks good:  0.5 x 0.5 x 0.5 = 0.125
one round fails:       1 - 0.125 = 0.875
35 rounds all fail:    0.875^35 = 0.009
```

So 35 rounds work more than 99 times in 100.

[![Three RANSAC rounds](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: the three picks. Green points: near the plane. The two blue planes miss, the green one is the table.*

![From depth image to table plane](../assets/diagram-cloud-pipeline.png)

*Yellow: the depth image. Purple: make points, thin them with small cubes, run RANSAC. Green: the table.*

![Least squares against RANSAC](../assets/fig-cloud-ransac.png)

*Blue: table points. Orange: the box and stray pixels. Left, from the side: the best fit (dashed) is 4.8 degrees off, RANSAC (solid) is on the table. Right: the image.*

<details><summary>The math (optional)</summary>

Least squares squares each distance, so far points pull hardest. If a share `w` of the points is good, `N = log(1 - p) / log(1 - w^3)` rounds succeed with chance `p`. For `p = 0.99`, `w = 0.88` needs 5 rounds and `w = 0.5` needs 35.

</details>

## Build It

```python
# points (0.01, 0, 0) and (0.03, 0, 0), cubes of 0.05 m -> one point (0.02, 0, 0)
def voxel_downsample(P, size) -> np.ndarray:
    key = np.floor(P / size).astype(np.int64)       # which cube each point is in
    _, inv, cnt = np.unique(key, axis=0, return_inverse=True, return_counts=True)
    out = np.zeros((len(cnt), 3))
    np.add.at(out, inv.reshape(-1), P)
    return out / cnt[:, None]

# ransac_iters(0.5) -> 35      half the points are good, 99% sure
def ransac_iters(inlier_frac, p_success=0.99, k=3) -> int:
    return int(np.ceil(np.log(1 - p_success) / np.log(1 - inlier_frac ** k)))

# points -> direction and distance of the plane, and which points lie on it
def ransac_plane(P, thr, iters, seed=0):
    if len(P) < 3:
        raise ValueError("need at least 3 points")
    rng, best = np.random.default_rng(seed), None
    for _ in range(iters):
        a, b, c = P[rng.choice(len(P), 3, replace=False)]   # three random points
        n = np.cross(b - a, c - a)
        if np.linalg.norm(n) < 1e-9:                        # all on one line: no plane
            continue
        n = n / np.linalg.norm(n)
        inl = np.abs((P - a) @ n) < thr                     # who is near this plane?
        if best is None or inl.sum() > best.sum():
            best = inl
    if best is None:
        raise ValueError("no valid plane sample found")
    n, d = fit_plane(P[best])                               # a last fit to the good points only
    return n, d, np.abs(P @ n - d) < thr
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/06-perception-and-calibration/03-depth-and-point-clouds -q
python3 phases/06-perception-and-calibration/03-depth-and-point-clouds/code/main.py
```

## Use It

Open3D, a 3D-data library, has `voxel_down_sample` and `segment_plane`.

Sources: [Open3D point cloud tutorial](https://www.open3d.org/docs/release/tutorial/geometry/pointcloud.html), checked for both functions.

## Ship It

`outputs/skill-plane-fit-check.md` checks how far stray points move a plane.

## Exercises

1. The heights are 1, 1, 1 and 9 cm. What does the average say, and what does RANSAC say?
2. 80% of the points are on the table. How often are all three picks good?
3. In `code/main.py` change `make_scene(1)` to `make_scene(1, flyers=0.5)`, so half the pixels are garbage. Which fit survives?

<details><summary>Answers</summary>

1. 12 / 4 = 3 cm. RANSAC says 1 cm, where three points agree.
2. 0.8 x 0.8 x 0.8 = 0.512, about every second round.
3. RANSAC, only 0.01 degrees off. The plain fit is 56.3 degrees off.

Site mission: no, one try is about 37 degrees off. Its three points were not all on the table, and no second try could beat it.

</details>
