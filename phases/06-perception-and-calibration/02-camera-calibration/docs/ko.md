# 카메라 캘리브레이션 (Camera Calibration)

> 체커보드와 기울여 찍은 몇 장의 사진으로 카메라 자신의 줌과 중심을 재는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 06/01 핀홀 카메라   **시간:** 약 15분

## 쉽게 말하면

카메라가 체커보드를 봐요. 칸은 모두 크기가 같고 모서리가 직각이라서 사진 속 칸이 찌그러져 보이는 것은 보드의 기울기와 렌즈 때문이에요.

기울기를 바꿀 때마다 새 단서가 돼요. 보드를 기울이지 않고 밀기만 하면 새 단서가 없어요.

## 핵심 용어

- **Calibration**: 아는 표적으로 줌이나 중심 같은 카메라 자신의 값을 재는 일입니다.
- **Intrinsics (`K`)**: 카메라 자신의 줌과 중심 값을 담은 matrix(숫자 표)입니다.
- **Homography (`H`)**: 평평한 보드 위의 한 지점을 pixel로 바꿔 주는 3x3 숫자 표입니다.
- **Degenerate views**: 같은 단서를 되풀이해서 풀 수 없는 시점들입니다.
- **Reprojection error**: 내 값으로 투영한 모서리가 실제로 본 모서리와 얼마나 떨어져 있는지입니다.

## 문제

로봇이 카메라로 본 것을 집으려는데 이미지 가장자리 근처에서 몇 센티미터 빗나갑니다. datasheet의 focal length는 내 카메라의 값이 아니므로 아는 표적으로 직접 재야 합니다.

## 개념

보드의 한 칸은 너비가 0.06 m입니다. 카메라 두 대가 이 칸을 정면에서 찍습니다.

```text
pixel 너비 = 줌 x 크기 / 거리

줌 620,  0.6 m 거리:   620 x 0.06 / 0.6 = 62
줌 1240, 1.2 m 거리:  1240 x 0.06 / 1.2 = 62
```

사진이 똑같아서 줌을 알 수 없습니다. 이제 보드를 기울입니다. 한쪽 끝은 0.1 m 가까워지고 반대쪽 끝은 0.1 m 멀어집니다.

```text
          가까운 끝       먼 끝
줌 620    0.5 m, 74 px    0.7 m, 53 px
줌 1240   1.1 m, 68 px    1.3 m, 57 px
```

이제 두 사진이 다릅니다. 기울기가 단서였습니다.

[![밀기만 한 보드와 기울인 보드](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록 보드는 매번 다르게 기울여서 풀립니다(초록 공). 파란 보드는 밀기만 해서 거부당합니다(빨간 십자).*

![어떤 시점이 통하는가](../assets/diagram-calib-views.png)

*빨강은 밀기만 한 것(Only slid)이고 같은 단서를 되풀이합니다(Same clue again). 초록은 매번 새로 기울인 것(Tilted a new way each time)이고 새 단서를 줍니다(New clue).*

카메라에서 찾을 숫자는 넷입니다. 가로와 세로의 줌(`fx`, `fy`)과 중심(`cx`, `cy`)입니다. 새로 기울일 때마다 단서가 2개 생기므로 두 번이면 됩니다. 사진이 더 많으면 노이즈가 평균으로 줄어듭니다.

![선형 네 단계](../assets/diagram-calib-steps.png)

*파랑은 보드 위의 모서리(Board corners)이고 노랑은 사진에서 찾은 같은 모서리(Corners found in each photo)입니다. 보라는 계산이고 초록은 찾아낸 숫자 넷(Read off fx, fy, cx, cy)입니다.*

![pixel 노이즈에 따른 오차](../assets/fig-calib-noise.png)

*주황은 사진 3장(3 views), 파랑은 10장(10 views)이고 오차가 절반쯤입니다. 왼쪽은 pixel로 빗나간 정도이고 오른쪽은 `fx`의 오차(error of fx, 퍼센트)입니다. 점선은 노이즈 자체의 크기(error = noise)입니다.*

<details><summary>The math (optional)</summary>

시점마다 `H = K [r1 r2 t]`가 나오고 `K`에 숫자 넷이 들어 있습니다. 보드의 두 변 `r1`과 `r2`는 직각이고 길이가 같습니다. `B = K^-T K^-1`이라고 하면 `h1' B h2 = 0`이고 `h1' B h1 = h2' B h2`입니다. 시점 하나에 식이 두 개입니다.

</details>

## 만들기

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

## 실제 도구로 보기

같은 시점들에서 `cv2.calibrateCamera`와 비교해 보세요.

출처: [OpenCV calibration tutorial](https://opencv24-python-tutorials.readthedocs.io/en/latest/py_tutorials/py_calib3d/py_calibration/py_calibration.html)(옛 버전)은 `cv2.calibrateCamera`와 reprojection 오차를 설명합니다.

## 결과물

`outputs/skill-intrinsics-calibration-check.md`는 시점이 충분히 다양한지, 오차는 얼마나 큰지, 결과가 말이 되는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 너비 0.05 m인 칸이 0.5 m 앞에서 정면으로 60 pixel로 보입니다. 줌은 얼마일까요?
2. 서로 다르게 기울인 사진을 3장 찍었습니다. 단서는 몇 개이고 충분할까요?
3. `code/main.py`에서 `make_views(K, 6, 0.5, 1)`을 `make_views(K, 6, 0.5, 1, tilt=0)`으로 바꿔서 모든 시점을 밀기만 하게 하세요. 어떻게 될까요?

<details><summary>정답</summary>

1. 60 x 0.5 / 0.05 = 600입니다.
2. 3 x 2 = 6개이고 찾을 숫자는 4개라서 충분합니다. 남는 2개는 노이즈를 줄여 줍니다.
3. 오류(`ill-posed`)를 내고 멈춥니다. 기울이지 않으면 답이 없습니다.

사이트 미션: 오차가 2.24 pixel에서 2.95 pixel로 커집니다. 사진이 적으면 노이즈가 덜 줄어듭니다.

</details>
