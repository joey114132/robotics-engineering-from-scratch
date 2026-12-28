# Camera Calibration

> Learn how to measure a camera's own zoom and centre from a checkerboard and a few tilted photos.

**Type:** Build   **Prerequisites:** 06/01 Pinhole Camera   **Time:** ~15 minutes

## In Plain Words

A camera looks at a checkerboard. Every square has the same size and square corners, so squashed squares in the photo come from the board's tilt and the lens. Each new tilt is a fresh clue. Sliding the board adds no clue.

## Key Terms

- **Calibration**: measuring a camera's own numbers, such as zoom and centre, from a target you know.
- **Intrinsics (`K`)**: the matrix (a table of numbers) holding a camera's own zoom and centre values.
- **Homography (`H`)**: a 3x3 table of numbers that turns a spot on the flat board into a pixel.
- **Degenerate views**: views that repeat the same clue, so they cannot be solved.
- **Reprojection error**: how far corners projected with your numbers land from the corners seen.

## The Problem

A robot reaches for what its camera sees and misses by a few centimetres near the image edge. The datasheet's focal length is not your camera's, so measure it from a known target.

## The Concept

A square on the board is 0.06 m wide. Two cameras photograph it straight on:

```text
width in pixels = zoom x size / distance

zoom 620,  0.6 m away:   620 x 0.06 / 0.6 = 62
zoom 1240, 1.2 m away:  1240 x 0.06 / 1.2 = 62
```

The same photo, so it can't tell you the zoom. Now tilt the board: one edge comes 0.1 m closer, the other goes 0.1 m back.

```text
             near edge       far edge
zoom 620     0.5 m, 74 px    0.7 m, 53 px
zoom 1240    1.1 m, 68 px    1.3 m, 57 px
```

Now the photos differ. The tilt was the clue.

[![Slid and tilted boards](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green tilts each time: green ball, solved. Blue only slides: red cross, refused.*

![Which views work](../assets/diagram-calib-views.png)

*Red: sliding repeats a clue. Green: a new tilt adds one.*

A camera has four numbers to find: the zoom across and up (`fx`, `fy`) and the centre (`cx`, `cy`). Each new tilt gives two clues, so two tilts are enough. More photos average out the noise.

![Four linear steps](../assets/diagram-calib-steps.png)

*Blue: corners on the board. Yellow: the same corners in the photo. Purple: the maths. Green: the four numbers.*

![Error against pixel noise](../assets/fig-calib-noise.png)

*Orange: 3 photos. Blue: 10 photos, about half the error. Left: miss in pixels. Right: error of `fx` in percent. Dashed: the noise itself.*

<details><summary>The math (optional)</summary>

Each view gives `H = K [r1 r2 t]`, where `K` holds the four numbers. The board's edges `r1` and `r2` are perpendicular and equally long. With `B = K^-T K^-1` that means `h1' B h2 = 0` and `h1' B h1 = h2' B h2`: two equations per view.

</details>

## Build It

```python
# corners on the board (m) and in the photo (px) -> the 3x3 table H of this photo
def homography_dlt(XY, uv):
    Tx, Tu = _normalise(XY), _normalise(uv)         # rescale both, for a steadier fit
    a = (Tx @ np.vstack([XY.T, np.ones(len(XY))]))[:2].T
    b = (Tu @ np.vstack([uv.T, np.ones(len(uv))]))[:2].T
    A = []
    for (X, Y), (u, v) in zip(a, b):                # two rows per corner
        A += [[-X, -Y, -1, 0, 0, 0, u * X, u * Y, u], [0, 0, 0, -X, -Y, -1, v * X, v * Y, v]]
    H = np.linalg.svd(np.array(A))[2][-1].reshape(3, 3)
    H = np.linalg.inv(Tu) @ H @ Tx
    return H / np.linalg.norm(H)

# one H per photo -> {"fx": 620, "fy": 580, "cx": 330, "cy": 235} when the corners have no noise
def calibrate(Hs):
    A = np.array([r for H in Hs for r in (_v(H, 0, 1), _v(H, 0, 0) - _v(H, 1, 1))])   # two clues per photo
    _, s, Vt = np.linalg.svd(A)
    if len(Hs) < 2 or s[3] < 1e-6 * s[0]:           # the same clue again and again
        raise ValueError("degenerate views: need at least 2 distinct plane orientations")
    b = Vt[-1] * np.sign(Vt[-1][0])
    B11, B22, B13, B23, B33 = b
    cx, cy = -B13 / B11, -B23 / B22
    lam = B33 - B13 ** 2 / B11 - B23 ** 2 / B22
    if min(B11, B22, lam) <= 0:                     # numbers no real camera can have
        raise ValueError("ill-posed: noise too large for the number of views")
    return dict(fx=np.sqrt(lam / B11), fy=np.sqrt(lam / B22), cx=cx, cy=cy)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/06-perception-and-calibration/02-camera-calibration -q
python3 phases/06-perception-and-calibration/02-camera-calibration/code/main.py
```

## Use It

Compare with `cv2.calibrateCamera` on the same views.

Sources: the [OpenCV calibration tutorial](https://opencv24-python-tutorials.readthedocs.io/en/latest/py_tutorials/py_calib3d/py_calibration/py_calibration.html) (an older version) describes `cv2.calibrateCamera` and reprojection error.

## Ship It

`outputs/skill-intrinsics-calibration-check.md` reviews view diversity, error size and plausibility.

## Exercises

1. A square 0.05 m wide, 0.5 m away and straight on, is 60 pixels wide. What is the zoom?
2. You took 3 photos with 3 different tilts. How many clues is that, and is it enough?
3. In `code/main.py` change `make_views(K, 6, 0.5, 1)` to `make_views(K, 6, 0.5, 1, tilt=0)`, so every view only slides. What happens?

<details><summary>Answers</summary>

1. 60 x 0.5 / 0.05 = 600.
2. 3 x 2 = 6 clues for 4 numbers. Enough, and the extra two help against noise.
3. It stops with an error (`ill-posed`). No tilt, no answer.

Site mission: the error rises from 2.24 to 2.95 pixels. Fewer photos average out less noise.

</details>
