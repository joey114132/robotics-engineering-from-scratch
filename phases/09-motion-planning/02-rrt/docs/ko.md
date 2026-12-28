# RRT

> 로봇이 시행착오로 장애물을 돌아가는 길을 찾고 그 길을 곧게 펴는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 기초 기하   **시간:** 약 15분

## 쉽게 말하면

탐사 로봇이 바위 세 개가 있는 들판을 건너야 해서 깃발까지 곧장 가는 길이 막혀 있어요. 아무 지점이나 골라요. 지금까지 닿은 곳 중 가장 가까운 점을 찾아요. 그쪽으로 짧게 한 걸음 나아가요. 그 걸음은 바위를 모두 피할 때만 남겨요.

RRT는 이것을 가지(branch) 하나가 깃발에 닿을 때까지 반복해요. 이렇게 찾은 길은 이리저리 헤매요. 그래서 길 위의 두 점을 곧은 선으로 이어 우회를 없애요.

## 핵심 용어

- **RRT**: rapidly-exploring random tree입니다. 무작위 지점을 향해 짧은 걸음의 가지를 키우는 방법입니다.
- **Node**: 나무의 점 하나입니다. 새 node는 자기 부모를 기억합니다.
- **Goal bias**: 무작위 지점을 목표 자체로 고르는 빈도입니다. 그 덕분에 나무가 목표 쪽으로 끌립니다.
- **Shortcutting**: 경로의 일부를 직선 선분으로 바꾸는 일입니다. 그 선분이 비어 있어야 합니다.
- **Seed**: 난수 생성기의 시작 숫자입니다. 같은 seed는 같은 실행을 되풀이합니다.

## 문제

로봇 팔이 장애물 너머의 목표에 닿아야 한다고 상상해 보세요. 무작위 탐색은 돌아가는 길을 빨리 찾아냅니다. 하지만 경로가 이리저리 헤매서 팔이 모든 우회를 그대로 따라갑니다.

## 개념

(5, 5)에 반지름 2인 바위가 있습니다. 나무에서 가장 가까운 점은 (3, 4)이고 한 걸음은 0.4입니다.

```text
무작위 지점 (6, 8): 거리 5
  0.4 / 5 = 0.08만큼 감
  새 점: (3 + 0.08 x 3, 4 + 0.08 x 4)
       = (3.24, 4.32)
  바위 중심에서 1.89: 바위 안, 버림

무작위 지점 (3, 9): 거리 5
  새 점: (3, 4.4)
  중심에서 2.09: 비어 있음, 남김
```

열 번에 한 번은 목표 자체를 지점으로 고릅니다. 그래서 나무가 목표 쪽으로 끌립니다.

![RRT 확장](../assets/diagram-rrt-loop.png)

*파랑은 지점을 고르고(Pick a random spot) 가장 가까운 점을 찾는 것(Find the nearest)입니다. 보라는 한 걸음(Step toward it)이고 노랑은 바위 검사(Step clear of rocks?)입니다. 초록은 남기는 것(keep it), 빨강은 버리는 것(throw the step away)입니다.*

[![걸음 두 개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 화살표는 무작위 지점 쪽입니다. 빨강은 바위 안에서 끝나서 버리는 걸음이고 초록은 남기는 걸음입니다.*

이렇게 찾은 경로는 이리저리 헤맵니다. 그래서 경로의 두 점을 골라 사이에 바위가 없으면 직선으로 잇습니다.

![나무와 경로](../assets/fig-rrt-tree-path.png)

*회색은 바위와 나무입니다. 파랑은 처음 찾은 경로(raw path)이고 길이가 17.96입니다. 주황은 지름길을 쓴 뒤(shortcut path)이고 14.86입니다.*

![직선이 비어 있으면 중간 점을 버리는 shortcutting](../assets/diagram-shortcut.png)

*빨강은 구불구불한 경로(Wiggly route)입니다. 노랑은 직선이 비었는지(Straight line clear of rocks?) 묻습니다. 초록은 사이의 점을 버리는 것(drop)이고 회색은 그대로 두는 것(keep)입니다.*

![seed마다 shortcutting 전후의 경로 길이](../assets/fig-rrt-lengths.png)

*파랑은 처음 찾은 경로 20개(raw RRT path)이고 주황은 지름길을 쓴 뒤(after shortcutting)입니다. 점선은 막혀 있는 직선(straight line)의 길이입니다.*

<details><summary>The math (optional)</summary>

걸음의 양 끝이 바위 밖에 있어도 가운데가 바위를 지날 수 있습니다. 그래서 `seg_free`는 걸음에서 중심과 가장 가까운 점을 찾습니다. `t = (c - a) . d / |d|^2`를 0과 1 사이로 제한하고 그 점의 거리를 반지름과 비교합니다.

</details>

## 만들기

```python
# from (0, 0) to (4, 0), rock at (2, 0.5) with radius 1 -> False, though both ends are clear
def seg_free(a, b, obstacles):
    d = b - a
    L2 = float(d @ d)
    for c, r in obstacles:
        t = 0.0 if L2 == 0 else float(np.clip((c - a) @ d / L2, 0, 1))
        if np.linalg.norm(a + t * d - c) <= r:                  # closest point of the step
            return False
    return True

# the heart of rrt()
for _ in range(iters):
    sample = goal if rng.random() < goal_bias else rng.uniform(lo, hi)
    i = int(np.argmin(np.linalg.norm(buf[:n] - sample, axis=1)))   # nearest point so far
    d = sample - buf[i]
    dist = np.linalg.norm(d)
    if dist == 0:
        continue
    new = buf[i] + d / dist * min(step, dist)                      # one short step
    if not seg_free(buf[i], new, obstacles):
        continue                                                   # touches a rock: drop it
    buf[n] = new
    parent.append(i)
    n += 1

# (0, 0), (3, 0), (3, 4) without rocks -> (0, 0), (3, 4)
def shortcut(path, obstacles, seed=0, tries=200):
    rng = np.random.default_rng(seed)
    p = list(path)
    for _ in range(tries):
        if len(p) < 3:
            break
        i, j = sorted(rng.choice(len(p), 2, replace=False))
        if j - i > 1 and seg_free(p[i], p[j], obstacles):
            p = p[: i + 1] + p[j:]
    return p
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/09-motion-planning/02-rrt -q
python3 phases/09-motion-planning/02-rrt/code/main.py
```

## 실제 도구로 보기

노드가 수천 개가 되면 SciPy의 `cKDTree(nodes).query(q)`로 가장 가까운 노드를 더 빠르게 찾습니다.

출처는 [RRT, Wikipedia](https://en.wikipedia.org/wiki/Rapidly-exploring_random_tree)와
[CHOMP, Ratliff 외 2009](https://www.ri.cmu.edu/pub_files/2009/5/icra09-chomp.pdf)이고 둘 다 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-rrt-path-check.md`는 무작위 샘플링으로 찾은 경로를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 가장 가까운 점이 (0, 0)이고 무작위 지점이 (3, 4)이며 한 걸음이 1입니다. 새 점은 어디일까요?
2. 경로가 (0, 0), (3, 0), (3, 4)를 지납니다. 바위가 없을 때 지름길은 길이를 얼마나 줄일까요?
3. `code/main.py`에서 `goal_bias=0.1`을 `goal_bias=1`로 바꾸세요. 언제나 목표를 지점으로 고릅니다. 어떻게 될까요?

<details><summary>정답</summary>

1. 1 / 5 = 0.2만큼 가므로 (0.6, 0.8)입니다.
2. 7이 5가 되므로 2입니다.
3. `no path found`가 나옵니다. 나무가 바위까지 node 10개로 간 다음 막힌 걸음만 되풀이하다가 포기합니다.

사이트 미션: 146개에서 40개로 줄어듭니다. 더 큰 걸음 몇 번으로 들판을 건너기 때문입니다.

</details>
