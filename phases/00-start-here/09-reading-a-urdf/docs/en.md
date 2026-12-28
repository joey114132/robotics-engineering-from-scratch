# Reading a URDF

> Learn to read a robot's description file, and why each joint's offset is measured from the part before it.

**Type:** Build   **Prerequisites:** 00/07 Python Env and numpy   **Time:** ~15 minutes

## In Plain Words

A small arm's description file (a URDF) says the elbow sits a fixed distance ahead of the shoulder. Ahead means along the link, not along the room, so a turned shoulder makes ahead point sideways.

The file lists links (rigid parts) joined by joints. Each joint's offset is measured in the directions of the part before it. So turn each offset by all the earlier turns, then add them up.

## Key Terms

- **Link**: one rigid part of the robot, such as an upper arm.
- **Joint**: the place where two links meet. Most joints are hinges that turn; a fixed joint never moves.
- **URDF**: a text file that describes a robot as links joined by joints.
- **Frame**: x, y and z directions attached to something. A link's frame turns with the link; the room's frame never turns.
- **Joint offset (`<origin>`)**: how far a joint sits from the part before it and how much it is turned, in that part's own directions.
- **Transform**: a 4x4 table of numbers holding one turn and one shift.

## The Problem

A robot's file says how far ahead each part sits. You add the distances to find the hand, and the answer is far from the real arm.

## The Concept

Many simulators start from this file. Two of its joints:

```xml
<joint name="shoulder" type="revolute">              <!-- a joint that turns -->
  <parent link="base"/> <child link="upper"/>        <!-- it joins base to upper arm -->
  <origin xyz="0 0 0.1" rpy="0 0 1.5707963"/>        <!-- 0.1 m up; rpy = roll, pitch, yaw: yaw 90 degrees about z -->
  <axis xyz="0 0 1"/>                                <!-- the line it turns about: z -->
  <limit lower="-3.0" upper="3.0" effort="10" velocity="1"/>  <!-- range, strength, speed -->
</joint>
<joint name="elbow" type="revolute">
  <parent link="upper"/> <child link="fore"/>
  <origin xyz="0.3 0 0" rpy="0 0 0"/>                <!-- 0.3 m ahead, along the upper arm -->
  <axis xyz="0 0 1"/>
  <limit lower="-1.0" upper="1.0" effort="10" velocity="1"/>
</joint>
```

![URDF tree](../assets/diagram-urdf-tree.png)

*Each box is a link; "via" names its joint. Green: the hand. Gray: a side branch. Every link after the base has one parent, the link before it.*

The wrist puts the hand 0.2 m beyond the elbow. Walk from base to hand:

```text
             the file says   in the room
shoulder     (0, 0, 0.1)     (0, 0, 0.1)
then everything after it turns 90 degrees:
elbow        (0.3, 0, 0)     (0, 0.3, 0)
wrist        (0.2, 0, 0)     (0, 0.2, 0)
add them up: the hand is at  (0, 0.5, 0.1)
```

As in lesson 5, (0.3, 0) becomes (0, 0.3). Without the turn:

```text
(0, 0, 0.1) + (0.3, 0, 0) + (0.2, 0, 0)
= (0.5, 0, 0.1)
miss: 0.5 m in x and 0.5 m in y
0.25 + 0.25 = 0.5, square root 0.71 m
```

![Which frame](../assets/diagram-origin-frame.png)

*Yellow: the offset as written. Green: along the upper arm (parent), right. Red: along the room (world), wrong.*

[![Offsets read two ways](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Green turns with the shoulder. Blue stays in room directions. The red line is the miss.*

![Top view](../assets/fig-origin-frames.png)

*From above. Blue: right. Orange: wrong. (In the clip, blue is wrong.)*

When a joint moves, its own turn comes after the offset, about its `<axis>`. With no `<axis>`, our reader stops instead of guessing.

<details><summary>The math (optional)</summary>

`rpy` is three turns: roll about x, pitch about y, yaw about z. Each joint gives one transform, and multiplying them in order from base to hand carries every turn along.

</details>

## Build It

`parse_urdf` reads the file and `chain` lists the joints. These functions find the places.

```python
def _vec(e, key):   # reads the text "0.3 0 0" as the numbers [0.3, 0, 0]
    return np.array([float(v) for v in (e.get(key) if e is not None and e.get(key) else "0 0 0").split()])

def naive_position(ch):   # the wrong way: just adds the offsets, gives [0.5, 0, 0.1] for the hand
    return sum(j["xyz"] for j in ch)

def link_positions(ch, q):   # the right way: with both joints at 0 the hand is at [0, 0.5, 0.1]
    T, pos = np.eye(4), {ch[0]["parent"]: np.zeros(3)}   # T holds all the turns and shifts so far
    for j in ch:
        r, p, y = j["rpy"]
        To = np.eye(4)
        To[:3, :3] = _rot(np.array([0, 0, 1.0]), y) @ _rot(np.array([0, 1.0, 0]), p) @ _rot(np.array([1.0, 0, 0]), r)
        To[:3, 3] = j["xyz"]                       # first the offset and turn written in the file
        if j["type"] == "revolute":
            check_limit(j, q[j["name"]])
            To[:3, :3] = To[:3, :3] @ _rot(j["axis"], q[j["name"]])   # then the joint's own angle
        T = T @ To                                 # carry the turn on to the next part
        pos[j["child"]] = T[:3, 3].copy()
    return pos
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/09-reading-a-urdf -q
```

## Use It

ROS 2 (lesson 10) has `robot_state_publisher`, which does the same job as `link_positions`.

Sources: https://wiki.ros.org/urdf/XML/joint, https://github.com/ros/robot_state_publisher

## Ship It

`outputs/skill-urdf-reading-check.md` helps when a URDF position looks wrong.

## Exercises

1. The shoulder joint itself turns 90 degrees more. Where is the hand?
2. The camera's offset from the upper arm is (0, 0, 0.05). Where is it?
3. In `code/main.py`, change the wrist's `xyz="0.2 0 0"` to `xyz="0 0.2 0"`. Where is the hand now?

<details><summary>Answers</summary>

1. 180 degrees in all, so the offsets point along minus x: (-0.5, 0, 0.1).
2. (0, 0, 0.15). Turning about z does not change "up", so add 0.1 and 0.05.
3. A quarter turn sends (0, 0.2) to (-0.2, 0), so the hand is at (-0.2, 0.3, 0.1). To check, run the site mission's command, then put the number back.

Site mission: the second, (0, 0.5, 0.1). The first ignores the shoulder's turn.

</details>
