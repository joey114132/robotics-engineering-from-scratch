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

아는 곳으로 돌아온 로봇은 점 하나가 아니라 지도 전체를 한 번에 고칠 수 있습니다.

여정을 스프링으로 이은 위치의 사슬로 생각해 보세요. 스프링 하나는 측정한 이동 하나에 해당합니다. 출발점을 알아보면 끝에서 처음으로 가는 스프링이 하나 더 생깁니다.

![pose가 spring으로 이어지고 loop closure가 spring 하나를 더하는 그림](../assets/diagram-posegraph-springs.png)

*이동은 스프링이고 루프가 스프링 하나를 더합니다.*

그러면 모든 위치가 함께 움직여서 모든 스프링이 최대한 덜 늘어나게 됩니다. 보정이 여정 전체로 퍼집니다.

[![틀린 loop closure는 지도를 휘게 하고 맞는 것은 닫는 모습](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*틀린 매칭인 파랑은 지도를 휘게 하고 맞는 매칭인 초록은 사각형을 닫습니다.*

![odometry가 표류한 뒤 closure edge를 더해 모든 pose를 다시 푸는 과정](../assets/diagram-posegraph-pipeline.png)

*스프링 하나를 더하고 모든 pose를 한꺼번에 옮깁니다.*

![전후](../assets/fig-posegraph-loop.png)

*drift가 루프를 열어 놓고 풀면 루프가 닫힙니다.*

<details><summary>The math (optional)</summary>

pose는 `(x, y, heading)`입니다.
pose `i`에서 `j`로 가는 edge에는 측정 `z`가 붙어 있습니다.
잔차(스프링이 늘어난 정도)는 `between(x_i, x_j) - z`이고 heading 차이는 한 바퀴 안으로 wrap합니다.
잔차를 각자의 노이즈로 나누므로 믿을 만한 스프링이 더 뻣뻣해집니다.
cost는 잔차 제곱의 합입니다.
Gauss-Newton은 cost를 가장 많이 줄이는 걸음을 반복합니다.
지도 전체를 밀거나 돌려도 잔차가 변하지 않으므로 pose 0을 고정합니다.
pose는 0부터 20까지 1 m마다 하나씩 있고 5, 10, 15, 20이 모서리입니다.
odometry는 1.42 m 떨어져 끝나고 rms 오차는 0.70 m입니다.
맞는 폐쇄는 pose 5, 10, 15, 20을 각각 0.20, 0.59, 1.03, 1.41 m 옮기고 rms 오차는 0.09 m로 줄어듭니다.
틀린 폐쇄는 오차를 1.88 m로 키우고 출발점에서 3.6 m 떨어져 끝납니다.

</details>

## 만들기

```python
def residuals(X, edges):
    out = []
    for i, j, z, w in edges:
        e = between(X[i], X[j]) - z
        e[2] = wrap(e[2])
        out.append(w * e)
    return np.concatenate(out)

J = jacobian(X, edges, free=range(1, len(X)))   # numeric, pose 0 held fixed
dx = np.linalg.lstsq(J, -residuals(X, edges), rcond=None)[0]
```

테스트는 스프링이 늘어난 총량이 오르지 않는지, 첫 pose(고정된 anchor)가 그대로인지, 틀린 폐쇄가 해로운지 확인합니다.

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

`outputs/skill-pose-graph-check.md`는 pose graph 풀이의 빠진 anchor와 거짓 폐쇄를 점검합니다.

## 연습 문제

1. heading 오차를 없애도 폐쇄가 여전히 도움이 되는지 보세요.
2. 폐쇄 스프링을 약하게 하고 오차를 보세요. `world()`의 loop closure 줄에 `0.3 * w_loop`, 그다음 `0.03 * w_loop`를 쓰세요.
3. 사각형 중간쯤에 폐쇄를 하나 더 넣어 보세요.
