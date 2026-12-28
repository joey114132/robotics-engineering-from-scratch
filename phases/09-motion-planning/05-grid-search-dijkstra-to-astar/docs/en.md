# Grid Search: Dijkstra to A*

> Learn how a robot finds the shortest route on a map without checking every square.

**Type:** Build   **Prerequisites:** 09/03 Collision Checking   **Time:** ~15 minutes

## In Plain Words

A rover seeks the shortest walk to a flag across a walled grid. Dijkstra tries squares cheapest-so-far first. A* (A-star) adds a guess of the steps still needed, so squares toward the flag are tried sooner.

A guess that is never too big still finds the shortest walk. An exaggerated guess can rush into a gap that looks close but leads to a longer walk.

## Key Terms

- **Expanding a square**: trying that square: checking its neighbours and adding them to the search.
- **Dijkstra**: a search that expands squares in order of the steps already spent reaching them.
- **A-star**: Dijkstra plus a guess of the steps still to go, so it heads toward the goal.
- **Heuristic (`h`)**: the guess of the steps remaining to the goal.
- **Admissible**: a guess that never exaggerates.
- **Manhattan distance**: squares across plus squares down, ignoring walls.

## The Problem

Picture a delivery robot crossing a grid map. Change the guess and the route can change by 10 steps, or the search can take ten times as long.

## The Concept

Two walls stand between rover and flag. The first has a top and a low gap, the second a low one. A search took the top gap and is down at the second wall. A square near the first low gap waits:

```text
              spent  guess  A*: sum  guess x 4
via the top   25     11     36       69
low gap        9     17     26       77
```

The lowest score goes next. A* turns to the low gap and finds the shortest walk, 26 steps. With guess x 4, the search keeps its long way: 36. Dijkstra uses only the steps spent.

![A* scores each cell as steps so far plus guess](../assets/diagram-astar-priority.png)

*Blue: steps spent. Yellow: the guess. Purple: add, try the lowest. Green: fewer squares.*

![A guess that never overestimates keeps the best route](../assets/diagram-astar-promise.png)

*Blue, green: an honest guess, 26 steps. Red: exaggerated, 36. Grey: no guess.*

![Heavier guess weight expands fewer cells but lengthens the path](../assets/fig-astar-expansions.png)

*Light blue: squares tried. Orange: the route. Bottom right: a bigger guess, fewer squares, then a longer route.*

[![Two rovers](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Tiles: squares tried. Blue: guess x 4, leaves first, walks farther. Green: A\*, arrives first.*

<details><summary>The math (optional)</summary>

The score is `f = g + w h`: steps spent plus `w` times the guess. `w = 0` is Dijkstra, `w = 1` is A*. If `h` never exceeds the true rest, the route is the shortest. With `w > 1` it costs at most `w` times the best.

</details>

## Build It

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

## Use It

Run one grid with the guess off and on; compare cost and squares expanded.

Sources: A* search algorithm, Wikipedia, https://en.wikipedia.org/wiki/A*_search_algorithm (opened 2026-11-10).

## Ship It

`outputs/skill-grid-search-check.md` audits a search's guess and weight.

## Exercises

1. A square cost 6 steps. The flag is 3 across and 2 down. Scores for Dijkstra, A*, guess x 4?
2. Diagonal moves now cost one step. The flag is 3 across, 3 down. Is the Manhattan guess safe?
3. In `code/main.py` change `< 0.25` to `< 0.0`: no walls on the big map. How many squares does A* try?

<details><summary>Answers</summary>

1. 6, 6 + 5 = 11 and 6 + 20 = 26.
2. No. It says 6, but 3 diagonal steps are enough. It exaggerates.
3. 79, only the walk itself: 78 steps and the start. Dijkstra tries all 1600.

Site mission: `w = 4` misses it, 36 steps. `w = 2` still finds 26, with 111 squares. That was luck: only `w` up to 1 is safe.

</details>
