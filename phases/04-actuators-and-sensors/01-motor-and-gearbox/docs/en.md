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

A 24 V motor with 1 ohm of wire makes 0.05 V per rad/s, and pushes 0.05 Nm per amp.

```text
speed   own voltage   amps         push
0       0             24           1.2 Nm
240     12            24 - 12 = 12  0.6 Nm
480     24            24 - 24 = 0   0
```

![Motor chain](../assets/diagram-motor-chain.png)

*Blue: the supply. Purple: amps, then push. Yellow: speed. Red: its own voltage, subtracted.*

Now a wheel 100 times harder to spin up than the motor's own shaft. A gearbox divides that by the ratio twice: the wheel turns slower, and the push grows.

```text
ratio   wheel as felt     with the shaft
1       100               101 times
10      100 / 100 = 1     2 times
100     100 / 10000       1.01 times
```

At 100 the motor hardly notices the wheel.

![Reflected inertia](../assets/diagram-reflected-inertia.png)

*Yellow: the wheel. Purple: divide by the ratio squared. Blue: what the motor feels, and its shaft. Green: 1%.*

[![Two gear ratios](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*The same amber wheel. Blue: ratio 1, it creeps. Green: ratio 100, it races.*

![Torque line and spin-up](../assets/fig-motor-gearbox.png)

*Left: the motor (blue) and a gearbox of 10 (orange), ten times the push at a tenth of the speed. Right: at 100 (blue), with and without the wheel look the same.*

From the wheel's side, the motor's shaft feels ratio-squared times heavier.

<details><summary>The math (optional)</summary>

Current is `(V - kt w) / R` and torque is `kt` times current. The load inertia `J_L` feels like `J_L / N^2`. Here `J_r = 2e-5` and `J_L = 2e-3` kg m^2. Spin-up time grows with the total inertia: 0.8 s at `N = 1`, 0.008 s at `N = 100`.

</details>

## Build It

```python
def motor_torque(w, kt, R, V):   # motor_torque(240, 0.05, 1, 24) gives 0.6
    return kt * (V - kt * np.asarray(w, float)) / R

def load_at_motor(J_load, N):   # load_at_motor(2e-3, 100) gives 2e-7, ten thousand times less
    return J_load / N**2

def inertia_sensitivity(J_rotor, J_load, N):   # N 1: 101   N 10: 2   N 100: 1.01
    return (J_rotor + load_at_motor(J_load, N)) / J_rotor

def spin_up(N, J_rotor, J_load, tau_load, T, dt, kt, R, V):   # returns the times and the motor's speed at each
    J = J_rotor + load_at_motor(J_load, N)
    n = int(round(T / dt))
    w = np.zeros(n + 1)
    for k in range(n):
        w[k + 1] = w[k] + dt * (motor_torque(w[k], kt, R, V) - tau_load / N) / J
    return np.arange(n + 1) * dt, w
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/04-actuators-and-sensors/01-motor-and-gearbox -q
python3 phases/04-actuators-and-sensors/01-motor-and-gearbox/code/main.py
```

## Use It

MuJoCo documents a DC motor actuator with these terms. Behind a big ratio, sense the load on the output side.

Sources: [MuJoCo](https://mujoco.readthedocs.io/en/latest/_static/dcmotor.pdf), [Faulhaber](https://www.faulhaber.com/en/know-how/tutorials/dc-motor-tutorial-motor-calculations-for-coreless-brush-dc-motors/); accessed 2026-11-09.

## Ship It

`outputs/skill-motor-gearbox-check.md` turns motor constants and a ratio into stall torque and load visibility.

## Exercises

1. How hard does this motor push at 360 rad/s?
2. The same wheel behind a ratio of 5. How many times the shaft's own inertia does the motor feel?
3. This prints the time to reach 63% of top speed, then the top speed. Change `N=1` to `N=100`.

```bash
(cd phases/04-actuators-and-sensors/01-motor-and-gearbox/code && python3 -c "from main import *; t,w=spin_up(N=1, J_rotor=2e-5, J_load=2e-3, tau_load=0, T=20, dt=1e-4, kt=0.05, R=1, V=24); print(round(float(t[w>=0.63*w[-1]][0]),3), 's', round(float(w[-1])), 'rad/s')")
```

<details><summary>Answers</summary>

1. 0.05 x 360 = 18 V, so 24 - 18 = 6 amps and 0.3 Nm.
2. 100 / 25 = 4, plus the shaft itself: 5 times.
3. From 0.803 s to 0.008 s. The top speed stays 480 rad/s.

Site mission: near 2. The wheel is 10,000 shafts, divided by 10,000, plus the shaft itself.

</details>
