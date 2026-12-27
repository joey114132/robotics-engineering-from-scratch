# Motor and Gearbox

> Learn why a gearbox makes a heavy load feel almost weightless to the motor.

**Type:** Build   **Prerequisites:** none   **Time:** ~15 minutes

## In Plain Words

A small motor spins a heavy metal wheel through a gearbox. The wheel turns far slower than the motor shaft, so the motor feels it as much lighter than it is.

A spinning motor also makes a voltage that fights its power supply, so the faster it spins, the weaker its push.

## Key Terms

- **Torque**: a twisting push, the kind of force a motor puts on a shaft.
- **Back-EMF**: the voltage a spinning motor makes against its own supply. It weakens the push.
- **Inertia**: how hard something is to spin up. A heavy wheel has a lot.
- **Gear ratio (`N`)**: how many motor turns make one output turn. Torque grows by that number and speed shrinks by it.
- **Drive**: the electronics that power and control the motor.

## The Problem

Your robot arm moves the same way before and after you hang a heavy tool on it. The gearbox hides the heavy load from the motor's electronics (the drive).

## The Concept

This tells you how much motor a joint needs, and why one tuning keeps working when the load changes.

![Motor chain](../assets/diagram-motor-chain.png)

*Red box: faster spin, less push.*

The faster the motor spins, the more voltage it makes against its supply, so the weaker its push gets.

![Reflected inertia](../assets/diagram-reflected-inertia.png)

*The gearbox makes the load feel much lighter to the motor.*

A gearbox turns the motor many times for one turn of the load. It multiplies the push. With a big ratio the motor feels almost only its own spinning part. From the output side that part feels `N^2` times heavier.

[![Two gear ratios](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*Left: no gearbox, the motor creeps. Right: it races.*

![Torque line and spin-up](../assets/fig-motor-gearbox.png)

*Left: with a gearbox the push-against-speed line shifts but stays straight. Right: with a big ratio, loaded and bare motors spin up alike.*

<details><summary>The math (optional)</summary>

`V` is supply voltage, `w` shaft speed, `R` winding resistance and `kt` the torque constant (torque per amp). Current is `(V - kt*w) / R` and torque is `kt * current`, so torque falls on a line from the stall torque (at `w = 0`) to zero at `V / kt`. A gear ratio `N` multiplies torque by `N` and divides speed by `N`, so the motor feels the load inertia `J_L` as `J_L / N^2`. With rotor inertia `J_r = 2e-5` and `J_L = 2e-3` (kg m^2), `N = 1` feels 101 times the rotor's own inertia and needs 0.81 s instead of 8 ms to reach 63% of final speed. `N = 100` feels 1.01 times and needs 8.08 ms.

</details>

## Build It

The load torque arrives divided by `N`.

```python
def motor_torque(w, kt, R, V):
    return kt * (V - kt * np.asarray(w, float)) / R

def load_at_motor(J_load, N):
    return J_load / N**2

def inertia_sensitivity(J_rotor, J_load, N):
    return (J_rotor + load_at_motor(J_load, N)) / J_rotor
```

`spin_up()` simulates the motor speeding up. Sensitivity is how many times heavier the motor feels with the load than without; 1.0 means the drive cannot see the load.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/04-actuators-and-sensors/01-motor-and-gearbox -q
python3 phases/04-actuators-and-sensors/01-motor-and-gearbox/code/figure.py
```

## Use It

MuJoCo documents a DC motor actuator with these terms.

Sources: [MuJoCo DC motor model](https://mujoco.readthedocs.io/en/latest/_static/dcmotor.pdf), [Faulhaber DC motor calculations](https://www.faulhaber.com/en/know-how/tutorials/dc-motor-tutorial-motor-calculations-for-coreless-brush-dc-motors/); accessed 2026-11-09.

## Ship It

`outputs/skill-motor-gearbox-check.md` turns motor constants and a ratio into stall torque and load visibility.

## Exercises

Prints time to 63% of top speed, then top speed:

```bash
(cd phases/04-actuators-and-sensors/01-motor-and-gearbox/code && python3 -c "from main import *; t,w=spin_up(N=1, J_rotor=2e-5, J_load=2e-3, tau_load=0, T=60, dt=1e-4, kt=0.05, R=1, V=24); print(t[w>=0.63*w[-1]][0].round(4), 's', w[-1].round(), 'rad/s')")
```

1. Change `N=1` to `100` and compare the times.
2. Add a steady drag: change `tau_load=0` to `0.5`. What happens to the top speed?
3. Back at `N=1`, make the load `J_load` ten times heavier (`2e-2`).
