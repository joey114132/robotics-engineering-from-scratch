# Where M(q) Comes From: Deriving Arm Dynamics

> Learn where an arm's inertia numbers come from, so you can rebuild them when the robot changes.

**Type:** Build   **Prerequisites:** 02/03 Jacobians, 03/05 Computed Torque   **Time:** ~15 minutes

## In Plain Words

A two-link desk arm swings freely with no motor pushing. The swinging forearm tugs the upper arm along, so the two joints cannot be handled one at a time.

A step of calculus (in the fold) turns the arm's energy of motion into the inertia matrix and that tugging. A second method that adds up forces must give the same answer.

## Key Terms

- **Joint angles (`q`)**: how far each joint has turned.
- **Torque**: a twisting push, such as a motor's push on a joint.
- **Kinetic energy**: the energy something has because it is moving.
- **Inertia matrix (`M`)**: a table of four numbers saying how heavy the arm feels to each joint, and how the joints tug on each other.
- **Fast-motion torques (`h`)**: twisting pushes that appear when the arm moves fast, because how heavy it feels changes with its pose.
- **Lagrange equation**: a rule that turns the arm's energy of motion into joint torques (the maths is in the fold).

## The Problem

You bolt a heavier tool onto the arm, and the formulas for its inertia and swing forces no longer match. One mistyped sign and the program steering the arm works from the wrong arm model.

## The Concept

Turn one joint at 1 rad/s and double its energy: that is one number of `M`. Links of 1 and 1.5 kg, elbow straight:

```text
shoulder only: energy 0.54
   2 x 0.54   = 1.08    shoulder's number
elbow only:    energy 0.0925
   2 x 0.0925 = 0.185   elbow's number
both at once:  energy 1.0425
   1.0425 - 0.54 - 0.0925 = 0.41   the tug
```

Both together cost more than the two alone. That extra ties the joints.

```text
elbow straight    elbow at 90 degrees
1.08   0.41       0.63   0.185
0.41   0.185      0.185  0.185
```

[![Energy bars](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue and light blue: each joint alone. Amber: both together. The difference is the tug, and it changes with the elbow.*

![Where the tugging torque comes from](../assets/diagram-energy-parts.png)

*Blue: the energy. Green: `M`. Yellow: `M` changes with the elbow, so fast motion adds torques. Purple: the sum.*

A second road adds up forces link by link, without energy.

![Two roads, one torque](../assets/diagram-two-roads.png)

*Green: both roads must agree, or one has a bug.*

In a free swing nothing pushes, so the energy must stay the same.

![M and wrong-sign energy](../assets/fig-inertia-and-energy.png)

*Left: `M` against the elbow angle, dashed for a 3 kg forearm. Right: the right sign (blue) keeps its energy; a flipped one (orange) does not.*

<details><summary>The math (optional)</summary>

`T = 1/2 qd' M(q) qd` for joint speeds `qd`. The Lagrange equation `tau = d/dt(dT/dqd) - dT/dq` gives `tau = M qdd + h`. The torques in `h` are called Coriolis and centripetal, and they exist because `M` depends on `q` (Craig, ch. 6).

</details>

## Build It

```python
def kinetic(q, qd, p):   # elbow straight: only the shoulder at 1 rad/s gives 0.54, both joints give 1.0425
    perp = lambda a: np.array([-np.sin(a), np.cos(a)])
    v1 = p["lc1"] * qd[0] * perp(q[0])
    v2 = p["l1"] * qd[0] * perp(q[0]) + p["lc2"] * (qd[0] + qd[1]) * perp(q[0] + q[1])
    return 0.5 * (p["m1"] * v1 @ v1 + p["m2"] * v2 @ v2 + p["I1"] * qd[0] ** 2 + p["I2"] * (qd[0] + qd[1]) ** 2)

def mass(q, p):   # elbow straight: [[1.08, 0.41], [0.41, 0.185]]
    e = np.eye(2)                                  # e[0]: only the shoulder moves   e[1]: only the elbow
    T = lambda v: kinetic(q, v, p)
    off = T(e[0] + e[1]) - T(e[0]) - T(e[1])       # 1.0425 - 0.54 - 0.0925 = 0.41
    return np.array([[2 * T(e[0]), off], [off, 2 * T(e[1])]])

def lagrange_tau(q, qd, qdd, p, h_sign=1):   # the energy road; h_sign=-1 puts the mistake in on purpose
    dM = [(mass(q + E * e, p) - mass(q - E * e, p)) / (2 * E) for e in np.eye(2)]
    dMdt = sum(dM[k] * qd[k] for k in range(2))
    dTdq = np.array([(kinetic(q + E * e, qd, p) - kinetic(q - E * e, qd, p)) / (2 * E) for e in np.eye(2)])
    return mass(q, p) @ qdd + h_sign * (dMdt @ qd - dTdq)
```

`newton_euler()` in the same file is the force road.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/07-deriving-arm-dynamics -q
python3 phases/03-dynamics-and-control/07-deriving-arm-dynamics/code/main.py
```

## Use It

MuJoCo computes the same table with `mj_fullM`.

Sources: [MuJoCo API reference](https://mujoco.readthedocs.io/en/stable/APIreference/APIfunctions.html), checked 2026-11-10.

## Ship It

`outputs/skill-arm-dynamics-derivation-check.md` checks a dynamics model.

## Exercises

1. With the elbow fully folded, the energies are 0.09 (shoulder only), 0.0925 (elbow only) and 0.1425 (both). Write the table.
2. Elbow straight, only the shoulder turns, now at 2 rad/s. What is the energy?
3. In `code/main.py`, change `[0.3, 1.0]` to `[0.3, 0.0]`, a straight elbow. What does the `M =` line print?

<details><summary>Answers</summary>

1. 0.18 and 0.185, tied by 0.1425 - 0.09 - 0.0925 = -0.04. A negative tug: folded, the links partly cancel.
2. Half of 1.08 x 2 x 2, which is 2.16 J: four times 0.54.
3. The table above, 1.08, 0.41, 0.41 and 0.185. Put it back afterwards.

Site mission: `h_sign` 1 stays at zero. The wrong sign drifts more, 0.869 J against 0.189.

</details>
