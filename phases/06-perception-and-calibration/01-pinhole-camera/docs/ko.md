# 핀홀 카메라 (Pinhole Camera)

> 카메라가 컵의 방향은 알려 주지만 거리는 알려 주지 않는 이유와 그 대가를 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

카메라가 벽 앞에 놓인 컵을 봐요. 컵 가장자리와 벽의 한 점은 같은 시선 위에 있어서 같은 pixel에 찍혀요. pixel은 방향만 알려 주고 거리는 알려 주지 않아요.

그 pixel에 벽의 depth를 쓰면 로봇 팔이 컵을 지나쳐 버려요.

## 핵심 용어

- **Pixel**: 카메라 이미지의 점 하나입니다.
- **Depth (`z`)**: 카메라 앞에서 점까지의 거리입니다.
- **Ray**: pixel을 지나는 시선입니다. 그 위의 모든 점이 같은 pixel에 찍힙니다.
- **Focal length (`fx, fy`)**: 렌즈가 가로와 세로로 얼마나 확대하는지입니다.
- **Principal point (`cx, cy`)**: 카메라의 중심선이 닿는 pixel입니다.
- **Projection**: 3D 점을 pixel로 바꾸는 일입니다.

## 문제

카메라가 컵을 보는데 gripper는 몇 센티미터 옆에서 닫힙니다. depth 값이 가장자리 뒤의 벽에서 왔기 때문입니다.

## 개념

카메라의 `fx`는 600이고 중심은 pixel 320입니다. 어떤 점이 오른쪽으로 0.2 m 떨어져 있습니다.

```text
1 m 앞:  320 + 600 x 0.2 / 1 = 440
2 m 앞:  320 + 600 x 0.2 / 2 = 380
```

이제 거꾸로 pixel에서 점을 구합니다. 컵 가장자리는 pixel 520에 있으니 중심에서 오른쪽으로 520 - 320 = 200 pixel입니다.

```text
가장자리의 depth: 200 x 1.00 / 600 = 0.33 m
벽의 depth:       200 x 1.15 / 600 = 0.38 m

0.38 - 0.33 = 0.05 m, 컵 옆으로 빗나감
```

pixel은 하나인데 depth가 둘이면 자리도 둘입니다. pixel은 시선 하나일 뿐입니다.

![pixel로 projection하고 depth로 되돌리기](../assets/diagram-pinhole-pipeline.png)

*파랑은 실제 점인 컵 가장자리(Cup rim)입니다. 보라는 pixel을 구하는 계산(project)과 되돌리는 계산(Unproject)입니다. 노랑은 센서에서 오는 depth(Depth z from the sensor)입니다. 초록은 되찾은 점이고 depth가 맞을 때만 맞습니다(only if z is right).*

![잘못된 depth를 읽는 두 가지 경우](../assets/diagram-pinhole-failure.png)

*파랑은 컵 가장자리의 pixel입니다. 빨강은 벽의 depth(Wall's depth)를 써서 5 cm 빗나간 것(miss)이고 초록은 가장자리의 depth(Rim's depth)를 써서 컵을 잡은 것(grasp)입니다.*

[![depth가 너무 큰 컵 두 개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*위에서 본 모습입니다. 초록 공은 맞는 점이고 파란 공은 벽의 depth를 쓴 점입니다. 카메라 정면에 있는 컵의 점은 뒤로만 밀립니다. 가장자리 컵의 점은 옆으로도 5 cm 밀립니다.*

![거리와 pixel 위치에 따른 오차](../assets/fig-pinhole-error.png)

*왼쪽에서 depth가 1% 틀린 것(1% depth error, 주황)은 pixel이 반 칸 틀린 것(0.5 px pixel error, 파랑)보다 훨씬 큰 오차를 냅니다. 오른쪽은 depth를 똑같이 틀려도 이미지 가장자리로 갈수록 옆으로 더 많이 밀리는 모습(sideways error)입니다.*

<details><summary>The math (optional)</summary>

`x`가 오른쪽, `y`가 아래, `z`가 앞이면 `u = fx*x/z + cx`이고 `v = fy*y/z + cy`입니다(`fx, fy`의 단위는 pixel). pixel 오차 `du`는 점을 옆으로 `z*du/fx`만큼 옮깁니다. depth 오차 `dz`는 `dz*(u-cx)/fx`만큼 옮기고 중심에서는 0입니다.

</details>

## 만들기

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

## 실제 도구로 보기

같은 점에서 `project`를 컴퓨터 비전 라이브러리 OpenCV의 `cv2.projectPoints`와 비교해 보세요.

출처: [OpenCV calibration tutorial](https://opencv24-python-tutorials.readthedocs.io/en/latest/py_tutorials/py_calib3d/py_calibration/py_calibration.html)(옛 버전)은 reprojection 오차에 `cv2.projectPoints`를 씁니다.

## 결과물

`outputs/skill-pixel-depth-check.md`는 pixel과 depth가 같은 표면에 속하는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 같은 카메라입니다. 어떤 점이 오른쪽으로 0.1 m, 앞으로 2 m 떨어져 있습니다. 몇 번 pixel에 찍힐까요?
2. 컵은 이제 2 m 앞에 있고 여전히 pixel 520에 보입니다. 뒤의 벽은 2.15 m에 있습니다. 손은 컵에서 몇 m 옆에서 닫힐까요?
3. 아래 명령은 pixel `520`에서 depth를 0.15 m 틀리면 점이 옆으로 몇 m 밀리는지 출력합니다. `520`을 `320`으로 바꿔 보세요.

```bash
(cd phases/06-perception-and-calibration/01-pinhole-camera/code && python3 -c "from main import *; print(lateral_from_depth_error(520, 0.15, 600, 320))")
```

<details><summary>정답</summary>

1. 320 + 600 x 0.1 / 2 = 350입니다.
2. 200 x 2.15 / 600 - 200 x 2 / 600 = 0.72 - 0.67 = 0.05 m입니다. 거리가 아니라 실수의 크기만 중요합니다.
3. 0.05에서 0.0으로 줄어듭니다. 중심에서는 depth가 틀려도 점이 뒤로만 밀립니다.

사이트 미션: 거의 줄지 않습니다. 4 m에서 오차가 43.3 mm에서 42.2 mm로 바뀔 뿐이라서 더 큰 악당은 depth 오차입니다.

</details>
