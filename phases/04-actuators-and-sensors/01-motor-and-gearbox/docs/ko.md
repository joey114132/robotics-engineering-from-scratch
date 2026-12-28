# 모터와 기어박스 (Motor and Gearbox)

> 기어박스가 무거운 부하를 모터에게 거의 가볍게 느껴지게 하는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

작은 모터가 기어박스를 거쳐 무거운 쇠바퀴를 돌린다고 해 보세요. 쇠바퀴는 모터 축보다 훨씬 느리게 돌아서 모터는 쇠바퀴를 실제보다 훨씬 가볍게 느껴요.

도는 모터는 전원과 맞서는 전압도 만들어서 빨리 돌수록 미는 힘이 약해져요.

## 핵심 용어

- **Torque**: 물체를 비트는 힘입니다. 모터가 축에 가하는 힘이 이것입니다.
- **Back-EMF**: 도는 모터가 자기 전원에 맞서 만드는 전압입니다. 미는 힘을 약하게 합니다.
- **Inertia**: 물체를 돌려 속도를 올리기가 얼마나 어려운지입니다. 무거운 쇠바퀴는 값이 큽니다.
- **Gear ratio (`N`)**: 출력이 한 바퀴 돌 때 모터가 도는 바퀴 수입니다. 토크는 그 수만큼 커지고 속도는 그 수만큼 줄어듭니다.
- **Drive**: 모터에 전기를 보내고 제어하는 전자회로입니다.

## 문제

로봇 팔은 무거운 공구를 달기 전과 후에 똑같이 움직입니다. 기어박스가 무거운 부하를 모터의 전자회로(drive)가 보지 못하게 가리기 때문입니다.

## 개념

24 V 모터가 있고 코일의 저항은 1옴입니다. 이 모터는 1 rad/s 돌 때마다 0.05 V를 스스로 만들고 1 A마다 0.05 Nm로 밉니다.

```text
속도   만든 전압   전류           힘
0      0           24             1.2 Nm
240    12          24 - 12 = 12   0.6 Nm
480    24          24 - 24 = 0    0
```

빨리 돌수록 힘이 직선으로 약해집니다.

![모터의 전압과 전류와 토크와 back-EMF](../assets/diagram-motor-chain.png)

*파랑은 전원(Supply voltage)입니다. 보라는 전류(Current)와 거기서 나오는 힘(Torque)입니다. 노랑은 모터가 빨라지는 것(Motor speeds up)입니다. 빨강은 스스로 만든 전압(Back-EMF)이 커져서 전원에서 빠지는 것(subtracts)입니다.*

이제 모터 자신의 축보다 100배 돌리기 힘든 쇠바퀴를 답니다. 기어박스는 이것을 감속비로 두 번 나눕니다. 쇠바퀴가 천천히 돌아서 한 번, 기어박스가 힘을 키워 줘서 한 번입니다.

```text
감속비   느껴지는 쇠바퀴   축까지 더하면
1        100               101배
10       100 / 100 = 1     2배
100      100 / 10000       1.01배
```

감속비가 100이면 모터는 쇠바퀴를 거의 알아채지 못합니다.

![flywheel 관성을 N의 제곱으로 나눈 모습](../assets/diagram-reflected-inertia.png)

*노랑은 쇠바퀴의 관성(Flywheel inertia)입니다. 보라는 감속비의 제곱으로 나누는 것(divides by N squared)입니다. 파랑은 모터가 느끼는 몫(Motor feels)과 모터 자신의 축(Rotor inertia)입니다. 초록은 쇠바퀴가 축의 1%밖에 안 된다는 결과입니다.*

[![N = 1과 N = 100에서 같은 flywheel](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*양쪽에 같은 호박색 쇠바퀴를 달았습니다. 왼쪽(파랑)은 감속비가 1이라 모터가 기어갑니다. 오른쪽(초록)은 감속비가 100이라 모터가 달립니다.*

![토크-속도 직선과 기동 곡선](../assets/fig-motor-gearbox.png)

*왼쪽에서 파랑은 모터 축(motor shaft)이고 주황은 감속비 10인 기어박스를 거친 출력 축(output shaft)입니다. 힘은 열 배이고 속도는 10분의 1입니다. 오른쪽에서 감속비가 100이면(파랑) 쇠바퀴가 있을 때(with load, 실선)와 없을 때(no load, 점선)가 겹칩니다.*

쇠바퀴 쪽에서 보면 반대입니다. 모터의 축이 감속비의 제곱만큼 무겁게 느껴집니다.

<details><summary>The math (optional)</summary>

전류는 `(V - kt w) / R`이고 토크는 전류에 `kt`를 곱한 값입니다. 부하 관성 `J_L`은 `J_L / N^2`으로 느껴집니다. 여기서 `J_r = 2e-5`이고 `J_L = 2e-3` kg m^2입니다. 속도를 올리는 시간은 관성의 합에 비례해서 `N = 1`에서 0.8초, `N = 100`에서 0.008초입니다.

</details>

## 만들기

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

## 실제 도구로 보기

MuJoCo 문서에 이 항들을 쓰는 DC motor actuator가 설명되어 있습니다. 감속비가 크면 모터의 전류를 봐도 부하가 거의 드러나지 않습니다. 무언가에 닿는 것을 느끼려면 출력 쪽에 센서를 다세요.

출처 (2026년 11월 9일 접속):

- [MuJoCo DC motor model](https://mujoco.readthedocs.io/en/latest/_static/dcmotor.pdf)
- [Faulhaber DC motor calculations](https://www.faulhaber.com/en/know-how/tutorials/dc-motor-tutorial-motor-calculations-for-coreless-brush-dc-motors/)

## 결과물

`outputs/skill-motor-gearbox-check.md`는 모터 상수와 감속비로 stall torque와 부하가 보이는 정도를 계산하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 이 모터는 360 rad/s에서 얼마의 힘으로 밀까요?
2. 같은 쇠바퀴를 감속비 5인 기어박스 뒤에 답니다. 모터는 자기 축의 몇 배를 느낄까요?
3. 아래 명령은 최고 속도의 63%에 닿는 시간과 최고 속도를 출력합니다. `N=1`을 `N=100`으로 바꿔 보세요.

```bash
(cd phases/04-actuators-and-sensors/01-motor-and-gearbox/code && python3 -c "from main import *; t,w=spin_up(N=1, J_rotor=2e-5, J_load=2e-3, tau_load=0, T=20, dt=1e-4, kt=0.05, R=1, V=24); print(round(float(t[w>=0.63*w[-1]][0]),3), 's', round(float(w[-1])), 'rad/s')")
```

<details><summary>정답</summary>

1. 0.05 x 360 = 18 V이므로 전류는 24 - 18 = 6 A이고 힘은 0.3 Nm입니다.
2. 100 / 25 = 4에 축 자신을 더해 5배입니다.
3. 0.803초에서 0.008초로 줄어듭니다. 최고 속도는 480 rad/s로 그대로입니다.

사이트 미션: 2 근처입니다. 쇠바퀴가 축 10,000개만큼인데 10,000으로 나뉘고 거기에 축 자신이 더해집니다.

</details>
