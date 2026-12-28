# Compliance in Assembly

> Learn why a stiff robot jams a peg in a tight hole, and why a gentler wrist slides it in.

**Type:** Build   **Prerequisites:** 11/01 Contact Models   **Time:** ~15 minutes

## In Plain Words

A robot arm pushes a thin peg into a tight hole, its top held a little off centre. The deeper it goes, the less the walls let it lean.

A rigid wrist will not give, so the peg wedges and friction grows until it beats the push. A wrist that gives way, called compliance, lets it slide in.

## Key Terms

- **Compliance**: the ability to give way under a force instead of holding a position rigidly.
- **Jam**: the peg stops because wall friction holds against the push.
- **Stiffness (`kx`)**: the sideways force per metre the wrist is stretched.

- **Chamfer**: a slanted hole edge that guides the peg in.

## The Problem

Picture a robot pushing a peg into a tight hole, a millimetre or less out of line. The peg stops halfway, and twice the push only goes a little deeper, then stops again.

## The Concept

The hole leaves 1 mm of room, so the peg may lean by 1 mm divided by its depth. The deeper, the straighter:

```text
20 mm deep:    1 / 20   = 0.050
33 mm deep:    1 / 33   = 0.030
34.6 mm deep:  1 / 34.6 = 0.0289
```

The stiff wrist holds the peg at a lean of 0.030. Past 33 mm the hole's edge catches it and bends it straighter. The peg's top, 50 mm up, moves sideways:

```text
(0.030 - 0.0289) x 50 mm = about 0.06 mm

stiff wrist: 100000 N/m x 0.00006 m = 6 N
soft wrist:    1000 N/m x 0.00006 m = 0.06 N
```

The stiff wrist presses harder than the 5 N push. Friction holds the peg: a jam. No friction, no jam.

![How a stiff wrist jams the peg, step by step](../assets/diagram-jam-chain.png)

*Yellow: 1 mm off. Purple: the wrist holds on. Red: less lean, the edge catches, the jam.*

![A soft wrist gives way so the peg slides in](../assets/diagram-comply.png)

*Red: stiff, 8.2 N on the walls. Green: soft, 1.2 N, it goes in.*

[![Two wrists](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Blue: the stiff wrist, jammed. Green: the soft one, all the way in. Red arrow: the wrist's sideways force.*

![Jam map](../assets/fig-jam-map.png)

*Orange: jams. Blue: goes in.*

![Stiff wrist wall force rises once the edge catches](../assets/fig-contact-forces.png)

*Orange: stiff. Grey: medium. Blue: soft. The cross is the jam.*

<details><summary>The math (optional)</summary>

The side force is `kx` times how far the wrist is held from where it wants to be. The peg is jammed when pushes inside the two friction cones can balance the wrist's push and twist.

</details>

## Build It

```python
# True when friction at the two touching points can hold the wrist's push and twist
def jammed(wr, edges):
    for idx in itertools.combinations(range(len(edges)), 3):
        A = edges[list(idx)].T
        if abs(np.linalg.det(A)) > 1e-12 and (np.linalg.solve(A, -wr) >= -1e-9).all():
            return True
    return False

# kx 1e5 -> jam at 0.0346 m,  kx 1e3 -> jam None: it goes in
def insert(p, dz=1e-4):
    th_free, zt, out = free_tilt(p), 2 * p["h"] / np.tan(p["alpha"]), {k: [] for k in ("zt", "N1", "N2", "Fx")}
    done = lambda jam: dict({k: np.array(v) for k, v in out.items()}, jam=jam, th_free=th_free)
    while zt < 0.9 * p["L"]:                                # push the tip down, 0.1 mm at a time
        th, wr, edges, c1, c2 = wedge(zt, p)                # th: the lean the hole allows here
        if th > th_free:                                    # more than the wrist wants: only the tip touches
            wr = wrist(th_free, p)
            N1, N2, jam = -wr[0], 0.0, p["push"] <= p["mu"] * -wr[0]
        else:                                               # the edge caught the peg: two walls push
            N2 = -wr[2] / c2[2]
            N1, jam = -wr[0] - N2 * c2[0], jammed(wr, edges)
        if jam:
            return done(zt)
        for k, v in zip(out, (zt, N1, N2, wr[0])):
            out[k].append(v)
        zt += dz
    return done(None)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/04-compliance-in-assembly -q
python3 phases/11-contact-and-manipulation/04-compliance-in-assembly/code/main.py
```

## Use It

Real cells use a wrist that gives sideways, or software that lets the arm give. Compare your stiffness with the jam map.

Sources: Wikipedia, "Remote center compliance" (opened 2026-11-09).

## Ship It

`outputs/skill-assembly-compliance-check.md` reviews an insertion for jam risk before you tune the push.

## Exercises

1. With 1 mm of room, how much may the peg lean at 40 mm?
2. A wrist of 10000 N/m is held 0.06 mm off. What is its side force?
3. In `code/main.py` change `push=5.0` to `push=10.0`. Does twice the push cure the jam?

<details><summary>Answers</summary>

1. 1 / 40 = 0.025.
2. 10000 x 0.00006 = 0.6 N, a tenth of the stiff one.
3. No. The stiff peg jams at 36.4 mm instead of 34.6. A softer wrist helps, a harder push hardly does.

Site mission: `3e4` jams too, deeper, at 39.1 mm. `1e4` goes in.

</details>
