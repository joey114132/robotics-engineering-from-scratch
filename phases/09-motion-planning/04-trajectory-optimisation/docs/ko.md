# 궤적 최적화 (Trajectory Optimisation)

> 지그재그 경로를 장애물에 다시 부딪히지 않게 부드럽게 펴서 로봇이 따라갈 수 있게 만드는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 09/03 충돌 검사   **시간:** 약 15분

## 쉽게 말하면

탐사 로봇의 경로는 출발점과 깃발에 고정된 waypoint 사슬이에요. 핀 두 개 사이에 팽팽하게 당겨 둔 고무줄 앞에 장애물이 놓여 있는 것과 같아요.
고무줄은 각 waypoint를 양옆 이웃을 잇는 직선 쪽으로 당겨요. 장애물은 가까이 온 waypoint를 바깥으로 밀어내요.

경로는 당기는 힘과 미는 힘이 균형을 이루는 곳에 멈춰요. 조금씩 옮기면 경로가 얼마나 나쁜지 나타내는 cost가 줄어요. 너무 크게 옮기면 오히려 늘어요.

## 핵심 용어

- **Waypoint**: 경로 위의 점 하나입니다. 경로는 이 점들의 사슬입니다.
- **Cost**: 경로가 얼마나 나쁜지 나타내는 숫자 하나입니다. 낮을수록 좋습니다.
- **Gradient**: cost가 가장 빨리 커지는 방향입니다. 반대쪽으로 한 걸음 가면 cost가 줄어듭니다.
- **Gradient descent**: gradient의 반대쪽으로 작은 걸음을 되풀이하는 방법입니다.
- **Penalty**: waypoint가 장애물에 너무 가까워지면 더해지는 추가 cost입니다.
- **Clearance**: 경로와 장애물 사이에 남겨 두는 여유 거리입니다.

## 문제

로봇 팔이 모든 장애물을 피하지만 지그재그인 경로를 따라간다고 상상해 보세요. 시간이 낭비되고 팔이 흔들립니다. 손으로 펴면 경로가 다시 장애물 안으로 들어갑니다.

## 개념

높이 0인 핀 두 개 사이에 waypoint 하나가 있습니다. 핀 사이에 반지름 1인 장애물이 있습니다. 여유 0.4를 더해서 높이가 1.4는 되어야 합니다. Waypoint는 장애물 안인 0.2에서 시작합니다.

```text
고무줄이 당김(아래):  2 x 0.2 - 0 - 0  = 0.4
장애물이 밂(위):      16 x (1.4 - 0.2) = 19.2

이동:  0.04 x (19.2 - 0.4) = 0.75
높이:  0.2 + 0.75 = 0.95
```

여기서 16은 미는 세기이고 0.04는 걸음 크기입니다.

이것을 되풀이하면 미는 힘은 줄고 당기는 힘은 커집니다. 1.24에서 둘이 같아집니다.

```text
당김:  2 x 1.2444          = 2.49
밂:    16 x (1.4 - 1.2444) = 2.49
```

![비용 루프](../assets/diagram-cost-loop.png)

*번호를 따라가세요. 파랑은 양 끝을 고정한 점들(Waypoints, ends pinned)입니다. 보라는 비용(Cost)과 비용이 커지는 쪽(Gradient)이고 초록은 반대쪽으로 한 걸음 옮기는 것(Step against it)입니다.*

![두 힘](../assets/diagram-two-forces.png)

*파랑은 이웃이 당기는 힘(Neighbours pull)입니다. 위쪽 빨강은 장애물(그림에서는 Cup)이 미는 힘입니다. 아래쪽 빨강은 걸음이 너무 큰 것(Step too big)입니다. 초록은 두 힘의 균형(Balance)입니다.*

[![당김과 밂](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*빨간 화살표는 당기는 힘과 미는 힘입니다. 어두운 원판은 장애물입니다. 파란 줄은 움직이는 중이고 초록 줄은 자리를 잡은 뒤입니다.*

![전후 비교](../assets/fig-before-after.png)

*주황은 처음 경로(before)이고 장애물 두 개를 지나갑니다. 초록은 4000걸음 뒤(after 4000 steps)입니다. 점선은 안전 여유(margin)입니다.*

<details><summary>The math (optional)</summary>

비용은 이웃한 점 사이 간격의 제곱을 더한 값의 절반에, 장애물에 너무 가까운 점마다 `8 (r + margin - d)^2`를 더한 값입니다. 그 기울기가 당김 `2 x_i - x_{i-1} - x_{i+1}`과 밂 `16 (r + margin - d)`입니다. 점만 검사하므로 두 점 사이의 구간은 장애물에 닿을 수 있습니다.

</details>

## 만들기

```python
# the point at height 0.2 above -> -18.8: the cost falls when it moves up
def grad(X, obstacles, ws=1.0, wo=8.0, margin=0.4):
    g = np.zeros_like(X)                                       # the two ends stay at 0
    g[1:-1] = ws * (2 * X[1:-1] - X[:-2] - X[2:])              # the band
    for c, r in obstacles:
        v = X[1:-1] - c
        d = np.linalg.norm(v, axis=1, keepdims=True)
        g[1:-1] -= 2 * wo * np.maximum(0.0, r + margin - d) * v / np.maximum(d, 1e-9)  # the obstacle
    return g

# the same point after 1 step -> height 0.95, after 8 steps -> 1.24
def optimise(X0, obstacles, iters=1000, lr=0.04, **w):
    X, hist = np.array(X0, float), []
    for _ in range(iters):
        X -= lr * grad(X, obstacles, **w)
        hist.append(cost(X, obstacles, **w)[0])
    return X, np.array(hist)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/09-motion-planning/04-trajectory-optimisation -q
python3 phases/09-motion-planning/04-trajectory-optimisation/code/main.py
```

## 실제 도구로 보기

이미 만들어진 SciPy 최적화 함수는 같은 cost와 gradient를 받고 테스트가 둘을 비교합니다.

출처는 [CHOMP, Ratliff 외 2009](https://www.ri.cmu.edu/pub_files/2009/5/icra09-chomp.pdf)이고 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-path-smoothing-check.md`는 다듬은 경로의 여유 거리, 양 끝, 걸음 크기를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 장애물이 없고 이웃의 높이가 0과 1입니다. Waypoint는 어디에 자리를 잡을까요?
2. Waypoint가 1.0에 있고 양쪽 이웃은 0에 있습니다. 장애물은 1.4를 원하고 모자란 만큼의 16배로 밉니다. 걸음 크기는 0.04입니다. 당김과 밂과 다음 높이를 계산해 보세요.
3. `code/main.py`에서 `iters=4000)`을 `iters=4000, lr=0.5)`로 바꾸세요. 걸음이 훨씬 커집니다. 마지막 cost는 얼마일까요?

<details><summary>정답</summary>

1. 가운데인 0.5입니다. 2 x 0.5 - 0 - 1 = 0이기 때문입니다.
2. 당김은 2.0이고 밂은 16 x 0.4 = 6.4입니다. 0.04 x 4.4 = 0.18만큼 움직여 1.18이 됩니다.
3. 2.83이 아니라 24584.77입니다. 걸음마다 지나치기 때문입니다.

사이트 미션: -0.657 m입니다. 미는 힘이 없으면 고무줄이 장애물을 그대로 지나갑니다.

</details>
