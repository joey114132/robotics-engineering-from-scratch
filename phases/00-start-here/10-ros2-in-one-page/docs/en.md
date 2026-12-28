# ROS 2 in One Page

> Learn how robot programs pass data to each other, and why a longer waiting line can make a robot react late.

**Type:** Learn   **Prerequisites:** 00/07 Python Env and numpy   **Time:** ~15 minutes

## In Plain Words

A camera tracks a sliding cup and reports faster than the arm's program can read. Unread reports wait in a queue, a waiting line, and the program takes the oldest first.

A full queue drops its oldest report for each new one. A long queue means the oldest report can be half a second old. A queue of one holds only the newest.

## Key Terms

- **ROS 2**: robot software that splits a robot into small programs that pass messages to each other.
- **Node**: one running program in a ROS 2 system.
- **Topic**: a named stream of messages. A program that sends into it is a publisher; a program that reads from it is a subscriber.
- **Service**: a request with one reply, unlike a topic's endless stream.
- **Queue depth**: how many unread messages the waiting line can hold.
- **QoS**: quality of service, the settings that decide how messages are kept and delivered.

## The Problem

A camera reports a cup's place 100 times a second, but the arm reads 40. You make the waiting line 50 long to lose nothing. Now the arm reacts late.

## The Concept

A robot is many small programs. How they pass data decides how fresh it is.

![Topics and services](../assets/diagram-ros-parts.png)

*Yellow sends, blue receives. Left: a topic, a stream with no reply. Right: a service, one request and one reply (dashed).*

Each reader has its own waiting line, here with 3 places.

```text
oldest first
1 2 3    full
2 3 4    4 arrives, 1 is dropped
3 4 5    5 arrives, 2 is dropped
4 5      the arm reads 3, not 5
```

![Slow subscriber](../assets/diagram-queue-depth.png)

*The camera (yellow) outpaces the arm (blue), so the line (purple) fills and old reports are dropped (red).*

How old is a report when read?

```text
1 ms is a thousandth of a second
a new report comes every 10 ms
the newest is up to 5 ms old
each place further back adds 10 ms

line of 1:   5 ms
line of 10:  5 +  9 x 10 =  95 ms
line of 50:  5 + 49 x 10 = 495 ms
(495 ms is about half a second)
```

A longer line saves nothing.

```text
each second: 100 sent, 40 read
100 - 40 = 60 too many
```

It helps only with a short burst that fits in the line.

[![Three arms, three queue depths](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Lines of 1 (green), 10 (light blue) and 50 (dark blue). See-through cup: the old place the arm read about.*

![Queue depth](../assets/fig-queue-depth.png)

*Left: age for lines of 1 (blue), 10 (light blue), 50 (orange). Right: read (blue), dropped (orange), waiting (gray).*

<details><summary>The math (optional)</summary>

When the reader is slower, the age is about `(depth - 1) / send rate`, plus up to half a send period here.

</details>

## Build It

These parts keep the line. The quiz does not need them.

```python
def publish(self, topic, msg):   # a full line [1, 2, 3] that gets 4 becomes [2, 3, 4]
    for s in self.subs.get(topic, []):
        if len(s.q) == s.depth:   # full: the oldest message is thrown away
            s.q.popleft()
            s.dropped += 1
        s.q.append(msg)

def take(self, s):   # the arm reads the oldest: [2, 3, 4] gives 2
    return s.q.popleft() if s.q else None

def burst_drops(burst, depth):   # burst_drops(10, 3) gives 7, burst_drops(10, 10) gives 0
    bus = Bus()
    s = bus.subscribe("/q", depth)
    for i in range(burst):
        bus.publish("/q", i)
    return s.dropped
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/10-ros2-in-one-page -q
python3 phases/00-start-here/10-ros2-in-one-page/code/main.py
```

## Use It

In ROS 2 this is the QoS setting `keep last` plus a depth. Keep it short for control.

Sources: https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html

## Ship It

`outputs/skill-qos-depth-check.md` checks a topic for drops and old data.

## Exercises

1. Reports 1 to 10 reach a line of 3 at once. Which stay?
2. A camera sends 20 a second, the arm reads 10, the line holds 5. How old is a report when read?
3. The camera sends 50 and the arm reads 100. How many are dropped?

<details><summary>Answers</summary>

1. 8, 9 and 10 stay, and the other 7 are dropped.
2. One arrives every 50 ms and 4 newer ones wait behind it: 4 x 50 = 200 ms.
3. None. To check, change `run(100, 40, d, 10.0)` in `code/main.py` to `run(50, 100, d, 10.0)`. It prints "dropped 0" for every depth. Put it back afterwards.

Site mission: 995 ms, almost a full second (5 + 99 x 10).

</details>
