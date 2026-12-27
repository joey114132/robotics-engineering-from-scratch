# What Is a Robot

> Learn the three steps that every robot repeats: sense, think, act.

**Type:** Learn   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

Picture riding a bike toward a wall. You look at how close it is, decide to brake, and squeeze the brakes. Then you look again, because the wall is nearer now.

A robot works the same way. It does not make one plan and hope nothing changes. It measures, decides and moves, over and over.

## Key Terms

- **Robot**: a machine that measures its surroundings, decides what to do, and moves, again and again.
- **Sensor**: a part that measures something, such as the distance to a wall.
- **Actuator**: a part that makes motion, such as a motor that turns a wheel.
- **Loop**: steps that repeat over and over. Going through the steps once is one pass.
- **Time step**: the time from the start of one pass of the loop to the start of the next, here a tenth of a second.

## The Problem

A toy car must stop before a wall. You could tell it "drive for 4 seconds". If the wall is closer than you thought, the car crashes.

## The Concept

Every robot, from vacuum cleaner to arm, repeats this loop.

![The robot loop](../assets/diagram-sense-think-act.png)

*Sense the wall, think go or stop, act by turning the wheels. Then measure again.*

Our car has one rule. If the wall is more than 0.5 m away, go. If not, stop. The wall is 3 m away, and each "go" moves the car 0.1 m.

```text
pass   sense   think
  1    3.0 m   go
  2    2.9 m   go
  3    2.8 m   go
       (the same rule every time)
 25    0.6 m   go
 26    0.5 m   stop
 27    0.5 m   stop
```

Ten passes take one second, so the car drives 1 m per second.

A blind car only follows a plan. In 4 seconds it drives 4 m, 1 m past the wall.

![With and without the loop](../assets/diagram-with-and-without-loop.png)

*The plan never looks at the wall. The loop always does.*

<details><summary>The math (optional)</summary>

On each pass: `distance = wall - position`. If `distance` is more than 0.5 m the speed is 1.0 m/s, otherwise 0. Then `position = position + speed * dt` with `dt` = 0.1 s. The loop car stops at 2.5 m.

</details>

[![A toy car stops at the wall](../assets/clip.jpg)](../assets/clip.mp4)

*The orange bar is the measured distance. It shrinks until the car stops.*

![Loop car and blind car](../assets/fig-loop-vs-blind.png)

*Left: the loop car (blue) stops; the blind car (orange) passes the wall. Right: when the distance (blue) reaches 0.5 m, the speed (orange) drops to 0.*

## Build It

New to Python? Skip the code; the quiz does not need it. Lesson 7 sets up your computer.

Each step is one small function. `drive` repeats them.

```python
WALL, STOP_AT, SPEED, DT = 3.0, 0.5, 1.0, 0.1  # metres, metres, metres per second, seconds per pass

def sense(position, wall=WALL):   # sense(2.0) gives 1.0: the wall is 1 m away
    return wall - position

def think(distance, stop_at=STOP_AT):   # think(1.0) gives 1.0 (go), think(0.5) gives 0.0 (stop)
    return SPEED if distance > stop_at else 0.0

def act(position, speed, dt=DT):   # act(2.0, 1.0) gives 2.1: the car moved 0.1 m
    return position + speed * dt

def drive(wall=WALL, seconds=6.0, dt=DT):
    position, run = 0.0, {"position": [], "distance": [], "speed": []}
    for _ in range(round(seconds / dt) + 1):   # one pass of the loop each time
        distance = sense(position, wall)
        speed = think(distance)
        for key, value in (("position", position), ("distance", distance), ("speed", speed)):
            run[key].append(value)   # write down what happened
        position = act(position, speed, dt)
    return run
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/01-what-is-a-robot -q
python3 phases/00-start-here/01-what-is-a-robot/code/main.py
```

## Use It

A real robot runs this loop with real sensors and motors. Software such as ROS 2 (lesson 10) splits the steps into small programs that exchange messages.

## Ship It

`outputs/skill-sense-think-act-check.md` is a checklist for splitting any robot job into these steps.

## Exercises

1. Name the three steps when you cross a street.
2. Change the rule from 0.5 m to 1 m. Where does the car stop?
3. Keep 0.5 m, but move 0.2 m per "go". Where does it stop now?

<details><summary>Answers</summary>

1. Sense: look for cars. Think: go or wait. Act: walk. Then look again.
2. 1 m from the wall. To check, open `code/main.py`, change the 0.5 (`STOP_AT`) in line 2 to 1.0, save and run it.
3. 0.4 m from the wall. At 0.6 m it still goes, and the next reading is 0.4 m. To check, put 0.5 back and change `SPEED` to 2.0.

Put both numbers back afterwards. The site mission prints 0.5: the new wall needs no new rule.

</details>
