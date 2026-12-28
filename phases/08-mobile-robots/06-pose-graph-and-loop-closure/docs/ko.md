# Pose Graph와 루프 폐쇄 (Pose Graph and Loop Closure)

> 이미 와 본 곳을 알아보는 일이 어긋난 여정 전체를 한 번에 바로잡는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 08/05 ICP 스캔 정합   **시간:** 약 15분

## 쉽게 말하면

로버가 사각형을 도는데 바퀴 오차 때문에 기록한 경로가 출발점에서 떨어져 끝나요. 마지막 자리만 옮기면 그 앞의 자리들은 여전히 틀려요.

pose graph는 각 자리를 다음 자리와 스프링으로 잇는데 이 스프링이 측정한 이동이에요. 출발점을 알아보면 스프링이 하나 더 생겨요.
그러면 모든 pose가 함께 움직여서 모든 스프링이 최대한 덜 늘어나요. 잘못 알아보면 틀린 스프링이 생겨서 지도가 휘어요.

## 핵심 용어

- **Pose graph**: pose(위치와 그 위치에서 바라보는 방향)를 스프링처럼 작동하는 측정으로 이어 놓은 사슬입니다.
- **Loop closure**: 이미 지난 곳을 알아보는 일입니다. 스프링이 하나 더 생깁니다.
- **Residual**: 스프링이 얼마나 늘어났는지입니다. 추정에서 측정값을 뺀 값입니다.

- **rms error**: pose와 로봇이 실제로 있던 곳 사이의 전형적인 거리입니다.

## 문제

로봇이 사각형을 따라 달렸다고 상상해 보세요. 바퀴 기록으로는 출발점에서 1.4 m 떨어져 끝났지만 마지막 레이저 스캔은 첫 스캔과 똑같아 보입니다. 마지막 위치만 고치면 여정의 나머지는 여전히 휘어 있습니다.

## 개념

로버가 한 줄 위에서 앞으로 두 번 가고 뒤로 한 번 돌아옵니다. 실제로는 출발점에서 끝났는데 바퀴 기록은 이렇습니다.

```text
이동:     +1.1   +1.1   -2.0
멈춘 곳:   1.1    2.2    0.2   0.2 m 어긋남
```

출발점을 알아보면 네 번째 스프링이 생깁니다. 마지막 멈춘 곳은 0이어야 합니다. 두 가지 고치는 방법을 늘어난 길이의 제곱을 더해서 비교합니다.

```text
마지막만 옮기기:
  하나가 0.2를 다 짐:    0.2^2      = 0.04
넷이 나누기:
  0.2 / 4 = 0.05씩:      4 x 0.05^2 = 0.01
  멈춘 곳:  1.05   2.10   0.05
```

나누는 쪽이 낫고 그래서 앞에서 멈춘 곳들도 함께 움직입니다.

![pose가 spring으로 이어지고 loop closure가 spring 하나를 더하는 그림](../assets/diagram-posegraph-springs.png)

*회색은 고정한 출발점(start, held fixed)이고 파랑은 움직일 수 있는 pose입니다. 화살표는 스프링입니다. 바퀴로 잰 이동(odometry)과 출발점을 알아본 것(loop closure)이 있습니다.*

[![틀린 loop closure는 지도를 휘게 하고 맞는 것은 닫는 모습](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색은 더해진 스프링입니다. 초록은 맞게 알아보아 사각형이 닫힙니다. 파랑은 잘못 알아보아 지도가 휩니다.*

![odometry가 표류한 뒤 closure edge를 더해 모든 pose를 다시 푸는 과정](../assets/diagram-posegraph-pipeline.png)

*번호를 따라가세요. 빨강은 어긋난 기록(Odometry drifts)이고 노랑은 출발점을 알아본 것입니다. 보라는 스프링을 더하고(Add one closure edge) 모든 pose를 다시 푸는 것(re-solves all poses)입니다. 초록은 닫힌 고리입니다.*

![전후](../assets/fig-posegraph-loop.png)

*회색은 실제 사각형(truth)입니다. 주황은 바퀴 기록만 쓴 것(odometry only)이고 1.42 m 떨어져 끝납니다. 초록은 고리를 닫은 뒤(after loop closure)입니다.*

<details><summary>The math (optional)</summary>

늘어난 길이는 `between(x_i, x_j) - z`에 가중치를 곱한 값입니다. 믿을 만한 스프링일수록 뻣뻣합니다. Gauss-Newton은 늘어난 길이가 직선처럼 변한다고 보고 그 쉬운 문제를 풀어 옮겨 가기를 되풀이합니다. 지도를 통째로 옮기면 아무 스프링도 늘어나지 않으므로 pose 0을 고정합니다.

</details>

## 만들기

```python
# a = (1, 0) facing up, b = (1, 2) facing up -> (2, 0, 0): b is 2 m straight ahead of a
def between(a, b):
    c, s = np.cos(a[2]), np.sin(a[2])
    dx, dy = b[:2] - a[:2]
    return np.array([c * dx + s * dy, -s * dx + c * dy, wrap(b[2] - a[2])])

# poses 1.0 m apart, measured 1.1 m, weight 1 -> stretch -0.1
def residuals(X, edges):
    out = []
    for i, j, z, w in edges:
        e = between(X[i], X[j]) - z
        e[2] = wrap(e[2])
        out.append(w * e)
    return np.concatenate(out)

# the line trip above -> stops 0, 1.05, 2.10, 0.05
def solve(X0, edges, iters=15):
    X, free = X0.copy(), range(1, len(X0))          # pose 0 stays where it is
    costs = [float(residuals(X, edges) @ residuals(X, edges))]
    for _ in range(iters):
        J, r = jacobian(X, edges, free), residuals(X, edges)
        dx = np.linalg.lstsq(J, -r, rcond=None)[0].reshape(-1, 3)
        X[1:] += dx                                 # all other poses move together
        X[:, 2] = wrap(X[:, 2])
        costs.append(float(residuals(X, edges) @ residuals(X, edges)))
    return X, np.array(costs)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/06-pose-graph-and-loop-closure -q
python3 phases/08-mobile-robots/06-pose-graph-and-loop-closure/code/main.py
```

## 실제 도구로 보기

이 그래프를 그래프 최적화 라이브러리 g2o에서 만들어 `solve()`의 결과와 위치를 비교해 보세요.

출처는 Kümmerle 외, g2o: A General Framework for Graph Optimization (ICRA 2011)입니다(http://ais.informatik.uni-freiburg.de/publications/papers/kuemmerle11icra.pdf).
2026년 11월 10일에 요약만 읽었습니다.

## 결과물

`outputs/skill-pose-graph-check.md`는 고정한 pose가 빠졌는지, 출발점을 잘못 알아보았는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 한 줄 위의 이동 네 번이 출발점에서 0.5 m 떨어져 끝납니다. 고리를 닫는 스프링을 더하면 스프링마다 얼마씩 나눠 가질까요?
2. 정확한 이동 세 번이 1 m에서 끝납니다. 그런데 끝이 출발점이라고 잘못 알아보았습니다. 이동마다 어떻게 될까요?
3. `code/main.py`에서 `side=5`를 `side=10`으로 바꾸세요. 더 먼 길입니다. 고리를 닫으면 여전히 도움이 될까요?

<details><summary>정답</summary>

1. 스프링이 다섯 개이므로 0.5 / 5 = 0.1 m입니다.
2. 모두 맞았는데도 이동마다 1 / 4 = 0.25 m씩 틀어집니다.
3. 네. 바퀴 기록은 5.97 m 떨어져 끝나고 rms 오차는 3.08에서 0.07 m로 줄어듭니다.

사이트 미션: 네, 0.13 m입니다. 닫기 전에는 1.35 m였습니다.

</details>
