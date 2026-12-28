# depth와 점군 (Depth and Point Clouds)

> 상자와 엉뚱한 점이 섞인 지저분한 3D 스캔에서도 로봇이 평평한 테이블을 찾는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 06/01 핀홀 카메라   **시간:** 약 15분

## 쉽게 말하면

depth 카메라가 상자가 놓인 테이블을 내려다봐요. 팔은 블록을 수평으로 내려놓으려고 테이블의 평면이 필요해요.

모든 점을 똑같이 세는 best-fit 규칙은 상자 쪽으로 끌려가서 기울어요. RANSAC은 무작위 세 점으로 평면을 여러 번 만들어 보고 가장 많은 점이 동의하는 평면을 골라요. 그 평면이 테이블이에요.

## 핵심 용어

- **Depth image**: 픽셀마다 색 대신 거리를 담은 사진입니다.
- **Point cloud**: 3D 점의 모음입니다. 여기서는 depth 픽셀마다 3D 점으로 되돌려서 만듭니다.
- **Voxel grid**: 공간을 작은 정육면체로 나눈 것입니다. 정육면체마다 평균 점 하나만 남기면 점이 줄어듭니다.
- **Least squares**: 모든 점이 평면을 당기는 best-fit 규칙입니다. 멀리 있는 점이 가장 세게 당깁니다.
- **RANSAC**: 무작위 점으로 평면을 여러 번 만들어 보고 가까운 점이 가장 많은 평면을 고르는 방법입니다. 절반이 나쁜 점이면 35번 뽑을 때 99% 확률로 깨끗한 세 점이 한 번은 나옵니다.
- **Inlier**: 평면 위에 있다고 볼 만큼 평면에 가까운 점입니다.

## 문제

로봇이 depth 카메라로 본 테이블에 블록을 놓는데 블록이 기웁니다. 상자와 엉뚱한 픽셀 때문에 계산한 테이블 평면이 몇 도 틀어졌기 때문입니다.

## 개념

먼저 높이만 봅니다. 점 네 개는 테이블 위에 있고 하나는 20 cm 높이의 상자 위에 있습니다.

```text
높이(cm): 0, 0, 0, 0, 20

평균:        20 / 5 = 4 cm, 아무것도 안 닿음
0으로 시도:  점 4개가 동의, 남김
20으로 시도: 점 1개가 동의
```

RANSAC은 이 일을 평면으로 합니다. 무작위 점 세 개를 뽑아 평면을 만들고 가까운 점을 셉니다.

![RANSAC 한 회차](../assets/diagram-cloud-ransac.png)

*번호를 따라가세요. 파랑은 점 세 개 뽑기(Pick 3 random points)입니다. 보라는 평면을 만들고 가까운 점을 세는 것(Count points near the plane)입니다. 초록은 가장 좋은 것을 남기는 것(Best so far? Keep it)입니다. 회색은 150회차 뒤에 좋은 점만으로 마지막에 한 번 더 맞추는 것(refit on inliers)입니다.*

몇 번이면 충분할까요? 점의 절반이 테이블 위에 있다고 하겠습니다.

```text
세 점 모두 좋음:   0.5 x 0.5 x 0.5 = 0.125
한 번 실패:        1 - 0.125 = 0.875
35번 모두 실패:    0.875^35 = 0.009
```

35번이면 100번에 99번 넘게 성공합니다.

[![RANSAC 세 회차](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색은 뽑은 점 세 개이고 초록 점은 평면에 가까운 점입니다. 파란 평면 둘은 빗나갔고 초록 평면이 테이블입니다.*

![depth 이미지에서 테이블 평면까지](../assets/diagram-cloud-pipeline.png)

*번호를 따라가세요. 노랑은 depth 이미지(Depth image)입니다. 보라는 점으로 바꾸고(Unproject) 작은 정육면체로 솎고(Voxel grid) RANSAC을 돌리는 것입니다. 초록은 찾아낸 테이블 평면(Table plane)입니다.*

![최소제곱과 RANSAC](../assets/fig-cloud-ransac.png)

*파랑은 테이블의 점(RANSAC inliers)이고 주황은 상자와 엉뚱한 픽셀(outliers)입니다. 왼쪽은 옆에서 본 모습입니다. 평범한 fit(least squares, 점선)은 4.8도 틀어졌고 RANSAC(실선)은 테이블 위에 있습니다. 오른쪽은 이미지입니다.*

<details><summary>The math (optional)</summary>

최소제곱은 거리를 제곱하므로 먼 점이 가장 세게 당깁니다. 좋은 점의 비율이 `w`이면 `N = log(1 - p) / log(1 - w^3)`번으로 확률 `p`만큼 성공합니다. `p = 0.99`일 때 `w = 0.88`은 5번, `w = 0.5`는 35번이 필요합니다.

</details>

## 만들기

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

## 실제 도구로 보기

3D 데이터 라이브러리 Open3D에는 `voxel_down_sample`과 `segment_plane`이 있습니다.

출처: [Open3D point cloud tutorial](https://www.open3d.org/docs/release/tutorial/geometry/pointcloud.html), 두 함수를 확인했습니다.

## 결과물

`outputs/skill-plane-fit-check.md`는 엉뚱한 점이 평면을 얼마나 움직이는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 높이가 1, 1, 1, 9 cm입니다. 평균은 얼마이고 RANSAC의 답은 얼마일까요?
2. 점의 80%가 테이블 위에 있습니다. 세 점이 모두 좋을 확률은 얼마일까요?
3. `code/main.py`에서 `make_scene(1)`을 `make_scene(1, flyers=0.5)`로 바꿔서 픽셀의 절반을 엉뚱한 값으로 만드세요. 어느 쪽이 버틸까요?

<details><summary>정답</summary>

1. 12 / 4 = 3 cm입니다. RANSAC은 점 세 개가 동의하는 1 cm라고 답합니다.
2. 0.8 x 0.8 x 0.8 = 0.512이고 두 번에 한 번쯤입니다.
3. RANSAC이 버티고 0.01도만 틀립니다. 평범한 fit은 56.3도 틀립니다.

사이트 미션: 아닙니다. 한 번만 시도하면 약 37도 틀립니다. 뽑은 세 점이 모두 테이블 위에 있지는 않았고 그것을 이길 두 번째 시도도 없었습니다.

</details>
