# Behaviour Trees and State Machines

> Learn how a robot task can remember where it is, so a failed step is retried instead of restarted.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

An arm fetches a crate. If the grasp misses, it should retry where it is, not drive back to the start. A behaviour tree gives it that memory.

## Key Terms

- **Behaviour tree**: a task written as a tree of steps and ticked every cycle.
- **Tick**: one small step, where the tree is asked to do a little work and report.
- **Status**: the answer each step gives: it worked, it failed, or it is still running.
- **Sequence**: a step that runs the steps under it in order and stops at the first failure.
- **Fallback**: a step that tries the steps under it in order and stops at the first success.
- **State machine**: a table of named states, with an arrow for each thing that makes the robot switch.

## The Problem

An arm reaches a crate, grasps it and carries it. As nested ifs, a missed grasp makes the code forget whether the arm already reached the crate, so it drives there again.

## The Concept

Going to the crate takes 3 ticks. The grasp misses twice, then works:

```text
tick 1  go to crate: running
tick 2  go to crate: running
tick 3  go to crate: success, grasp: failure
tick 4  grasp: failure
tick 5  grasp: success, go to bin: running
tick 6  go to bin: success, release: success
```

The third grasp comes at tick 3 + 1 + 1 = 5. Code that starts over after each miss needs 3 + 3 + 3 = 9.

![A fetch task as a tree](../assets/diagram-fetch-tree.png)

*Purple: a Sequence runs its steps in order. Blue: go and release. Yellow: a Retry around the grasp, up to 3 tries. Green: the grasp.*

The Retry turns a miss into "running", so the Sequence above it waits instead of failing.

![What a parent does with each answer](../assets/diagram-status-rules.png)

*Green: after a success a Sequence goes on, a Fallback stops. Red: after a failure it is the other way round. Yellow: running makes both wait and remember the step.*

A Fallback is for plan B. Bin A is full:

```text
tick 1  room in A? failure, go to B: running
tick 2  go to B: running, A not asked again
tick 3  go to B: success
```

[![An arm skips a full bin](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*A red frame flashes: bin A is full. The arm takes the crate to bin B.*

![Which steps tick on which cycle](../assets/fig-fetch-ticks.png)

*Yellow: running. Orange: failure. Green: success. Each column is a tick. "go object" is done at tick 3 and never asked again.*

<details><summary>The math (optional)</summary>

A state machine lists every exit of every state, so a retry must be added to each state that can fail. If 4 states can fail, that is 4 changes. In a tree one Retry wraps the step, or a whole Sequence of steps.

</details>

## Build It

```python
class Node:
    def __init__(self, name, children=()):
        self.name, self.children, self.i = name, list(children), 0   # i: where to go on next tick

    def done(self, log, status):
        return log.append((self.name, status)) or status

# children [success, running] -> "running", and the next tick starts at the second child
class Sequence(Node):
    stop, end = FAILURE, SUCCESS

    def tick(self, log):
        for k in range(self.i, len(self.children)):
            s = self.children[k].tick(log)
            if s == RUNNING or s == self.stop:
                self.i = k if s == RUNNING else 0
                return self.done(log, s)
        self.i = 0
        return self.done(log, self.end)

# children [failure, success] -> "success"    the same walk, but a success stops it
class Fallback(Sequence):
    stop, end = SUCCESS, FAILURE

# 3 tries, the child fails, fails, works -> "running", "running", "success"
class Retry(Node):
    def __init__(self, name, tries, child):
        super().__init__(name, [child])
        self.tries, self.used = tries, 0

    def tick(self, log):
        s = self.children[0].tick(log)
        if s == FAILURE:
            self.used += 1
            s = RUNNING if self.used < self.tries else FAILURE
        self.used = self.used if s == RUNNING else 0
        return self.done(log, s)
```

`Leaf` is a single step that answers for itself.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/05-behaviour-trees-and-state-machines -q
python3 phases/05-robot-software/05-behaviour-trees-and-state-machines/code/main.py
```

## Use It

BehaviorTree.CPP and `py_trees` (two behaviour tree libraries) use the same answers and let steps share information.

## Ship It

`outputs/skill-behaviour-tree-review.md` reviews a task tree for resume, retry and fallback mistakes.

## Exercises

1. The grasp would only work on its fourth try, but the Retry allows 3. In which tick does the task end, and how?
2. A Fallback tries bins A, B and C. A and B are full. What do the three answer, and the Fallback?
3. In `code/main.py` change `[FAILURE, FAILURE, SUCCESS]` to `[SUCCESS]`. How many ticks does the task take?

<details><summary>Answers</summary>

1. It fails in tick 5. The misses are in ticks 3, 4 and 5, and the third uses up the Retry.
2. Failure, failure, success. The Fallback answers success.
3. 4 ticks: the grasp works in tick 3, and the bin and the release finish in tick 4.

Site mission: tick 4. The second miss uses up the two tries, so the root returns failure.

</details>
