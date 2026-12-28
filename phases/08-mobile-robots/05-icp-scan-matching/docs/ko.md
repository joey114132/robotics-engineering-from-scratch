# ICP 스캔 정합 (Scan Matching with ICP)

> 로봇이 같은 방을 찍은 레이저 스캔 두 장을 겹쳐서 얼마나 움직였는지 알아내는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 08/01 차동 구동과 Odometry   **시간:** 약 15분

## 쉽게 말하면

로버가 L자 방을 스캔해서 벽을 따라 점을 얻어요. 조금 움직인 뒤 다시 스캔하면 새 점들이 옛 점들과 겹치지 않아요.
ICP는 새 점마다 가장 가까운 옛 점을 짝지어요. 그다음 새 점 전체를 밀고 돌려서 짝 사이의 틈을 줄이고 이 과정을 되풀이해요.

두 번째 스캔이 멀리서 시작하면 가장 가까운 점이 엉뚱한 벽에 속해요. 그러면 구한 이동이 틀려요.

## 핵심 용어

- **ICP**: iterative closest point입니다. 가까운 점끼리 짝짓고 이동을 맞추는 일을 반복합니다.
- **Rigid move**: 모양을 늘이거나 구부리지 않고 돌리고 밀기만 하는 움직임입니다.
- **Nearest neighbour**: 다른 스캔에서 가장 가까운 점입니다.

- **Local minimum**: 작은 움직임으로는 오차가 더 줄지 않는 막다른 곳입니다. 답이 틀렸는데도 더는 줄지 않습니다.

## 문제

로봇이 방을 스캔하고 조금 움직인 뒤 다시 스캔한다고 상상해 보세요. 바퀴 기록은 점점 어긋나기 때문에 점 구름 두 장만으로 실제 이동을 알아내고 싶습니다.

## 개념

한 줄 위의 1, 2, 3 m에 옛 벽 점 세 개가 있습니다. 새 점이 가까이에서 시작하면 이렇게 됩니다.

```text
새 점:            1.2   2.2   3.2
가장 가까운 점:   1     2     3
차이:            -0.2  -0.2  -0.2
이동: 평균인 -0.2.  꼭 맞음
```

이번에는 더 멀리서 시작합니다. 옳은 이동은 -0.7입니다.

```text
새 점:            1.7   2.7   3.7
가장 가까운 점:   2     3     3    틀린 짝
차이:             0.3   0.3  -0.7
이동: -0.1 / 3 = -0.03.  다음부터 멈춤
```

방에서는 ICP가 미는 것에 더해 스캔을 돌리기도 합니다. 직선 벽 하나만 보이면 벽을 따라 얼마나 미끄러졌는지는 알 수 없습니다.

![ICP 반복](../assets/diagram-icp-loop.png)

*번호를 따라가세요. 노랑은 스캔 두 장(Two scans)입니다. 보라는 짝을 짓고(Pair) 이동을 맞추는 것(Fit)이고 파랑은 옮기는 것(Move)입니다. 회색은 오차가 아직 줄어드는지(Error still falling?) 묻습니다. 초록은 끝(Done)입니다.*

[![가깝게 시작과 멀리 시작](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록은 0.2 rad 틀어져 시작해서 벽에 딱 붙습니다. 파랑은 2.6 rad 틀어져 시작해서 틀린 자리에 갇힙니다.*

![큰 offset이 실패하는 이유](../assets/diagram-icp-failure.png)

*번호를 따라가세요. 빨강은 먼 시작(Scan starts far off)과 틀린 짝(not the true twin)입니다. 보라는 그 틀린 짝에 가장 잘 맞는 이동입니다. 노랑은 갇힌 상태(Stuck)이고 오차가 0.54 m로 남습니다.*

![ICP를 네 장으로 본 모습](../assets/fig-icp-basin.png)

*회색은 첫 스캔(reference scan)이고 주황은 두 번째 스캔(moving scan)입니다. 오른쪽 아래에서 시작 각도가 70도쯤을 넘으면 오차가 갑자기 뜁니다.*

<details><summary>The math (optional)</summary>

두 점 묶음에서 각자의 평균을 뺍니다. 짝지은 점의 SVD가 가장 좋은 회전 `R`을 주고 부호를 고쳐서 거울상을 막습니다. 이동은 `t = q_mean - R p_mean`입니다. 어느 차례에도 오차가 커지지 않지만 틀린 답에서 멈출 수 있습니다.

</details>

## 만들기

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

## 실제 도구로 보기

Open3D는 3D 라이브러리입니다. 여기에는 대략적인 시작 추측을 받는 완성된 ICP가 있습니다. 시작 추측으로는 바퀴 기록을 쓸 수 있습니다.

출처는 Open3D의 ICP registration tutorial입니다(https://www.open3d.org/docs/latest/tutorial/pipelines/icp_registration.html, 2026년 11월 10일 확인).

## 결과물

`outputs/skill-icp-check.md`는 스캔 정합에서 나쁜 시작, 평평한 벽, 근거 없는 확신을 찾는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 옛 점은 1, 2, 3에 있고 새 점이 1.4, 2.4, 3.4에 있습니다. 첫 이동은 얼마이고 맞는 이동일까요?
2. 옛 점은 그대로이고 새 점이 1.9, 2.9, 3.9에 있습니다. 첫 이동은 얼마일까요?
3. `code/main.py`에서 `[0.3, -0.2]`를 `[1.3, -0.2]`로 바꾸세요. 1 m 더 밀린 채 시작합니다. 회전 0.2와 1.0은 그래도 맞을까요?

<details><summary>정답</summary>

1. 가장 가까운 점이 1, 2, 3이므로 -0.4이고 맞는 이동입니다.
2. 가장 가까운 점이 2, 3, 3입니다. (0.1 + 0.1 - 0.9) / 3 = -0.23이고 -0.9가 아닙니다. 1.67에서 멈추고 계속 틀립니다.
3. 네. 둘 다 0.016 m로 끝납니다. 다만 16번과 30번으로 더 오래 걸립니다.

사이트 미션: 1.4가 처음으로 실패하고 0.601 m가 남습니다. 1.0과 1.2는 0.016 m로 끝납니다.

</details>
