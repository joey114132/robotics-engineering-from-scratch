# 정책 경사 (Policy Gradients)

> 가르쳐 주는 사람 없이 점수만으로 로봇이 나아지는 방법과 학습이 흔들리는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 13/01 시연으로부터의 모방   **시간:** 약 15분

## 쉽게 말하면

장난감 자동차가 선 위에 멈춰야 하는데 방법은 아무도 알려 주지 않아요. 시도마다 선에 가까이 멈출수록 높은 점수를 줘요. 점수가 높았던 시도의 움직임이 더 자주 나오도록 조향 규칙을 바꿔요.

## 핵심 용어

- **Reward-to-go**: 지금부터 시도가 끝날 때까지 모은 점수입니다.
- **Return**: 시도(episode) 하나에서 받은 점수의 합입니다.
- **Policy gradient**: 평균보다 높은 점수를 받은 움직임 쪽으로 policy를 미는 방법입니다.
- **Baseline**: 좋은 움직임이 두드러지도록 점수에서 빼는 평균입니다.
- **Variance**: 결과가 실행마다 튀는 정도입니다.

## 문제

장난감 자동차가 선 위에 멈춰야 하지만 아무도 방법을 보여 줄 수 없습니다. 시도마다 점수만 줄 수 있습니다. 무작위 시도는 점수가 들쭉날쭉해서 같은 설정으로 학습해도 두 실행이 전혀 다르게 보일 수 있습니다.

## 개념

같은 곳에서 출발한 네 번의 시도가 이런 점수로 끝났습니다. 시도마다 나머지 셋의 평균을 뺍니다.

```text
점수    나머지의 평균     미는 값
35.9    29.9              +6.0
34.9    30.3              +4.6
27.6    32.7              -5.1
27.3    32.8              -5.5
```

이렇게 빼지 않으면 나쁜 시도까지 네 시도가 모두 30쯤 위로 밀립니다. 빼는 평균이 baseline입니다.

마지막 점수로 실행을 판단하지 마세요. 흔들리는 실행도 높게 끝날 수 있습니다. `main.py`는 20번째 update 뒤의 가장 나쁜 점수도 출력합니다. baseline이 없으면 32.72이고 있으면 43.31입니다.

![REINFORCE 루프](../assets/diagram-reinforce-loop.png)

*번호를 따라가세요. 파랑은 조금 무작위로 조향하는 것(some random noise), 노랑은 점수의 합(a total reward)입니다. 보라는 점수만큼 움직임에 무게를 주는 것(Weight each move)이고 초록은 규칙을 조금 미는 것(Nudge)입니다.*

![baseline이 return 사이의 차이만 남기는 그림](../assets/diagram-baseline-effect.png)

*노랑은 네 점수(Try returns)입니다. 빨강은 점수를 그대로 쓴 결과이고 모든 움직임이 올라갑니다(Every move is pushed up). 초록은 평균을 뺀 결과이고 좋은 것만 올라갑니다(Better up, worse down).*

![baseline이 있을 때와 없을 때의 학습 곡선](../assets/fig-reinforce-baseline.png)

*주황은 점수를 그대로 쓴 실행(raw return)이고 파랑은 baseline을 쓴 실행(with baseline)입니다. 왼쪽에서 파랑이 꾸준히 올라갑니다. 오른쪽에서 파랑의 미는 값은 3분의 1만큼만 퍼집니다.*

[![화살표가 달린 자동차들](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파란 화살표는 그대로의 점수이고 거의 같습니다. 그다음 초록은 위로 밀고 빨강은 아래로 밉니다. 호박색 선이 목표입니다.*

<details><summary>The math (optional)</summary>

움직임은 `a = w*x + b`에 크기 `sigma`의 무작위 수를 더한 값입니다. 미는 방향은 `(a - w*x - b) / sigma**2` 곱하기 `(x, 1)`이고 여기에 reward-to-go에서 baseline을 뺀 값을 곱합니다. baseline은 다른 시도에서 나오므로 미는 값의 평균을 바꾸지 않습니다.

</details>

## 만들기

```python
# reward_to_go([2, 3, 1]) -> [6, 4, 1]: points from each step to the end
def reward_to_go(r):
    return np.cumsum(r[::-1])[::-1]

# plays `batch` tries, returns the average nudge for (w, b) and the average score
def grad_estimate(theta, rng, batch, baseline):
    eps = [episode(theta, rng) for _ in range(batch)]
    G = np.array([reward_to_go(r) for _, _, r in eps])
    b = (G.sum(0) - G) / (batch - 1) if baseline else np.zeros_like(G)   # average of the other tries
    g = np.zeros(2)
    for i, (xs, acts, _) in enumerate(eps):
        g += sum(score(theta, x, a) * (G[i, t] - b[i, t]) for t, (x, a) in enumerate(zip(xs, acts)))
    return g / batch, G[:, 0].mean()
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/03-policy-gradients -q
python3 phases/13-learning-for-robots/03-policy-gradients/code/main.py
```

## 실제 도구로 보기

최종 점수를 비교하기 전에 미는 힘이 실행마다 얼마나 튀는지부터 비교하세요.

출처: OpenAI Spinning Up, "Intro to Policy Optimization". 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-policy-gradient-debug.md`는 실행이 불안정할 때 무엇을 잴지 정리한 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 한 시도가 세 걸음에서 2점, 3점, 1점을 받습니다. 걸음마다 reward-to-go는 얼마일까요?
2. 두 시도의 점수가 10과 4입니다. 다른 시도의 점수를 baseline으로 쓰면 미는 값은 각각 얼마일까요?
3. `code/main.py`에서 `0.2, 15, 0.5, 3.0`을 `0.2, 15, 0.5, 6.0`으로 바꾸세요. 15걸음마다 공짜 점수가 3점씩 늘어납니다. 어느 실행이 나빠질까요?

<details><summary>정답</summary>

1. 6, 4, 1입니다.
2. 10 - 4 = +6과 4 - 10 = -6입니다.
3. baseline이 없는 쪽입니다. 가장 나쁜 점수가 44.28이고 다른 쪽은 88.31입니다. baseline이 있으면 45점이 더해지는 것 말고는 달라지지 않습니다.

사이트 미션: baseline이 없는 쪽입니다. 가장 나쁜 점수가 7.98까지 떨어지고 다른 쪽은 42.27까지만 떨어집니다.

</details>
