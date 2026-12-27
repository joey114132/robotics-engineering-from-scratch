# Lyapunov 안정성을 검사로 확인하기

> 에너지 같은 수 하나로 컨트롤러가 어떤 출발 상태에서도 안정한지 확인하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 03/04 PID와 튜닝, 03/06 LQR   **시간:** 약 15분

## 쉽게 말하면

관절에 매달린 팔을 한쪽으로 살짝 밀어 보세요. 팔은 흔들리고 브레이크가 에너지를 빼 가서 흔들릴 때마다 폭이 작아져요. 움직임의 에너지와 높이의 에너지를 더한 수는 줄어들기만 해요.

Lyapunov function이 바로 이런 에너지 같은 수예요. 브레이크가 너무 늦게 반응하면 흔들림과 같은 방향으로 밀어서 에너지를 오히려 더할 수 있어요.

## 핵심 용어

- **State**: 한순간의 팔의 각도와 속도입니다.
- **Lyapunov function (`V`)**: 목표에서는 0이고 다른 곳에서는 양수인 에너지 같은 수입니다. 이 수가 오르지 않으면 목표 가까이에서 시작한 상태는 계속 가까이에 머뭅니다.
- **Slope (`vdot`)**: 시스템이 움직이면서 에너지 같은 수가 얼마나 빨리 변하는지입니다.
- **Level set**: 에너지 같은 수가 같은 모든 상태를 곡선으로 그린 것입니다.
- **Counterexample**: 기울기가 양수인 상태 하나입니다. 이 에너지 같은 수는 시험을 통과하지 못하지만 다른 수는 통과할 수 있습니다.
- **PD control**: 각도에는 스프링을, 각속도(각도가 얼마나 빨리 변하는지)에는 브레이크를 거는 제어입니다.

## 문제

로봇의 컨트롤러를 조정한 뒤 시뮬레이션 한 번으로 시험했더니 시스템이 가라앉았습니다. 하지만 정지 상태에서 시작한 실행은 시스템이 불안정해도 움직이지 않습니다. 또 출발점 하나로는 발산하는 구석을 놓칠 수 있습니다.

## 개념

사람 가까이에 있는 로봇은 어떤 출발 상태에서도 안정해야 하므로 운 좋은 실행 한 번으로는 부족합니다. 요령은 시스템이 움직이면서 줄어들기만 해야 하는 에너지 같은 수입니다. 그 기울기만 확인하면 되고 움직임 방정식을 풀 필요는 없습니다.

이 팔의 기울기는 `-(c + kd) w^2`입니다. `c`는 마찰, `kd`는 브레이크, `w`는 속도입니다. 그래서 `c + kd >= 0`이면 절대 올라가지 않습니다.

![Lyapunov 시험](../assets/diagram-lyapunov-logic.png)

*수를 고르고 여러 상태에서 그 기울기를 확인합니다.*

[![정지, 건드림, damping이 있는 팔](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*왼쪽은 정지 상태입니다. 가운데(파랑)는 브레이크가 움직임과 같은 방향으로 밀어서 흔들림이 커집니다. 오른쪽(초록)은 자리를 잡습니다.*

![실행 한 번과 표본 검사](../assets/diagram-lyapunov-sweep.png)

*정지 상태는 안정해 보이지만 여러 출발 상태를 훑으면 나쁜 기울기가 바로 나옵니다.*

![화살표와 level set](../assets/fig-lyapunov-level-sets.png)

*화살표 하나는 상태 하나가 향하는 곳을 보여 줍니다(가로축이 각도, 세로축이 각속도). 주황 화살표는 바깥을 향해서 에너지가 커집니다.*

![늦게 도착한 속도 신호](../assets/fig-lyapunov-delay.png)

*속도를 0.1초 늦게 보면 괜찮고 0.3초 늦으면 에너지가 올라갑니다.*

<details><summary>The math (optional)</summary>

PD 진자에서는 `V = 1/2 w^2 + (g/l)(1 - cos q) + 1/2 kp q^2`을 잡습니다. 그러면 `dV/dt = -(c + kd) w^2`(마찰 `c`)이고 `dV/dt <= 0`이 모든 곳에서 성립하는 것은 정확히 `c + kd >= 0`일 때입니다.
`kd = -1`과 `c = 0.1`이면 `dV/dt = 0.9 w^2`이고 `w = 2` rad/s일 때 V는 초당 3.6씩 커집니다. 영상은 팔을 0.1 rad 건드려 시작하고 초록은 `kd = 2`입니다. 늦은 신호 그림에서는 `kd = 5`이고 지연은 300 ms입니다.

</details>

## 만들기

`check()`는 상태를 많이 시험해서 가장 큰 기울기와 그 위치를 알려 줍니다.

```python
grad = np.array([(V(x + h*e, p) - V(x - h*e, p)) / (2*h) for e in np.eye(2)])
vdot = grad @ f(x, p)          # dV/dt along the motion
```

테스트는 기울기가 공식과 맞는지, 안정한 설정이 통과하는지, 음의 브레이크나 늦은 속도가 잡히는지 확인합니다. 표본 검사가 깨끗해도 증거일 뿐 증명은 아닙니다. 기울기가 양수인 상태 하나는 이 V만 탈락시키고 다른 V는 아직 쓸 수 있습니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/09-lyapunov-stability -q
python3 phases/03-dynamics-and-control/09-lyapunov-stability/code/figure.py
```

## 실제 도구로 보기

SciPy의 `minimize`로 `-vdot`가 작아지는 상태를 찾아보세요. 찾은 상태에서 `vdot`가 양수이면 이 V의 반례입니다. 증명에는 전문 수학 도구가 필요합니다.

## 결과물

`outputs/skill-lyapunov-check.md`는 안정성 주장을 후보 V와 표본 검사로 바꿉니다.

## 연습 문제

1. 브레이크를 음수로 두고 검사가 실패하는 것을 보세요.
2. 컨트롤러가 속도를 늦게 보게 하고 처음 실패하는 지연을 찾으세요(`V`는 9.51에서 시작합니다).
```bash
(cd phases/03-dynamics-and-control/09-lyapunov-stability/code && python3 -c "from main import *; p=dict(DEFAULT,kd=5.0); [print(d, simulate(p,[1.0,0.0],delay=d)[-1].round(3)) for d in (0.0,0.1,0.2,0.3)]")
```
3. 스프링을 0으로 두고 에너지가 어떻게 되는지 보세요.
