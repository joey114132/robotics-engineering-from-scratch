# 손-눈 보정 (Hand-Eye Calibration)

> 로봇 손에 달린 카메라의 위치를 찾는 법과 팔이 서로 다른 축으로 돌아야 하는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

카메라가 로봇 팔의 손에 고정되어 있어요. 팔은 카메라가 손의 어디에 있는지 알아야 하고 그것을 X라고 불러요.

손을 한 줄(축)이 아니라 여러 줄을 중심으로 돌려 보세요. 축이 하나면 그 줄을 따라 민 카메라도 똑같은 것을 보기 때문에 위치의 일부를 알 수 없어요.

## 핵심 용어

- **Hand-eye calibration**: 카메라가 로봇 손(gripper)의 어디에 붙어 있는지 찾는 일입니다.
- **Rotation axis**: 회전이 도는 중심선입니다.
- **Translation**: 돌림이 아니라 직선으로 옮기는 이동입니다.
- **Transform (`X`)**: gripper를 기준으로 카메라가 어느 쪽으로 돌아 있고 얼마나 떨어져 있는지입니다.
- **Spread**: 움직임의 축들이 서로 얼마나 다른 쪽을 가리키는지입니다. 경고 숫자는 두 번째 singular value를 첫 번째로 나눈 값이고, 축이 평행하면 0에 가까워집니다.

## 문제

로봇 손의 카메라가 앞의 컵을 보는데 gripper가 컵을 놓칩니다. 카메라가 어디에 달렸는지 모르기 때문입니다.

## 개념

손을 돌리면서 카메라가 어떻게 움직이는지 봅니다. 여기서 카메라의 자리가 나옵니다. 하지만 한 가지 회전으로는 모자랍니다.

```text
카메라는 회전축에서 0.05 m 떨어져 있음
수직축으로 90도 돌리면:
  높이 0.08의 카메라:  (0.05, 0)에서 (0, 0.05)
  높이 0.18의 카메라:  (0.05, 0)에서 (0, 0.05)
```

똑같이 움직여서 높이를 알 수 없습니다. 이번에는 카메라 쪽을 향한 수평축으로 90도 돌립니다.

```text
높이 0.08:  옆으로 0.08 m, 아래로 0.08 m
높이 0.18:  옆으로 0.18 m, 아래로 0.18 m
```

이제 둘이 다릅니다. 서로 다른 축 두 개 이상으로 돌려야 합니다.

[![팔이 도는 모습과 카메라 두 대](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*검은색은 진짜 카메라이고 파란색은 0.1 m 더 높은 카메라입니다. 팔이 수직축으로만 돌면 둘이 똑같은 원(점)을 그립니다.*

![손의 움직임과 카메라의 움직임이 이어지는 방식](../assets/diagram-handeye-setup.png)

*파랑은 관절로 잰 손의 움직임(Hand moves: motion A)입니다. 노랑은 카메라로 본 같은 움직임(Camera sees the same move as B)입니다. 빨강은 모르는 자리 X(where the camera sits on the hand)이고 보라는 셋을 잇는 규칙입니다.*

![먼저 회전, 그다음 이동](../assets/diagram-handeye-solve.png)

*파랑은 회전축(Rotation axes)입니다. 보라는 축을 나란히 맞춰 카메라가 돌아간 각도를 찾는 것(Line up the axes)이고 초록은 그다음에 자리를 찾는 것(t_X)입니다. 빨강은 축이 모두 평행할 때(All axes parallel)이고 각도와 자리의 일부를 알 수 없습니다.*

![축 spread에 따른 오차](../assets/fig-handeye-spread.png)

*왼쪽은 각도 오차(rotation error, 파랑, 도)와 자리 오차(translation error, 주황, mm)입니다. 축이 벌어질수록(spread) 둘 다 줄어듭니다. 오른쪽은 경고 숫자이고 0에 가까우면 로봇이 움직이기 전에 문제를 알려 줍니다.*

<details><summary>The math (optional)</summary>

규칙은 `A X = X B`입니다. 각도는 `log(R_A) = R_X log(R_B)`를 축 두 묶음을 나란히 맞추는 SVD로 풉니다. 자리는 `(R_A - I) t_X = R_X t_B - t_A`입니다. 모든 축이 `z`이면 `R_A - I`가 `z`를 0으로 보내므로 `t_X`를 `z` 쪽으로 옮겨도 식이 하나도 바뀌지 않습니다.

</details>

## 만들기

```python
# a quarter turn about z -> [0, 0, 1.57]      axis times angle, in rad
def log_rot(R):
    th = np.arccos(np.clip((np.trace(R) - 1) / 2, -1, 1))
    if th < 1e-12:
        return np.zeros(3)
    return th / (2 * np.sin(th)) * np.array([R[2, 1] - R[1, 2], R[0, 2] - R[2, 0], R[1, 0] - R[0, 1]])

# As: how the hand moved, Bs: how the camera moved -> X, and the warning numbers s
def solve_hand_eye(As, Bs):
    if len(As) < 2:
        raise ValueError("need at least 2 motions")
    alpha = np.array([log_rot(A[:3, :3]) for A in As])      # turn axes, seen by the joints
    beta = np.array([log_rot(B[:3, :3]) for B in Bs])       # the same axes, seen by the camera
    U, s, Vt = np.linalg.svd(alpha.T @ beta)                # line them up: the camera's turn
    R = U @ np.diag([1, 1, np.linalg.det(U @ Vt)]) @ Vt
    M = np.vstack([A[:3, :3] - np.eye(3) for A in As])      # then its place, by least squares
    y = np.concatenate([R @ B[:3, 3] - A[:3, 3] for A, B in zip(As, Bs)])
    return make_T(R, np.linalg.lstsq(M, y, rcond=None)[0]), s
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/06-perception-and-calibration/04-hand-eye-calibration -q
python3 phases/06-perception-and-calibration/04-hand-eye-calibration/code/main.py
```

## 실제 도구로 보기

컴퓨터 비전 라이브러리 OpenCV의 `cv2.calibrateHandEye`는 다섯 가지 방법을 제공하고 자세가 3개보다 훨씬 많아야 합니다.

출처: [OpenCV calibration module](https://docs.opencv.org/5.0/main_modules/calib.html)과 [OpenCV 3.4.20 calib3d reference](https://docs.opencv.org/3.4.20/d9/d0c/group__calib3d.html), 2026년 11월 9일 검색으로 찾았고 페이지를 직접 가져오려 하자 HTTP 403이 돌아왔습니다.

## 결과물

`outputs/skill-hand-eye-check.md`는 움직임의 축이 충분히 다양한지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 카메라가 축에서 0.1 m 떨어져 있습니다. 손이 그 축으로 반 바퀴 돕니다. 카메라는 몇 m 떨어진 곳으로 갈까요? 높이가 중요할까요?
2. 한 축으로 10번 돌렸습니다. 같은 축으로 10번 더 돌리면 도움이 될까요?
3. `code/main.py`에서 `spread, 0.2, 0.001`을 `spread, 0.0, 0.0`으로 바꿔서 노이즈를 없애세요. 어느 줄이 여전히 틀릴까요?

<details><summary>정답</summary>

1. 원을 가로질러 0.2 m입니다. 높이는 상관없습니다. 그래서 높이를 알 수 없습니다.
2. 아닙니다. 같은 단서를 되풀이합니다. 다른 축으로 한 번 돌리는 것이 더 낫습니다.
3. spread가 0인 첫 줄입니다. 여전히 136도와 121 mm만큼 틀립니다. 나머지 두 줄은 정확해집니다.

사이트 미션: spread 5에서 3.78도와 18.4 mm입니다. 2에서는 9.36도와 74.6 mm이고 0일 때의 136도보다 벌써 훨씬 낫습니다.

</details>
