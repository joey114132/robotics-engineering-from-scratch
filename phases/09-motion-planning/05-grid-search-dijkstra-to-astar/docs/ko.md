# 격자 탐색: Dijkstra에서 A*로 (Grid Search: Dijkstra to A*)

> 로봇이 모든 칸을 다 확인하지 않고 지도에서 가장 짧은 길을 찾는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 09/03 충돌 검사   **시간:** 약 15분

## 쉽게 말하면

탐사 로봇이 벽이 있는 격자에서 깃발까지 가장 짧게 걸어갈 길을 찾아요. Dijkstra는 지금까지 든 걸음 수가 적은 칸부터 시도해요. A*(A-star)는 앞으로 필요한 걸음의 추측도 더해서 깃발 쪽 칸을 먼저 시도해요.

추측이 실제보다 커지지만 않으면 여전히 가장 짧은 길을 찾아요. 추측을 부풀리면 가까워 보이지만 결국 더 오래 걸리는 틈으로 서둘러 들어갈 수 있어요.

## 핵심 용어

- **Expanding a square**: 그 칸을 시도하는 일입니다. 이웃을 살펴보고 탐색에 더합니다.
- **Dijkstra**: 그 칸까지 이미 쓴 걸음 수 순서로 칸을 확장하는 탐색입니다.
- **A-star**: Dijkstra에 남은 걸음 수의 추측을 더해서 목표 쪽으로 향하는 탐색입니다.
- **Heuristic (`h`)**: 목표까지 남은 걸음 수의 추측입니다.
- **Admissible**: 절대 부풀리지 않는 추측입니다.
- **Manhattan distance**: 벽을 무시하고 가로 칸 수와 세로 칸 수를 더한 값입니다.

## 문제

배달 로봇이 격자 지도를 건넌다고 상상해 보세요. 추측을 바꾸면 경로가 10칸 달라지거나 탐색 시간이 열 배가 될 수 있습니다.

## 개념

로버와 깃발 사이에 벽이 두 개 있습니다. 첫째 벽은 위와 아래에 틈이 있고 둘째 벽은 아래에만 틈이 있습니다. 어떤 탐색이 위쪽 틈을 지나 둘째 벽의 아래까지 왔다고 하겠습니다. 첫째 벽의 아래쪽 틈 근처에는 아직 기다리는 칸이 있습니다.

```text
             쓴 걸음  추측  A*: 합  추측 x 4
위로 온 칸   25       11    36      69
아래쪽 틈     9       17    26      77
```

점수가 가장 낮은 칸이 다음입니다. A*는 아래쪽 틈으로 돌아가 가장 짧은 26걸음 길을 찾습니다. 추측에 4를 곱하면 먼 길을 그대로 가서 36걸음이 됩니다. Dijkstra는 이미 쓴 걸음만 봅니다.

![A*가 지금까지의 step에 추정을 더해 칸의 점수를 매기는 그림](../assets/diagram-astar-priority.png)

*파랑은 이미 쓴 걸음(steps spent so far)이고 노랑은 남은 걸음의 추측(guessed steps left)입니다. 보라는 둘을 더해 가장 낮은 칸을 시도하는 것(lowest f)입니다. 초록은 그 덕에 칸을 덜 보는 것(fewer cells)입니다.*

![과대평가하지 않는 추정이 최적 경로를 지키는 그림](../assets/diagram-astar-promise.png)

*파랑과 초록은 부풀리지 않는 추측(never overestimates)이고 26걸음입니다. 빨강은 부풀린 추측(guesses too much)이고 36걸음입니다. 회색은 추측이 없는 Dijkstra입니다.*

![추정 가중치가 클수록 확장하는 칸은 줄고 경로는 길어지는 그래프](../assets/fig-astar-expansions.png)

*하늘색은 시도한 칸(cell expanded), 짙은 회색은 벽(wall), 주황은 찾은 길(path found)입니다. 오른쪽 아래에서 추측을 크게 할수록 시도하는 칸은 줄지만 어느 순간 길이 길어집니다.*

[![탐사 로봇 두 대](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*색칠된 타일은 시도한 칸입니다. 파랑은 추측에 4를 곱해서 먼저 출발하지만 더 멀리 돕니다. 초록은 A\*이고 먼저 도착합니다.*

<details><summary>The math (optional)</summary>

점수는 `f = g + w h`이고 쓴 걸음에 추측의 `w`배를 더한 값입니다. `w = 0`은 Dijkstra이고 `w = 1`은 A*입니다. `h`가 실제로 남은 걸음을 넘지 않으면 가장 짧은 길을 찾습니다. `w > 1`이면 길이가 최단의 `w`배를 넘지 않습니다.

</details>

## 만들기

```python
# (5, 0) to (5, 16) -> 16
def manhattan(a, b):
    return abs(a[0] - b[0]) + abs(a[1] - b[1])

# empty 5 x 5 grid, corner to corner: 9 squares tried with w=1, all 25 with w=0
def search(grid, start, goal, w=1.0):
    for name, cell in (("start", start), ("goal", goal)):
        if not (0 <= cell[0] < grid.shape[0] and 0 <= cell[1] < grid.shape[1]) or grid[cell]:
            raise ValueError(f"{name} must be a free cell inside the grid")
    g, parent, closed, expanded = {start: 0}, {start: None}, set(), []
    heap = [(w * manhattan(start, goal), 0, start)]             # waiting squares, lowest score first
    while heap:
        _, _, cell = heapq.heappop(heap)
        if cell in closed:
            continue
        closed.add(cell)
        expanded.append(cell)
        if cell == goal:                                        # walk back to the start
            path = []
            while cell is not None:
                path.append(cell)
                cell = parent[cell]
            return path[::-1], expanded
        for d in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            n = (cell[0] + d[0], cell[1] + d[1])
            if 0 <= n[0] < grid.shape[0] and 0 <= n[1] < grid.shape[1] and not grid[n] and g[cell] + 1 < g.get(n, 1e9):
                g[n], parent[n] = g[cell] + 1, cell
                heapq.heappush(heap, (g[n] + w * manhattan(n, goal), -g[n], n))
    return None, expanded
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/09-motion-planning/05-grid-search-dijkstra-to-astar -q
python3 phases/09-motion-planning/05-grid-search-dijkstra-to-astar/code/main.py
```

## 실제 도구로 보기

같은 격자를 추측을 끄고 켜서 돌려 비용과 확장한 칸 수를 비교하세요.

출처는 Wikipedia의 A* search algorithm 문서입니다(https://en.wikipedia.org/wiki/A*_search_algorithm, 2026년 11월 10일 확인).

## 결과물

`outputs/skill-grid-search-check.md`는 탐색이 쓰는 추측과 가중치를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 어떤 칸까지 6걸음을 썼습니다. 깃발은 가로로 3칸, 세로로 2칸 떨어져 있습니다. Dijkstra, A*, 추측 x 4의 점수는 각각 얼마일까요?
2. 대각선으로도 한 걸음에 갈 수 있게 했습니다. 깃발은 가로로 3칸, 세로로 3칸 떨어져 있습니다. Manhattan 추측은 여전히 안전할까요?
3. `code/main.py`에서 `< 0.25`를 `< 0.0`으로 바꾸세요. 큰 지도에서 벽이 사라집니다. A*는 칸을 몇 개 시도할까요?

<details><summary>정답</summary>

1. 6, 6 + 5 = 11, 6 + 20 = 26입니다.
2. 아닙니다. 추측은 6인데 대각선 3걸음이면 닿습니다. 추측이 부풀려집니다.
3. 79개이고 길 위의 칸뿐입니다. 78걸음에 출발 칸을 더한 수입니다. Dijkstra는 1600개를 모두 시도합니다.

사이트 미션: `w = 4`는 36걸음이라 놓칩니다. `w = 2`는 111칸을 보고 26걸음을 찾습니다. 하지만 운이 좋았을 뿐이고 `w`가 1 이하일 때만 안전합니다.

</details>
