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

로봇은 이 방법으로 바퀴 기록에서 나온 추측을 스캐너가 실제로 본 것에 맞춰 바로잡습니다.

ICP는 새 점마다 가장 가까운 옛 점을 짝지은 뒤 새 스캔 전체를 밀고 돌려서 짝 사이를 가깝게 합니다. 짝 사이가 더는 가까워지지 않을 때까지 이것을 반복합니다.

![ICP 반복](../assets/diagram-icp-loop.png)

*짝짓고 옮기고 반복합니다.*

가깝게 시작하면 가장 가까운 점이 진짜 짝이라서 스캔이 맞물립니다. 멀리서 시작하면 가장 가까운 점이 엉뚱한 벽에 속해서 스캔이 갇힙니다.

[![가깝게 시작과 멀리 시작](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록은 자리를 잡습니다. 파랑은 엉뚱한 벽과 짝이 되어 갇힙니다.*

![큰 offset이 실패하는 이유](../assets/diagram-icp-failure.png)

*큰 어긋남은 점을 엉뚱한 벽과 짝짓습니다.*

![ICP를 네 장으로 본 모습](../assets/fig-icp-basin.png)

*작은 시작 오차에서는 괜찮고 큰 시작 오차에서는 갇힙니다.*

<details><summary>The math (optional)</summary>

두 점 집합의 중심을 각자의 평균에 맞춥니다.
짝지은 점들이 어떻게 겹치는지를 SVD(표준 행렬 도구)로 분해하면 가장 좋은 회전 `R`이 나옵니다.
거울상은 부호를 바로잡아 막습니다.
이동은 `t = q_mean - R p_mean`입니다.
점은 0.05 m 간격입니다.
0.2 rad 어긋나게 시작하면 가장 가까운 옛 점까지의 평균 거리가 0.39 m이고 12번 반복하면 0.016 m가 됩니다.
2.6 rad 어긋나게 시작하면 4.07 m이고 25번 반복해도 0.54 m에서 멈추며 스캔은 여전히 2.5 rad 틀어져 있습니다.
오차는 오르지 않습니다.
각 맞춤이 그때의 짝에서 최적이기 때문입니다.
이 방에서는 시작 회전이 약 65~70도까지는 결과가 좋고 100도에서는 local minimum에 빠집니다.
직선 벽 하나로는 벽을 따라 미끄러지는 이동을 정할 수 없습니다.

</details>

## 만들기

```python
def kabsch(P, Q):
    pc, qc = P.mean(0), Q.mean(0)
    U, _, Vt = np.linalg.svd((P - pc).T @ (Q - qc))
    D = np.diag([1.0, np.sign(np.linalg.det(Vt.T @ U.T))])
    R = Vt.T @ D @ U.T
    return R, qc - R @ pc

match = dst[nearest(cur, dst)]
dR, dt = kabsch(cur, match)
cur = cur @ dR.T + dt
```

`icp()`는 이것을 반복하고 전체 회전, 이동, 오차 기록을 돌려줍니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/05-icp-scan-matching -q
python3 phases/08-mobile-robots/05-icp-scan-matching/code/main.py
```

## 실제 도구로 보기

Open3D는 3D 라이브러리입니다. 여기에는 대략적인 시작 추측을 받는 완성된 ICP가 있습니다. `icp()`와 비교해 보세요.

출처는 Open3D의 ICP registration tutorial입니다(https://www.open3d.org/docs/latest/tutorial/pipelines/icp_registration.html, 2026년 11월 10일 확인).

## 결과물

`outputs/skill-icp-check.md`는 스캔 정합 단계의 나쁜 시작, 평평한 벽, 근거 없는 확신을 점검합니다.

## 연습 문제

1. `for` 반복문 위에 두 스캔의 노이즈를 넣으세요. 남는 간격은 두 배가 되지만 회전 0.2와 1.0은 여전히 맞춰집니다.

   ```python
   rng = np.random.default_rng(0)
   ref, cur = ref + rng.normal(0, 0.02, ref.shape), cur + rng.normal(0, 0.02, cur.shape)
   ```
2. `(0.2, 1.0, 2.6)`을 원하는 회전으로 바꾸고 ICP가 실패하는 곳을 찾으세요.
3. 벽 하나만 남기세요. `ROOM = np.array(...)` 안의 점 목록만 `[[0, 0], [6, 0]]`으로 바꾸고 회전은 `(0.2,)`만 쓰며 `icp` 뒤에 `print(t.round(2))`를 넣습니다. 옆 이동이 0.28이 아니라 -0.02로 틀립니다. 스캔이 벽을 따라 미끄러지기 때문입니다.
