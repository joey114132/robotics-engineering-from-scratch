# Publish-Subscribe and QoS Mismatch

> Learn why two ROS programs can both run fine and still never exchange a message.

**Type:** Build   **Prerequisites:** 00/10 ROS 2 in One Page   **Time:** ~15 minutes

## In Plain Words

A rover tells a robot arm where it is by sending messages. Before they connect, each side states a delivery promise, called QoS (quality of service). The rover promises only to try, but the arm insists on guaranteed delivery. They never connect, nobody complains, and the arm stays still.

## Key Terms

- **Node**: a running program in ROS 2, the robot software framework.
- **Topic**: a named channel that nodes send messages to and listen on.
- **Publisher / Subscriber**: the sender and the listener on a topic.
- **QoS**: quality of service, the delivery promises each side states before connecting.
- **Callback**: the function that handles each arriving message.
- **Queue depth**: how many unread messages may wait before the oldest is dropped.

## The Problem

A rover sends its position and an arm listens, yet the arm never moves and nothing crashes. They asked for different delivery guarantees, so ROS never connected them.

## The Concept

Best effort sends a message once. Reliable sends it again if it got lost. Count best effort as 1 and reliable as 2:

```text
they connect when offer >= ask

rover offers 1, arm asks 2:  no
rover offers 2, arm asks 1:  yes
rover offers 2, arm asks 2:  yes
```

In the first pair 20 messages go out, 0 arrive and no error appears.

![Request versus offer](../assets/diagram-qos-match.png)

*Blue: the rover's offer. Yellow: what the arm asks. Purple: is it more? Red: no match, no error.*

Old messages too: a `transient local` arm never connects to a `volatile` rover that keeps none.

A short queue loses messages too. Here 8 arrive at once and the arm handles 1 per tick (program step):

```text
room for 1:  8 - 1 = 7 dropped
room for 3:  8 - 3 = 5 dropped
room for 8:  8 - 8 = 0 dropped
```

![Queue with depth](../assets/diagram-qos-queue.png)

*Blue: the burst. Yellow: the queue. Green: the arm. Red: the oldest, dropped.*

[![Eight messages, two arms](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Amber: a waiting message. Red: a dropped one. Blue's queue has room for 1, green's for 8.*

![Delivery and drops](../assets/fig-qos-delivery.png)

*Left: the last pair gets 0%. The 79% pairs use best effort on a lossy link. Right: room for 8 saves a burst of 8 (blue) but not a constant overload (orange).*

<details><summary>The math (optional)</summary>

A burst of `n` into a queue of depth `d` drops `n - d` messages. If 2 arrive per tick and 1 is handled, the queue grows by 1 every tick until it is full. Then 1 is dropped every tick, whatever the depth.

</details>

## Build It

```python
@dataclass(frozen=True)
class Qos:
    reliability: str = "reliable"
    durability: str = "volatile"          # keeps no old messages. "transient_local" keeps them
    depth: int = 10                       # how many unread messages may wait

# compatible(Qos("best_effort"), Qos("reliable")) -> (False, "reliability: ...")
# compatible(Qos("reliable"), Qos("best_effort")) -> (True, "ok")
def compatible(pub: Qos, sub: Qos) -> tuple[bool, str]:
    if pub.reliability == "best_effort" and sub.reliability == "reliable":
        return False, "reliability: publisher offers best_effort, subscriber requests reliable"
    if pub.durability == "volatile" and sub.durability == "transient_local":
        return False, "durability: publisher offers volatile, subscriber requests transient_local"
    return True, "ok"

# depth 3, push 1 2 3 4 5 -> items [3, 4, 5], dropped 2
class Queue:
    def __init__(self, depth: int):
        self.depth, self.items, self.dropped = depth, [], 0

    def push(self, msg):
        self.items.append(msg)
        if len(self.items) > self.depth:
            self.items.pop(0)             # the oldest one goes
            self.dropped += 1
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/01-publish-subscribe-and-qos-mismatch -q
python3 phases/05-robot-software/01-publish-subscribe-and-qos-mismatch/code/main.py
```

## Use It

Compare `compatible()` with the compatibility table on the page below.

Sources: ROS 2 Jazzy, "Quality of Service settings" (https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html), read 2026-11-09.

## Ship It

`outputs/skill-qos-mismatch-check.md` walks a silent topic through profile, compatibility and queue checks.

## Exercises

1. A queue has room for 5 and 12 messages arrive at once. How many are dropped?
2. Room for 3. Each tick 2 messages arrive, then 1 is handled. In which tick is the first one dropped?
3. In `code/main.py` change `Qos(depth=1)` to `Qos(depth=8)`. What do `delivered` and `dropped` become?

<details><summary>Answers</summary>

1. 12 - 5 = 7, the oldest ones.
2. The third. After tick 1 one waits, after tick 2 two wait, and in tick 3 there are 4 for 3 places.
3. `delivered` goes from 1 to 8 and `dropped` from 7 to 0.

Site mission: `connected` becomes True and all 20 are delivered. The rover still offers only best effort, but the arm no longer asks for more.

</details>
