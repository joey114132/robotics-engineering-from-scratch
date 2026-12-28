# Pinhole Camera

> Learn why a camera gives the direction of a cup but not its distance, and what that costs.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A camera sees a cup in front of a wall. The cup's rim and a spot on the wall lie on one line of sight, so they share a pixel. A pixel gives a direction, not a distance. If the code takes the wall's depth for that pixel, the arm reaches past the cup.

## Key Terms

- **Pixel**: one dot of a camera image.
- **Depth (`z`)**: how far a point is in front of the camera.
- **Ray**: the line of sight through a pixel. Every point on it lands on that pixel.
- **Focal length (`fx, fy`)**: how strongly the lens zooms in, across and up.
- **Principal point (`cx, cy`)**: the pixel where the camera's centre line lands.
- **Projection**: turning a 3D point into a pixel.

## The Problem

A camera sees a cup, yet the gripper closes a few centimetres to the side. The depth came from the wall behind the rim.

## The Concept

A camera has `fx` = 600 and its centre at pixel 320. A point is 0.2 m to the right:

```text
1 m ahead:  320 + 600 x 0.2 / 1 = 440
2 m ahead:  320 + 600 x 0.2 / 2 = 380
```

Now go back, from a pixel to a point. The cup's rim is at pixel 520, so 520 - 320 = 200 right of the centre:

```text
the rim's depth:   200 x 1.00 / 600 = 0.33 m
the wall's depth:  200 x 1.15 / 600 = 0.38 m

0.38 - 0.33 = 0.05 m beside the cup
```

One pixel, two depths, two places.

![Project to a pixel, unproject with depth](../assets/diagram-pinhole-pipeline.png)

*Blue: the real point. Purple: the two calculations. Yellow: the depth sensor. Green: the point again, if the depth is right.*

![Two ways to read the wrong depth](../assets/diagram-pinhole-failure.png)

*Blue: the pixel. Red: the wall's depth, a miss. Green: the rim's depth, a grasp.*

[![Two cups, depth too large](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*From above. Green: the right points. Blue: the points with the wall's depth. The straight-ahead cup's slides back; the edge cup's also goes 5 cm sideways.*

![Error against distance and offset](../assets/fig-pinhole-error.png)

*Left: a depth 1% wrong (orange) costs far more than half a pixel (blue). Right: a wrong depth costs more near the edge.*

<details><summary>The math (optional)</summary>

With `x` right, `y` down and `z` forward, `u = fx*x/z + cx` and `v = fy*y/z + cy` (`fx, fy` in pixels). A pixel error `du` moves the point sideways by `z*du/fx`. A depth error `dz` moves it by `dz*(u-cx)/fx`, which is zero at the centre.

</details>

## Build It

```python
# a point 0.2 m right and 1 m ahead -> pixel (440, 240), and 2 m ahead -> (380, 240)
def project(P, fx, fy, cx, cy) -> np.ndarray:
    P = np.atleast_2d(np.asarray(P, float))
    if np.any(P[:, 2] <= 0):
        raise ValueError("point is behind the camera (z <= 0)")
    return np.stack([fx * P[:, 0] / P[:, 2] + cx, fy * P[:, 1] / P[:, 2] + cy], axis=1)

# pixel (520, 240) with depth 1.00 -> (0.33, 0, 1.00), with depth 1.15 -> (0.38, 0, 1.15)
def unproject(uv, z, fx, fy, cx, cy) -> np.ndarray:
    uv, z = np.atleast_2d(np.asarray(uv, float)), np.asarray(z, float).reshape(-1)
    return np.stack([(uv[:, 0] - cx) * z / fx, (uv[:, 1] - cy) * z / fy, z], axis=1)

# pixel (520, 240), z = 1, depth 0.01 m too far, pixel 0.5 off -> total 0.0108 m
def position_error(uv, z, dz, du, fx, fy, cx, cy) -> dict:
    uv = np.asarray(uv, float)
    good = unproject(uv, z, fx, fy, cx, cy)[0]
    bad = unproject(uv + [du, 0.0], z + dz, fx, fy, cx, cy)[0]
    d = bad - good
    return {"total": float(np.linalg.norm(d)), "lateral": float(np.linalg.norm(d[:2])), "delta": d}

# lateral_from_depth_error(520, 0.15, 600, 320) -> 0.05    metres sideways
def lateral_from_depth_error(u, dz, fx, cx) -> float:
    return abs(dz * (u - cx) / fx)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/06-perception-and-calibration/01-pinhole-camera -q
python3 phases/06-perception-and-calibration/01-pinhole-camera/code/main.py
```

## Use It

Compare `project` with `cv2.projectPoints` from OpenCV, a computer-vision library.

Sources: the [OpenCV calibration tutorial](https://opencv24-python-tutorials.readthedocs.io/en/latest/py_tutorials/py_calib3d/py_calibration/py_calibration.html) (an older version) uses `cv2.projectPoints` for reprojection error.

## Ship It

`outputs/skill-pixel-depth-check.md` checks that a pixel and its depth belong to the same surface.

## Exercises

1. The same camera. A point is 0.1 m to the right and 2 m ahead. At which pixel is it?
2. The cup is now 2 m away, still at pixel 520, the wall at 2.15 m. How far beside the cup does the hand close?
3. This prints how far a 0.15 m depth mistake moves the point sideways at pixel `520`. Change `520` to `320`.

```bash
(cd phases/06-perception-and-calibration/01-pinhole-camera/code && python3 -c "from main import *; print(lateral_from_depth_error(520, 0.15, 600, 320))")
```

<details><summary>Answers</summary>

1. 320 + 600 x 0.1 / 2 = 350.
2. 200 x 2.15 / 600 - 200 x 2 / 600 = 0.72 - 0.67 = 0.05 m. Only the size of the mistake counts, not the distance.
3. From 0.05 to 0.0. At the centre a wrong depth only moves the point back.

Site mission: barely. At 4 m the error goes from 43.3 to 42.2 mm, so the depth error is the villain.

</details>
