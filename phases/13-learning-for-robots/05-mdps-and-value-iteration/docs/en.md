# MDPs and Value Iteration

> Learn how a robot can work out the best move in every square of a small slippery world.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A rover drives on a slippery floor where one move in five slides sideways. A shortcut beside a pit can lose to a longer route.

An MDP lists each move's outcomes and chances. Value iteration scores a move by its reward now plus how good the next square is, and repeats until every tile has a best move.

## Key Terms

- **MDP**: a list of squares, moves, the chances of each outcome, and rewards. The name is just a label.
- **Value `V(s)`**: how much reward you can expect from a square if you play the best moves afterwards.
- **Update**: also called a backup, recomputing one square's value from its moves and their outcomes.
- **Sweep**: one update of every square.
- **Discount (gamma)**: a number below one that makes later rewards count a little less.
- **Greedy policy**: at each square, take the move with the best score.

## The Problem

A rover on a slippery floor sometimes slides into a pit. You want its best move in every square, as a yardstick for learned policies.

## The Concept

A dry floor first: tiles A and B, then the goal. Entering the goal pays 1. A tile's value is the reward now plus 0.9 times the next tile's value:

```text
              A                    B
start         0                    0
sweep 1       0 + 0.9 x 0 = 0      1
sweep 2       0 + 0.9 x 1 = 0.9    1
sweep 3       0.9                  1   stop
```

Good news moves back one tile per sweep. The 0.9 is gamma.

Now one move in five slides sideways. `main.py` prints the best move beside a row of pits `X`:

```text
no slip     slip 0.2
vvvvv       >>>>v
>>>>G       ^^^>G
XXXX^       XXXX^
```

With slip, three tiles choose the longer, safer way.

![One update](../assets/diagram-bellman-backup.png)

*Follow the numbers. Yellow: reward now. Purple: add gamma times the next value. Blue: keep the best move. Green: the new value.*

![Sweep loop](../assets/diagram-value-iteration-loop.png)

*Grey: all zeros. Purple: update every tile. Yellow: still changing? Green: pick the best moves.*

![Value ripple](../assets/fig-value-ripple.png)

*Top: yellow tiles are worth more, black ones are walls. Bottom: the error (blue) stays under its guaranteed limit (dashed).*

[![Rover and scores](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Red tile: pit. Blue arrows: good moves. Red: a bad one. The best turns green.*

<details><summary>The math (optional)</summary>

`V(s) = max_a ( r(s, a) + gamma * sum_s' P(s' | s, a) * V(s') )`: the reward now plus the discounted value of each outcome, weighted by its chance. Each sweep leaves at most `gamma` times the old worst error. Beside the pit, moving left first scores 0.8 x -1 = -0.8.

</details>

## Build It

```python
# two free tiles and a goal, first sweep: moving right scores 0 on A and 1 on B
def backup(model, V, gamma):
    return model.r + gamma * model.P @ V          # one score per move and tile

# gridworld(["..G"]), gamma 0.9 -> values [0.9, 1, 0] after 3 sweeps
def value_iteration(model, gamma, tol=1e-6):
    V = np.zeros(model.n)
    hist = [V]
    while True:
        V_new = backup(model, V, gamma).max(0)    # best move on every tile
        hist.append(V_new)
        done = np.abs(V_new - V).max() < tol      # nothing changed any more?
        V = V_new
        if done:
            return V, hist, len(hist) - 1

# the best move per tile: 0 up, 1 down, 2 left, 3 right -> 3 on both free tiles
def greedy(model, V, gamma):
    return backup(model, V, gamma).argmax(0)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/05-mdps-and-value-iteration -q
python3 phases/13-learning-for-robots/05-mdps-and-value-iteration/code/main.py
```

## Use It

It needs all the chances, so it fails when you do not know how the world behaves.

Sources: Sutton and Barto, *Reinforcement Learning: An Introduction*, section 4.4, opened 2026-11-10.

## Ship It

`outputs/skill-value-iteration-oracle.md` makes an exact reference policy for a small task.

## Exercises

1. A is worth 0.9, with gamma 0.9. Value of a free tile before A?
2. A move enters the goal (1) with chance 0.8, a pit (-1) with 0.2. What does it score?
3. In `code/main.py` change `(0.0, 0.2)` to `(0.05, 0.1, 0.15, 0.3)`. At which slip does each arrow in the middle row stop pointing right?

<details><summary>Answers</summary>

1. 0.9 x 0.9 = 0.81.
2. 0.8 - 0.2 = 0.6.
3. The first at 0.05, the second at 0.1, the third at 0.15 and the fourth at 0.3.

Site mission: down, from 0.298 to 0.134. More slips mean longer drives and more falls.

</details>
