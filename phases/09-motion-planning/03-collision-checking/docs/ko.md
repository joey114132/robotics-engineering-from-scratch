# 충돌 검사 (Collision Checking)

> 경로를 몇 군데만 검사하면 얇은 장애물을 놓칠 수 있는 이유와 안전하게 검사하는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 09/02 RRT   **시간:** 약 15분

## 쉽게 말하면

장난감 자동차가 얇은 기둥이 선 길을 달려요. 검사기는 길을 따라 말뚝을 박고 말뚝마다 자동차가 기둥 안에 들어가는지 물어요. 말뚝 간격이 기둥 너비보다 넓으면 모든 말뚝이 기둥 옆에 떨어질 수 있어요. 그러면 말뚝이 모두 비었다고 답하는데도 자동차는 말뚝 사이에서 기둥에 부딪혀요.

말뚝 사이 구간 전체를 검사하면 그 충돌을 잡아요. 기둥이 더 넓다고 가정해도 잡히지만 안전한 길까지 막혀요.

## 핵심 용어

- **Collision checking**: 로봇의 자세나 움직임이 장애물에 닿는지 검사하는 일입니다.
- **Tunnelling**: 검사 간격이 너무 넓어서 움직임이 얇은 장애물을 통과해 버리는 일입니다.
- **Segment**: 경로 위 두 점 사이의 곧은 구간입니다.

- **Padding**: 검사가 안전한 쪽으로 틀리도록 장애물을 여유만큼 키우는 일입니다.
- **False alarm**: 장애물을 실제로는 피하는 경로에 충돌이라고 알리는 일입니다.

## 문제

안전하다고 검사를 통과한 경로인데 로봇 팔이 얇은 기둥을 치는 모습을 상상해 보세요. 검사한 자세는 모두 비어 있었고 기둥이 두 검사 사이의 간격보다 얇았습니다.

## 개념

자동차가 직선을 따라 갑니다. 5.5 m 지점에 반지름 0.1 m인 얇은 기둥이 있습니다. 검사기는 1 m마다 말뚝 자리에서만 검사합니다.

```text
말뚝:           ...  5     6  ...
기둥까지:            0.5   0.5
기둥이 닿는 곳:      0.1
0.5 > 0.1: 둘 다 비었다고 하는데 차는 부딪침
```

이번에는 기둥이 말뚝 간격의 절반만큼 더 넓다고 칩니다.

```text
여유:     1.0 / 2   = 0.5
닿는 곳:  0.1 + 0.5 = 0.6
0.5 < 0.6: 잡음
```

경로의 어느 곳도 말뚝에서 0.5 m보다 멀지 않습니다. 그래서 이렇게 키우면 놓치는 일이 없습니다.

![간격이 넓은 샘플은 기둥을 놓치고 정확한 검사는 충돌을 찾는 그림](../assets/diagram-tunnel.png)

*왼쪽에서는 말뚝이 기둥의 앞과 뒤에 놓여서(before and after the post) 놓칩니다. 마지막 빨강이 차가 부딪치는 결과입니다. 오른쪽 초록은 구간 전체를 보는 정확한 검사(Exact test)이고 충돌을 찾습니다.*

![걸음 크기](../assets/fig-tunnelling.png)

*왼쪽에서 주황 말뚝은 놓치고(MISSES) 파랑 말뚝은 잡습니다(catches). 오른쪽에서 주황은 놓친 충돌(real hits missed)이고 파랑은 기둥을 키웠을 때의 거짓 경보(false alarms)입니다.*

![걸음 규칙](../assets/diagram-step-rule.png)

*왼쪽은 말뚝 간격이 기둥 너비 이하(at most 2r)일 때입니다. 한가운데를 지나는 충돌은 잡지만 스치는 것(A graze)은 놓칠 수 있습니다(빨강). 오른쪽은 기둥을 키우는 것(Pad the post)이고 놓치지 않습니다(초록).*

[![자동차 두 대](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑은 그냥 검사합니다. 말뚝이 모두 하얗고 차가 기둥을 들이받습니다. 초록은 기둥을 키워서(호박색 원판) 검사합니다. 말뚝이 빨개지고 차는 출발하지 않습니다.*

<details><summary>The math (optional)</summary>

정확한 검사는 경로에서 중심과 가장 가까운 점을 찾아 거리를 `r`과 비교합니다. 중심을 지나는 경로는 기둥 안에 `2r`만큼 있으므로 말뚝 간격이 `2r` 이하이면 하나는 안에 들어갑니다.

</details>

## 만들기

```python
def in_circle(p, c, r):
    return float(np.linalg.norm(np.asarray(p, float) - c)) <= r

# path (0, 0) to (10, 0), post at (5.5, 0) with radius 0.1 -> True: the exact answer
def seg_hits(a, b, c, r):
    d = b - a
    L2 = float(d @ d)
    t = 0.0 if L2 == 0 else float(np.clip((c - a) @ d / L2, 0, 1))
    return in_circle(a + t * d, c, r)                  # closest point of the path

# the same path and post, a peg every 1.0 m -> False: missed
def swept_hits(a, b, c, r, step, pad=0.0):
    n = max(1, int(np.ceil(np.linalg.norm(b - a) / step)))
    pts = a + np.linspace(0, 1, n + 1)[:, None] * (b - a)
    return bool((np.linalg.norm(pts - c, axis=1) <= r + pad).any())

# the same again, the post grown by 0.5 -> True: caught
def conservative_hits(a, b, c, r, step):
    return swept_hits(a, b, c, r, step, pad=step / 2)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/09-motion-planning/03-collision-checking -q
python3 phases/09-motion-planning/03-collision-checking/code/main.py
```

## 실제 도구로 보기

이미 만들어진 SciPy 함수가 선분에서 기둥에 가장 가까운 점을 찾아 주고 테스트가 그 결과를 비교합니다.

출처는 [Motion planning, Wikipedia](https://en.wikipedia.org/wiki/Motion_planning)이고 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-collision-step-check.md`는 충돌 검사 간격을 가장 얇은 장애물과 견주어 보는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 가장 얇은 기둥의 너비가 3 cm입니다. 한가운데를 지나는 충돌을 모두 잡으려면 말뚝 간격은 얼마까지 될까요?
2. 기둥 반지름이 0.25이고 말뚝은 0.5마다 있습니다. 경로가 두 말뚝의 한가운데에서 중심을 0.2 비껴 지납니다. 그냥 검사하면 보일까요? 키워서 검사하면 어떨까요?
3. `code/main.py`에서 `[5.5, 0.0]`을 `[5.5, 0.3]`으로 바꾸세요. 차가 실제로 비켜 갑니다. 어느 줄이 거짓 경보일까요?

<details><summary>정답</summary>

1. 3 cm입니다.
2. 말뚝마다 sqrt(0.25^2 + 0.2^2) = 0.32 떨어져 있고 0.25보다 멀어서 놓칩니다. 키우면 0.5까지 닿으므로 잡습니다.
3. step 1.0입니다. `padded`는 True인데 `exact`는 False입니다. 간격이 촘촘하면 덜 키우므로 조용합니다.

사이트 미션: 네, True입니다. 0.15는 기둥 너비 0.2보다 작습니다.

</details>
