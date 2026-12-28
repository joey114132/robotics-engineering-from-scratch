# 행동 복제의 함정 (Behaviour Cloning Pitfalls)

> 전문가를 따라 하는 로봇이 처음엔 잘하다가 점점 벗어나는 이유와 고치는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 13/01 시연으로부터의 모방   **시간:** 약 15분

## 쉽게 말하면

로버가 흔들림 없는 깨끗한 주행만 보고 기둥을 돌아가는 법을 배워요. 덜컹거려서 한 번 밀리면 그 주행들이 가 본 적 없는 곳에 서게 돼요. 거기서는 조향이 엉터리 짐작에 가까워져요.

DAgger는 로버가 먼저 달려 보게 해요. 그러면 전문가가 로버가 실제로 간 위치마다 했어야 할 움직임을 표시하고 로버는 그 예시로 다시 배워요.

## 핵심 용어

- **Behaviour cloning**: 기록된 위치에서 전문가의 행동을 따라 해서 policy를 학습시키는 방법입니다.
- **Compounding error**: 작은 실수가 낯선 위치로 이어지고 거기서 더 큰 실수가 나는 현상입니다.
- **Rollout**: 시작 위치에서 policy를 한 번 시험 주행해 보는 것입니다.
- **Learner**: 학습 중인 policy입니다.
- **DAgger**: learner가 달리면 전문가가 learner가 닿은 위치마다 맞는 움직임을 표시합니다. 그 표시를 학습 데이터에 합칩니다.

## 문제

내 운전을 따라 배운 로버가 저장된 시연에서는 점수가 좋지만 바닥에서는 경로를 벗어납니다. 학습은 내가 지나간 위치만 확인했기 때문입니다.

## 개념

100걸음짜리 주행의 3번째 걸음에서 바퀴가 한 번 미끄러집니다. 잘못된 걸음은 모두 몇 개일까요?

```text
제자리로 돌아올 줄 알면:    1
끝까지 돌아오지 못하면:     98
```

눈덩이처럼 커지는 것입니다. 한 번 미끄러지면 로버는 시연이 가 본 적 없는 곳에 섭니다. 거기서는 조향이 짐작이므로 더 멀리 벗어납니다.

DAgger는 돌아오는 길을 가르칩니다. learner가 달리고 전문가가 learner가 닿은 위치마다 맞는 움직임을 표시합니다. 한 번 달리면 위치 120개가 남습니다.

```text
깨끗한 주행 4번         4 x 120 =  480
5번씩 4라운드          20 x 120 = 2400
모든 위치                         2880
```

![drift 루프](../assets/diagram-drift-loop.png)

*번호를 따라가세요. 노랑은 덜컹거려서 밀린 순간(A bump)입니다. 빨강은 예시가 없는 곳(No demo), 엉터리 짐작(a poor guess), 더 큰 오차(error is bigger)입니다.*

![DAgger 루프](../assets/diagram-dagger-loop.png)

*번호를 따라가세요. 파랑은 로버의 주행(Rover drives), 보라는 전문가의 표시(Expert labels)입니다. 노랑은 표시를 데이터에 더하는 것(Add the pairs)이고 초록은 다시 학습하는 것(Refit)입니다.*

![drift와 성공률](../assets/fig-cloning-drift.png)

*왼쪽에서 단순 복제(plain cloning, 주황)의 조향 오차는 커지고 DAgger(파랑)의 오차는 낮게 머뭅니다. 오른쪽에서 성공률(success rate)은 라운드마다 전문가(expert, 점선)에 가까워집니다.*

[![로버 둘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색은 가장 가까운 배운 위치까지의 거리입니다. 파랑 로버는 회색 선만 따라 배웠습니다. 초록 로버는 흰 점도 배웠습니다.*

<details><summary>The math (optional)</summary>

걸음마다 위치에 `0.05 * 0.8` 곱하기 무작위 수가 더해지고 이 크기는 약 4 cm입니다. learner가 전문가의 위치에서 걸음마다 확률 `e`로 틀리면 `T`걸음 주행의 추가 비용은 `T*T*e`처럼 커질 수 있습니다(Ross, Gordon and Bagnell).

</details>

## 만들기

```python
# 4 clean drives -> 480 spots and the expert's move at each
def collect(rng, n):
    xs = [rollout(expert, x0, rng, noise=0.0)[:-1] for x0 in starts(rng, n)]
    X = np.vstack(xs)
    return X, np.array([expert(x) for x in X])

# rounds=0 is plain copying (480 spots), rounds=4 ends with 2880 spots
def dagger(rng, n_demos, rounds, per_round=5, labels=False):
    X, A = collect(rng, n_demos)
    pol = fit_knn(X, A)
    for _ in range(rounds):
        V = np.vstack([rollout(pol, x0, rng)[:-1] for x0 in starts(rng, per_round)])   # the learner drives
        X, A = np.vstack([X, V]), np.vstack([A, [expert(x) for x in V]])               # the expert marks
        pol = fit_knn(X, A)                                                            # learn again
    return pol, ((X, A) if labels else X)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/02-behaviour-cloning-pitfalls -q
python3 phases/13-learning-for-robots/02-behaviour-cloning-pitfalls/code/main.py
```

## 실제 도구로 보기

로봇이 달리는 동안 전문가를 쓸 수 없는 경우가 많아서 사람이 나중에 위치에 맞는 움직임을 표시합니다.

출처: Ross, Gordon and Bagnell, arXiv:1011.0686, 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-cloning-drift-audit.md`는 누적되는 오차를 찾는 절차를 적은 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 120걸음 가운데 40번째 걸음에서 미끄러지고 돌아오지 못합니다. 잘못된 걸음은 몇 개일까요?
2. 위치 480개가 있고 한 번 달릴 때마다 120개가 늘어납니다. 5번씩 2라운드를 하면 모두 몇 개일까요?
3. `code/main.py`에서 `per_round=5`를 `per_round=1`로 바꾸세요. 라운드마다 새 주행이 하나뿐입니다. 4라운드 뒤의 성공률을 짐작하고 실행하세요.

<details><summary>정답</summary>

1. 40번째부터 120번째까지 81개입니다.
2. 480 + 10 x 120 = 1680개입니다.
3. 0.93이 아니라 0.87입니다. 표시한 주행 4번만으로도 크게 좋아집니다. 단순 복제는 0.53입니다.

사이트 미션: 한 라운드가 성공률을 0.53에서 0.86으로 올립니다. 6라운드는 0.94이므로 첫 라운드가 대부분의 일을 합니다.

</details>
