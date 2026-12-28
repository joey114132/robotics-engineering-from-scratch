# 시연으로부터의 모방 (Imitation from Demonstrations)

> 규칙을 쓰는 대신 예시를 보여 주면서 로봇을 가르치는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

작은 로버가 기둥을 돌아 목표까지 가야 하는데 규칙은 아무도 써 두지 않았어요. 사람이 로버를 몇 번 직접 몰면서 위치마다 어느 쪽으로 방향을 틀었는지 기록해요.

그러면 로버는 가장 가까운 기록들을 찾아 사람이 했던 대로 움직여요.

## 핵심 용어

- **Imitation learning**: 전문가가 일하는 예시를 로봇에게 보여 주며 가르치는 방법입니다.
- **Observation**: 로봇이 감지하는 것입니다. 여기서는 바닥 위 자기 위치입니다.
- **Action**: 로봇이 다음에 하는 일입니다. 여기서는 주행 방향입니다.
- **Policy**: 관측을 행동으로 바꾸는 규칙입니다.
- **Least squares**: 모델이 예시에서 최대한 덜 벗어나도록 수치를 고르는 방법입니다. 여기서는 직선 규칙 하나가 나옵니다.
- **Nearest neighbours**: 가장 가까운 예시의 행동을 그대로 따라 하거나 평균하는 방법입니다.

## 문제

작은 로버를 어느 시작 위치에서든 기둥을 돌아가게 하고 싶습니다. 규칙이나 reward(얼마나 잘했는지 알려 주는 점수)를 쓰는 데는 며칠이 걸립니다. 손으로 몇 번 몰아 보는 것은 쉽고 비용도 적게 듭니다.

## 개념

전문가가 기둥의 양쪽으로 지나갔습니다. 가운데 선 바로 왼쪽과 오른쪽에서 기록한 두 위치입니다.

```text
위치            앞으로    옆으로
왼쪽 0.1 m       0.51      +0.86
오른쪽 0.1 m     0.51      -0.86
평균             0.51       0.00
```

직선 규칙 하나는 두 위치를 모두 맞춰야 하므로 평균에 가까워지고 기둥으로 곧장 갑니다. 가장 가까운 예시 3개를 따라 하면 양쪽이 섞이지 않습니다. 가운데 선에서 왼쪽으로 0.1 m에 있는 로버의 가까이에는 "왼쪽" 예시만 있습니다.

```text
(0.80 + 0.83 + 0.67) / 3 = 0.77    왼쪽으로 감
```

![전문가가 운전하고 기록한 쌍으로 policy를 학습하는 과정](../assets/diagram-imitation-pipeline.png)

*번호를 따라가세요. 파랑은 전문가의 운전(Expert drives), 노랑은 위치와 조향의 기록(Record pairs)입니다. 보라는 규칙 맞추기(Fit a function)이고 초록은 혼자 달리는 로버(Rover drives by itself)입니다.*

![두 가지 규칙](../assets/diagram-imitation-fits.png)

*노랑은 같은 예시(Demos)입니다. 빨강은 직선 규칙 하나(one straight rule)이고 기둥에 부딪힙니다. 초록은 가까운 3개를 따라 한 결과(Copies one side)이고 돌아갑니다.*

![시연 횟수에 따른 두 방법의 성공률과 실제 경로](../assets/fig-imitation-success.png)

*파랑은 가까운 예시를 따라 하는 규칙(nearest-neighbours)이고 주황은 직선 규칙(linear)입니다. 왼쪽은 시연 수에 따른 성공률(success rate)이고 8번 실행의 평균입니다. 오른쪽은 시험 주행 세 번이고 점선은 전문가(expert)입니다.*

[![1개와 10개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑 로버는 파란 선 하나로 배웠고 기둥에 부딪힙니다. 초록 로버는 초록 선 열 개로 배웠고 호박색 목표에 닿습니다.*

<details><summary>The math (optional)</summary>

policy는 위치 `x`를 속도로 바꿉니다. Least squares는 `W x`와 전문가 속도의 차이를 제곱해 모두 더한 값이 가장 작아지는 행렬 `W`를 고릅니다. 실제 로봇은 두 규칙 대신 대개 신경망(크게 학습된 모델)을 씁니다.

</details>

## 만들기

```python
# 10 demonstrations -> 1200 saved spots X and 1200 moves A
def collect(rng, n_demos, policy=expert):
    runs = [rollout(policy, x0) for x0 in random_starts(rng, n_demos)]
    return np.vstack([r[0][:-1] for r in runs]), np.vstack([r[1] for r in runs])

# 10 drives, seed 0: at (-0.5, 0.1) the 3 closest moves average to (0.62, 0.77): forward and left
def fit_knn(X, A, k=3):
    def policy(x):
        idx = np.argsort(((X - x) ** 2).sum(1))[:k]   # the k closest saved spots
        return A[idx].mean(0)                         # average their moves
    return policy

# 10 drives, seed 0: at (-0.5, 0.1) the straight rule gives (0.99, -0.03): straight on
def fit_linear(X, A):
    feats = lambda x: np.append(x, 1.0)
    W, *_ = np.linalg.lstsq(np.array([feats(x) for x in X]), A, rcond=None)
    return lambda x: feats(x) @ W

# True only if the drive never enters the pillar's circle and ends within 0.1 m of the goal
def success(xs) -> bool:
    hit = (np.linalg.norm(xs - OBST, axis=1) < R_OBST).any()
    return bool(not hit and np.linalg.norm(xs[-1] - GOAL) < 0.1)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/01-imitation-from-demonstrations -q
python3 phases/13-learning-for-robots/01-imitation-from-demonstrations/code/main.py
```

## 실제 도구로 보기

테스트는 우리가 만든 이웃 탐색을 SciPy의 `cKDTree`와 대조합니다. 이 도구는 이미 만들어진 최근접 이웃 탐색기입니다.

출처: Ross, Gordon and Bagnell, arXiv:1011.0686(2026년 11월 9일 확인).

## 결과물

`outputs/skill-imitation-data-check.md`는 학습 전에 시연 데이터를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 가장 가까운 예시 3개가 옆으로 +0.9, +0.6, -0.3을 말합니다. 로버는 어떻게 움직일까요?
2. 한 번 달릴 때마다 위치 120개를 기록합니다. 열 번 달리면 쌍이 몇 개일까요?
3. `code/main.py`에서 `k=3):`을 `k=30):`으로 바꾸세요. 예시 30개를 평균하게 됩니다. 시연이 3개일 때 어떻게 될까요?

<details><summary>정답</summary>

1. 1.2 / 3 = +0.4입니다. 여전히 왼쪽이지만 위의 0.77에 비해 세기가 절반쯤입니다.
2. 10 x 120 = 1200개입니다.
3. 성공률이 0.92에서 0.7로 떨어집니다. 이웃 30개는 반대쪽 예시까지 닿으므로 왼쪽과 오른쪽이 다시 섞입니다.

사이트 미션: 시연 5개입니다. 2개는 0.55, 5개는 0.9, 20개는 1.0입니다.

</details>
