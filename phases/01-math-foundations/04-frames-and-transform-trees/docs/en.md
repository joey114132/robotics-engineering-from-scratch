# Frames and Transform Trees

> Learn a naming habit that stops you mixing up which part's view a position is measured from.

**Type:** Build   **Prerequisites:** 01/01 Rotations and SE(3)   **Time:** ~15 minutes

## In Plain Words

A camera on a mast reports a cup's position from its own view, but the arm needs it from its base. Each part's place is stored relative to the part it hangs from. Multiplying these placements along the chain from one part to the other converts a position between their views.

## Key Terms

- **Frame**: a set of x, y, z directions attached to a part, such as the camera or the base.
- **Transform**: the numbers that convert a position from one frame's view to another's.
- **Transform tree**: a map where each frame hangs off exactly one parent frame.
- **Transform name (`T_to_from`)**: a name that says which frame you convert into (first) and which you start from (second).
- **Shared parent**: the nearest frame above two frames on the tree, where their paths meet.
- **tf2**: the ROS 2 library that stores a transform tree.

## The Problem

The arm needs the cup's position from its own base. Someone multiplies in the wrong order, or turns the wrong one around (inverts it), and gets a valid-looking spot in the wrong place.

## The Concept

Each part of a robot sees the world from its own spot, so every reading must be converted. The camera sits at (0.5, 0, 0.4), turned half around, and sees the cup at (0.2, 0, 0.5).

```text
T_base_cam: a half turn, then a shift
half turn flips x and y:
(0.2, 0, 0.5) to (-0.2, 0, 0.5)
add (0.5, 0, 0.4): (0.3, 0, 0.9)
that is the cup seen from the base

the hand is at (0.3, 0, 0.7), not turned
0.3 - 0.3 = 0,  0.9 - 0.7 = 0.2
cup seen from the hand: (0, 0, 0.2)
```

[![One cup measured from the camera, the base and the hand](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*One cup, three arrows: from the camera (blue), the base (green) and the hand (short amber).*

Name every transform with both ends. When you multiply, the inner names must match, and they cancel.

```text
T_base_cam @ T_cam_cup = T_base_cup   right
T_cam_cup @ T_base_cam    cup, base   wrong
```

![Cost of a wrong product](../assets/fig-wrong-order-error.png)

*How far off the cup lands as the camera turns. Orange: order swapped. Blue: one transform turned around by mistake.*

![A tree with one parent per frame](../assets/diagram-tf-tree.png)

*Each arrow is one transform. The camera and the hand (purple) hang off the base (blue).*

One parent each means one path to the top. A second parent would give two answers, so the code refuses it.

![Lookup climbs to the shared parent](../assets/diagram-tf-lookup.png)

*Climb from both ends (blue), meet at the shared parent (yellow), combine (green).*

No shared parent, no answer: the code stops with an error.

<details><summary>The math (optional)</summary>

`T_a_b @ T_b_c = T_a_c`, and the inverse of `T_a_b` is `T_b_a`. So `T_tool_cup = inv(T_base_tool) @ T_base_cup`. For the camera above, the swapped product puts the cup at (0.7, 0, 0.9), 0.4 m off.

</details>

## Build It

Two methods of the class `TFTree`:

```python
def _to_ancestor(self, frame, ancestor):   # multiplies the transforms while climbing: cup, cam, base
    T = np.eye(4)
    while frame != ancestor:
        T, frame = self.T[frame] @ T, self.parent[frame]
    return T

def lookup(self, to, frm):   # lookup("tool", "cup") gives T_tool_cup: the cup as the hand sees it
    up_to, up_from = self._up(to), self._up(frm)
    common = next((f for f in up_from if f in up_to), None)   # the shared parent
    if common is None:
        raise ValueError(f"{to} and {frm} are in different trees")
    return invert_T(self._to_ancestor(to, common)) @ self._to_ancestor(frm, common)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/04-frames-and-transform-trees -q
python3 phases/01-math-foundations/04-frames-and-transform-trees/code/main.py
```

## Use It

ROS 2's `tf2` keeps the same tree. Its `lookup_transform` also takes the frame you want the answer in first.

Sources: signature checked in `tf2_ros/buffer.py` of the local ROS 2 Jazzy install.

## Ship It

`outputs/skill-frame-naming-review.md` checks transform products and frame names.

## Exercises

1. What is T_base_tool @ T_tool_finger? Is T_base_cam @ T_tool_cup valid?
2. The hand moves down to (0.3, 0, 0.6). Where does it see the cup?
3. Add the line `    t.add("cam", "tool", np.eye(4))` at the end of `code/main.py`. What happens?

<details><summary>Answers</summary>

1. T_base_finger. The second is not valid: cam and tool do not match.
2. 0.9 - 0.6 = 0.3, so (0, 0, 0.3).
3. It stops with "cam already has a parent". Remove the line afterwards.

Site mission: [0.339 -0.1 -0.419], not the old numbers with flipped signs. The hand and the camera face different ways, so the same gap reads differently in each frame.

</details>
