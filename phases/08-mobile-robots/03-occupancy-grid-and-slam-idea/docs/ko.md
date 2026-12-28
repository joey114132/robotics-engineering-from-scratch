# Occupancy Grid와 SLAM의 발상 (Occupancy Grid and the SLAM Idea)

> 로봇이 레이저로 방 지도를 그리는 방법과 방향이 조금만 틀려도 지도가 망가지는 이유를 알아봅니다.

**유형:** 만들기   **선수 지식:** 08/01 차동 구동과 Odometry   **시간:** 약 15분

## 쉽게 말하면

로버가 방을 레이저 빔으로 재요. 빔은 처음 닿은 것에서 끝나요.
빔이 지나온 바닥은 비어 있고 끝난 자리는 장애물이며 그 뒤는 알 수 없어요. occupancy grid는 이런 단서를 작은 칸마다 모아요.

로버의 heading 추정이 step마다 더 틀어지면 장애물이 엉뚱한 칸에 그려져요. 그러면 스캔을 거듭할수록 지도가 번져요.

SLAM은 지금까지 만든 지도로 로버의 위치를 고쳐요.

## 핵심 용어

- **Scan**: 레이저 빔을 한 번 훑는 것입니다.
- **Occupancy grid**: 지도를 작은 칸으로 나누고 칸마다 "여기 무언가 있다"는 점수를 담은 것입니다.
- **Log-odds (`L`)**: 칸 하나의 증거 점수입니다. 양수면 막혀 있을 가능성이 높고 음수면 비어 있을 가능성이 높으며 0은 모른다는 뜻입니다.
- **SLAM**: 지도를 그리면서 동시에 그 위에서 자기 위치를 찾는 방법입니다.
- **Heading**: 로봇이 바라보는 방향입니다.
- **Drift**: step마다 쌓이는 작은 오차입니다.

## 문제

로봇이 방을 한 바퀴 돈 뒤의 지도를 상상해 보세요. 벽이 두 겹으로 비스듬히 그려지고 옆에 유령 방이 생깁니다. 스캐너는 멀쩡했고 로봇이 틀린 자리에서 스캔을 그렸을 뿐입니다.

## 개념

빔이 끝난 칸은 점수가 0.85 올라가고 빔이 지나간 칸은 0.4 내려갑니다. 세 번 스캔하면 이렇게 됩니다.

```text
벽 칸:       0.85 x 3 = 2.55   벽일 확률 93%
바닥 칸:    -0.4  x 3 = -1.2   벽일 확률 23%
못 본 칸:    0                 50%, 모름
```

![빔 하나의 갱신](../assets/diagram-beam-update.png)

*파랑은 로버에서 나온 빔입니다. 초록은 빔이 지나간 칸(Cells it crossed)이고 점수가 내려갑니다. 빨강은 빔이 끝난 칸(Cell where it ended)이고 점수가 올라갑니다. 회색은 그 뒤의 칸(Cells behind the hit)이고 그대로입니다.*

[![기둥이 자랍니다](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 기둥은 벽 칸의 점수이고 스캔할 때마다 자랍니다. 초록은 바닥 칸의 점수이고 점점 가라앉습니다.*

이 방법은 로버가 스캔한 자리를 알 때만 통합니다. 방향이 걸음마다 0.003 rad씩 어긋난다고 하겠습니다.

```text
200걸음 x 0.003 = 0.6 rad = 34도
벽이라고 표시한 칸 가운데 진짜 벽:
  어긋남 없음  89%
  어긋남 있음  41%
```

![지도 세 장](../assets/fig-grid-maps.png)

*검정은 벽, 흰색은 빈 곳, 회색은 모르는 곳입니다. 왼쪽은 실제 방(True room), 가운데는 자리를 알 때(Known poses), 오른쪽은 자리가 어긋날 때(Drifted poses)의 지도입니다. 파랑은 실제로 간 길(true path)이고 주황은 로버가 믿는 길(believed path)입니다.*

![벽 품질 곡선](../assets/fig-smear-curve.png)

*가로축은 한 바퀴 동안 쌓인 방향 오차(heading error)입니다. 오차가 커질수록 진짜 벽의 비율이 떨어집니다.*

![mapping과 자세의 루프](../assets/diagram-slam-loop.png)

*번호를 따라가세요. 노랑은 조금 틀린 자리(Pose from odometry)이고 보라는 스캔을 지도에 그리는 것입니다. 초록은 다음 스캔을 지도에 맞추어(Match the next scan) 자리를 고치는 것(Corrected pose)입니다. 이 고리가 SLAM입니다.*

<details><summary>The math (optional)</summary>

점수는 `L = log(p / (1 - p))`이고 `p = 1 - 1 / (1 + exp(L))`입니다. 점수를 더하는 것은 odds를 곱하는 것과 같습니다. `L`은 -5와 5 사이로 제한합니다. 그래야 의자를 옮겼을 때 지도에서 지울 수 있습니다.

</details>

## 만들기

```python
# one beam of 3 m from (5, 5): 12 squares go down by 0.4, the end square goes up by 0.85
def update(L, pose, r, angles, max_range=8.0):
    a = pose[2] + angles
    d = np.stack([np.cos(a), np.sin(a)], 1)
    t = np.arange(0.0, max_range, RES / 2)
    free = t[None, :] < (r - RES / 2)[:, None]
    fc = cell(pose[:2] + t[None, :, None] * d[:, None, :])[free]        # squares crossed
    oc = cell(pose[:2] + (r * (r < max_range - 1e-6))[:, None] * d)[r < max_range - 1e-6]  # end squares
    fi, oi = np.unique(fc[:, 1] * N + fc[:, 0]), np.unique(oc[:, 1] * N + oc[:, 0])
    L = L.copy().ravel()
    L[np.setdiff1d(fi, oi)] -= L_FREE
    L[oi] += L_OCC
    return np.clip(L, -L_MAX, L_MAX).reshape(N, N)

# score 0 -> 0.5,  2.55 -> 0.93,  -1.2 -> 0.23
def prob(L):
    return 1.0 - 1.0 / (1.0 + np.exp(L))

# 4 squares marked as wall, 3 of them real -> 0.75
def precision(L, world):
    occ = L > 0
    return float((occ & world).sum() / max(occ.sum(), 1))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/03-occupancy-grid-and-slam-idea -q
python3 phases/08-mobile-robots/03-occupancy-grid-and-slam-idea/code/main.py
```

## 실제 도구로 보기

Nav2는 로봇 내비게이션 패키지이고 이런 격자 지도를 읽고 저장합니다.

출처: Nav2 `nav2_map_server` README, github.com/ros-navigation/navigation2, 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-occupancy-grid-check.md`는 번지거나 두 겹이 된 지도의 원인을 찾는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 빔이 칸에서 끝나면 0.85를 더하고 지나가면 0.4를 뺍니다. 어떤 칸에서 빔 네 개가 끝나고 한 개가 지나갔습니다. 점수는 얼마일까요?
2. 상자가 있던 칸의 점수가 최댓값 5입니다. 상자를 치웠습니다. 한 번에 0.4씩 빼면 빔이 몇 번 지나가야 점수가 0 아래로 내려갈까요?
3. `code/main.py`에서 `sigma=0.03`을 `sigma=0.1`로 바꾸세요. 레이저의 잡음이 커집니다. 첫 줄은 어떻게 될까요?

<details><summary>정답</summary>

1. 4 x 0.85 - 0.4 = 3.0이고 거의 틀림없이 벽입니다.
2. 5 / 0.4 = 12.5이므로 13번입니다. 5라는 제한이 없으면 수백 번이 걸릴 수도 있습니다.
3. 표시한 칸이 206개에서 326개로 늘고 그 가운데 60%만 진짜입니다. 자리를 정확히 알아도 잡음이 벽을 두껍게 만듭니다.

사이트 미션: 0.62입니다. 한 바퀴를 다 돌아도 6도밖에 안 되는 오차인데 품질의 3분의 1 가까이가 사라집니다.

</details>
