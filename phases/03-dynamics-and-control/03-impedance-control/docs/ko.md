# 임피던스 제어 (Impedance Control)

> 로봇 관절이 spring과 damper처럼 되밀게 만들어 손이 닿았을 때 부드럽게 반응하게 하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 03/01 샘플링 한계, 03/02 중력 보상   **시간:** 약 15분

## 쉽게 말하면

작은 로봇 팔의 손을 손가락 하나로 밀어 보세요. 모터는 관절이 damper가 달린 spring처럼 반응하게 해요. damper는 움직임에 저항해요. 그런 반응을 impedance라고 해요.

spring이 뻣뻣할수록 같은 힘을 받아도 덜 움직이고 버텨요. damper는 팔이 멈추는 자리를 바꾸지 않아요. 대신 팔이 앞뒤로 출렁이다가 멈출지 미끄러지듯 멈출지를 바꿔요.

## 핵심 용어

- **Impedance**: 관절을 밀었을 때 spring과 damper처럼 되미는 방식입니다.
- **Deflection**: 힘에 밀려 관절이 원래 자세에서 움직인 거리입니다.
- **Stiffness (`K`)**: deflection 한 단위당 되미는 힘입니다.
- **Damping (`D`)**: 속도를 거스르는 저항입니다.
- **Damping ratio (`zeta`)**: damper가 관절의 출렁임을 얼마나 세게 줄이는지입니다. 1이면 미끄러지듯 멈추고 1보다 작으면 출렁입니다.
- **Overshoot**: 최종 위치를 지나쳤다가 돌아오는 것입니다.

## 문제

뻣뻣한 로봇 팔은 손이 닿을 때마다 최대 힘으로 맞섭니다. 컵을 건네는 로봇은 사람이 받을 때 조금 물러나야 합니다. 그래서 밀면 팔이 미리 알 수 있는 작은 거리만큼만 움직입니다.

## 개념

관절은 spring이 미는 힘과 사람이 미는 힘이 같아지는 곳에서 멈춥니다.

```text
멈추는 각도 = 미는 힘 / stiffness
힘 2 Nm, K 100:  2 / 100 = 0.02 rad
힘 2 Nm, K 200:  2 / 200 = 0.01 rad
```

[![같은 힘, 서로 다른 stiffness](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*빨간 화살표는 같은 힘입니다. 파란 팔은 K가 100입니다. 초록 팔은 K가 200이라 절반만 움직입니다. 호박색 공은 저마다 멈출 자리입니다. 움직임은 15배로 크게 그렸습니다.*

거꾸로 쓰면 K를 고를 수 있습니다. 가장 큰 힘을 허용하는 가장 큰 움직임으로 나눕니다.

```text
20 N, 최대 2 cm = 0.02 m
K = 20 / 0.02 = 1000 N/m
```

![스프링, damper, 중력 feedforward가 한 관절에 작용합니다](../assets/diagram-impedance-structure.png)

*파랑은 모터가 더하는 세 가지입니다. spring과 damper와 중력 몫(Gravity feedforward)입니다. 노랑은 손을 미는 손가락(Finger pushes the hand)입니다. 보라는 관절이고 초록은 멈춘 자리(At rest)입니다.*

그 자리까지 어떻게 가는지는 damper가 정합니다. inertia `J`가 1이고 K가 100이라고 합시다.

```text
D = 2 x ratio x (K x J)의 제곱근
ratio 1:    2 x 1   x 10 = 20  미끄러지듯
ratio 0.2:  2 x 0.2 x 10 = 4   출렁임
```

![step 응답과 K에 따른 처짐](../assets/fig-impedance-response.png)

*왼쪽에서 ratio(zeta) 0.2인 주황은 지나쳤다가 돌아옵니다. 0.7(파랑)은 거의 지나치지 않고 1(회색)은 전혀 지나치지 않습니다. 모두 F / K에서 멈춥니다. 오른쪽은 stiffness가 클수록 덜 움직인다는 그림입니다.*

![K와 D 고르기](../assets/diagram-impedance-recipe.png)

*번호를 따라가세요. 노랑은 가장 큰 힘과 허용하는 움직임(budget)입니다. 보라는 K를 고르고 이어서 D를 고르는 것입니다. 초록은 loop 검사(Check full loop sampling limit)입니다.*

loop는 명령을 한 단계 동안 그대로 유지합니다. 그래서 spring과 damper를 함께 검사합니다. damper만 검사하면 너무 뻣뻣한 spring을 놓칩니다.

```text
dt^2 K/J + 2 dt D/J 가 4보다 작아야 함
dt: 한 단계의 시간(초)    J: inertia
```

<details><summary>The math (optional)</summary>

`tau = K (q_des - q) - D qd + tau_g`이고 damping ratio는 `zeta = D / (2 sqrt(K J))`입니다.
위 검사에서 `J = 1`, `dt = 0.001`, `K = 100`, `D = 20`이면 0.04입니다.
`K = 10000`, `D = 1`, `dt = 0.1`이면 100.2이고 관절이 폭주합니다.

</details>

## 만들기

```python
def impedance_torque(q, qd, q_des, K, D, tau_g):   # joint 0.01 rad too far, at rest, K 100: 100 x -0.01 = -1 Nm, pushing back
    return K * (q_des - q) - D * qd + tau_g

def damping_for_zeta(K: float, J: float, zeta: float) -> float:   # damping_for_zeta(100, 1, 1) gives 20
    return 2.0 * zeta * np.sqrt(K * J)

def simulate(J: float, K: float, D: float, f_ext: float, dt: float, n: int) -> np.ndarray:   # a push of 2 Nm ends at 0.02 rad
    q = qd = 0.0
    out = np.empty(n)
    for i in range(n):
        tau = impedance_torque(q, qd, 0.0, K, D, tau_g=0.0)
        qd += dt * (tau + f_ext) / J   # new speed first, then the new angle (lesson 8)
        q += dt * qd
        out[i] = q
    return out
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/03-impedance-control -q
python3 phases/03-dynamics-and-control/03-impedance-control/code/main.py
```

## 실제 도구로 보기

사람에게 물건을 건네는 로봇은 낮은 K를 쓰고 드릴로 구멍을 뚫는 로봇은 높은 K를 씁니다.

## 결과물

`outputs/skill-impedance-check.md`는 `K`와 `D`가 허용한 움직임 안에 드는지 확인하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 사람이 5 Nm까지 밀 수 있고 관절은 최대 0.05 rad만 움직여야 합니다. K는 얼마일까요?
2. K가 400이고 inertia가 1입니다. ratio가 1이 되는 D는 얼마일까요?
3. `code/main.py`에서 `2.0, 1e-3`을 `4.0, 1e-3`으로 바꿔 두 배로 미세요. 관절은 어디에서 멈출까요?

<details><summary>정답</summary>

1. 5 / 0.05 = 100입니다. 1 rad당 100 Nm입니다.
2. 2 x 1 x 20 = 40입니다.
3. 4 / 100 = 0.04 rad이고 `steady` 뒤에 나옵니다. ratio가 여전히 0.2라서 peak는 약 0.061입니다. 나중에 숫자를 되돌리세요.

사이트 미션: `peak`와 `steady`가 같고 둘 다 약 0.02입니다. ratio가 1이면 관절이 지나치지 않습니다.

</details>
