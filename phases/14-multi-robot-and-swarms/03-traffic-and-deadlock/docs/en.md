# Traffic and Deadlock

> Learn why robots can block each other forever at a crossing, and a simple rule that prevents it.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Four toy cars meet at a crossing. Each car sits on a square that the next car needs, and waits for the square in front of it. The waits form a loop, so every car is stuck forever. That is deadlock.

## Key Terms

- **Deadlock**: robots waiting on each other in a loop, so none can move.
- **Wait-for graph**: a drawing with an arrow from each robot to the robot it is waiting for.
- **Hold-and-wait**: keeping your square while waiting for the next one.
- **Reservation**: claiming a whole route before entering it.
- **Throughput**: the number of jobs finished per time step.

## The Problem

Four robots enter a small crossing. Each stops on a square because the next one is taken, and each holds the square the next robot needs. Nobody can move and throughput drops to zero.

## The Concept

Four cars stand on the four squares of a crossing. Who waits for whom?

```text
car   stands on   needs    held by
0     (0,0)       (1,0)    car 1
1     (1,0)       (1,1)    car 2
2     (1,1)       (0,1)    car 3
3     (0,1)       (0,0)    car 0
```

Follow the last column: 0, 1, 2, 3 and back to 0. A loop of waiting is a deadlock.

The fix: enter only when the whole route is free, and claim all of it at once.

```text
tick 1   car 0 claims its 3 squares, goes in
tick 2   car 3 claims its 2, goes in
tick 4   car 1 claims its 2, goes in
tick 6   car 2 claims its 2, goes in
tick 7   all four are done
```

A car waiting outside holds nothing, so nobody waits for it and no loop can form. The price: claimed squares keep others out.

![Wait-for loop](../assets/diagram-wait-cycle.png)

*Each red box is a stuck car and the square it holds. An arrow means "waits for".*

![Reservation: take the whole route or wait outside](../assets/diagram-reservation.png)

*Blue: a car wants in. Purple: is its whole route free? Green: yes, claim it and go. Yellow: no, wait outside.*

![Jobs finished with and without reservation as robots increase](../assets/fig-throughput.png)

*Orange: move if the next square is free. Blue: claim the whole route. Left: orange freezes, blue finishes all 40 jobs. Right: beyond 6 robots blue gains nothing.*

[![Reserved cells](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: claimed squares. A red bar stops a car whose route is not free.*

<details><summary>The math (optional)</summary>

A deadlock needs four things at once: one robot per square, holding while waiting, no pushing out, and a loop of waiting. Break any one and it cannot happen. Claiming whole routes breaks the second.

</details>

## Build It

```python
# {0: 1, 1: 2, 2: 3, 3: 0} -> [0, 1, 2, 3], a loop
# {0: 1, 1: 2} -> None, a chain that ends
def find_cycle(g: dict):
    for start in g:
        seen, r = [], start
        while r in g and r not in seen:
            seen.append(r)
            r = g[r]                      # go to the robot it waits for
        if r in seen:                     # back at a robot we already met
            return seen[seen.index(r):]
    return None

# four cars in the crossing -> {0: 1, 1: 2, 2: 3, 3: 0}
def wait_for(self) -> dict:
    g = {}
    for r, i in self.at.items():
        p = self.paths[r]
        if i + 1 < len(p) and p[i + 1] in self.occ:
            g[r] = self.occ[p[i + 1]]     # who stands on the square it needs
    return g

# car 0 -> all 3 squares with "reserve", only the first one with "naive"
need = p if self.policy == "reserve" else p[:1]
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/14-multi-robot-and-swarms/03-traffic-and-deadlock -q
python3 phases/14-multi-robot-and-swarms/03-traffic-and-deadlock/code/main.py
```

## Use It

Cross-check `find_cycle` (a cycle is the loop of arrows) against a ready-made cycle finder.

## Ship It

`outputs/skill-traffic-deadlock.md` reviews a fleet traffic rule.

## Exercises

1. A waits for B, B waits for C, C waits for nobody. Is this a deadlock?
2. Number every square. Cars may only take squares in rising order. Can a loop form?
3. In `code/main.py` change `4, "naive")` to `3, "naive")`, so at most 3 cars may be inside. What does it print, and why?

<details><summary>Answers</summary>

1. No. C moves, then B, then A.
2. No. Each car in a loop would wait for a higher number than it holds. Going around, the numbers would rise forever.
3. `cycle: None`. Car 3 stays outside, so its square is free and car 2 can move on.

Site mission: `cycle: None`. Only car 0 went in.

</details>
