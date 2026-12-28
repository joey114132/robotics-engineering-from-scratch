# 토크 모드와 position 모드 (Torque vs Position Modes)

> 관절에 부드럽게 움직이라고 해도 뻣뻣하게 버티는 이유와 그 해결책을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

로봇 팔의 손을 위로 밀어 보세요. 관절 안에서는 drive가 손을 목표 각도 쪽으로 세기가 정해진 스프링처럼 끌어당겨요. 프로그램이 더 부드러운 스프링을 요청해도 position 모드에서는 drive가 그 요청을 무시해요.

토크 모드에서는 프로그램이 끌어당기는 힘을 직접 정해요.

## 핵심 용어

- **Torque mode**: 프로그램이 drive에 얼마나 세게 비틀지 알려 주면 drive가 그대로 따르는 방식입니다.
- **Position mode**: 프로그램은 목표 각도만 주고 토크는 drive 자신의 제어 코드(controller)가 정하는 방식입니다.
- **PD controller**: 목표 각도에서 얼마나 떨어졌는지에 비례해 끌어당기고 속도에 비례해 제동하는 controller입니다.
- **Gain**: controller가 얼마나 세게 반응할지 정하는 숫자입니다. 클수록 세게 당깁니다.
- **Stiffness (`K`)**: 오차 1 radian(각도 단위)당 토크입니다. 값이 크면 관절이 밀려도 잘 버팁니다.
- **Admittance layer**: 미는 힘을 재고 그만큼 목표를 옮겨서 관절이 부드럽게 움직이게 하는 코드입니다.

## 문제

부드러운 스프링처럼 밀려나야 하는 로봇 팔을 밀었는데 뻣뻣하게 버팁니다. drive는 그 요청을 전혀 듣지 못했습니다.

## 개념

부드러운 스프링 `K = 20`을 요청하고 2 Nm(뉴턴미터, 비트는 힘의 단위)로 밉니다. 관절이 얼마나 밀리는지 계산합니다.

```text
밀리는 각도 = 미는 힘 / 스프링

토크 모드, 내가 정한 스프링:
  2 / 20  = 0.1 rad
position 모드, drive의 스프링:
  2 / 400 = 0.005 rad
```

position 모드에서는 20배 덜 밀립니다. 요청한 20은 모터까지 가지 못합니다.

![누가 토크를 정하는가](../assets/diagram-mode-loops.png)

*파랑은 내 프로그램(Your code)입니다. 보라는 내가 정한 토크 명령(Torque command)이고 빨강은 drive 안의 고정된 스프링(Drive's PD, fixed kp_in)입니다. 노랑은 위로 밀린 관절(Arm joint pushed up)입니다.*

drive가 위치 명령만 받는다면 admittance layer를 씁니다. 원하는 만큼 목표를 옮기는 방법입니다.

```text
목표가 옮겨 간 각도  2 / 20  = 0.1 rad
drive 스프링의 몫    2 / 400 = 0.005 rad
합계                 0.105 rad
느껴지는 스프링      2 / 0.105 = 19
```

[![admittance 영상](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*빨간 화살표는 미는 힘이고 호박색 공은 목표입니다. 파란 팔은 position 모드라 거의 밀리지 않습니다. 초록 팔은 admittance layer가 목표를 위로 옮겨서 함께 올라갑니다.*

![모드 선택지](../assets/diagram-mode-options.png)

*초록은 토크 명령을 받는 drive(Drive takes torque commands)이고 어떤 K와 D도 쓸 수 있습니다. 노랑은 위치 명령만 받는 drive(Drive takes only position commands)입니다. 빨강은 그때 남는 방법으로 안쪽 gain을 고치거나 admittance를 쓰는 것입니다.*

![외력 응답과 강성](../assets/fig-mode-stiffness.png)

*파랑은 토크 모드, 주황은 position 모드, 회색 점선은 admittance layer를 더한 것입니다. 왼쪽은 관절 각도(joint angle, 단위는 1000분의 1 rad)입니다. 오른쪽은 요청한 스프링(requested)과 느껴지는 스프링(felt)입니다. 주황은 무엇을 요청해도 400입니다.*

<details><summary>The math (optional)</summary>

관절은 `J*qdd = tau - b*qd + tau_ext`를 따르고 `tau_ext`가 미는 힘입니다. 멈추면 `tau = -tau_ext`이므로 토크 모드는 `tau_ext / K`만큼, position 모드는 `tau_ext / kp_in`만큼 밀립니다. layer를 더하면 `tau_ext * (1/K + 1/kp_in)`이라서 `kp_in`보다 뻣뻣해질 수 없습니다.

</details>

## 만들기

```python
def run(mode, q_des=0.0, K=20.0, D=None, push=2.0, kp_in=400.0, kd_in=40.0, J=0.1, b=0.05, T=3.0, dt=1e-4, t_push=0.5):
    D = 1.4 * np.sqrt(K * J) if D is None else D
    n = int(round(T / dt))
    q, qd = 0.0, 0.0                                # joint angle and speed
    out = np.zeros(n + 1)
    for k in range(n):
        ext = push if k * dt >= t_push else 0.0     # the push starts at 0.5 s
        if mode == "torque":
            tau = K * (q_des - q) - D * qd          # your spring, K = 20
        elif mode == "position":
            tau = kp_in * (q_des - q) - kd_in * qd  # the drive's spring, 400. K is not in this line
        elif mode == "admittance":
            tau = kp_in * (q_des + ext / K - q) - kd_in * qd   # the target moves by push / K = 0.1
        else:
            raise ValueError(f"unknown mode {mode!r}")
        qd += dt * (tau - b * qd + ext) / J
        q += dt * qd
        out[k + 1] = q
    return np.arange(n + 1) * dt, out               # times and angles

# felt_stiffness("torque", 20) -> 20,  ("position", 20) -> 400,  ("admittance", 20) -> 19.05
def felt_stiffness(mode, K, push=2.0, q_des=0.0, **kw):
    _, q = run(mode, q_des=q_des, K=K, push=push, **kw)
    return push / (q[-1] - q_des)                   # 2 / 0.1 = 20
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/04-actuators-and-sensors/02-torque-vs-position-modes -q
python3 phases/04-actuators-and-sensors/02-torque-vs-position-modes/code/main.py
```

## 실제 도구로 보기

ros2_control(ROS 2의 모터 제어 프레임워크)에서는 관절마다 position이나 effort(토크)처럼 받을 수 있는 명령을 선언합니다.

출처 (2026년 11월 9일 접속):

- [ros2_control full tutorial](https://control.ros.org/master/doc/ros2_control_demos/example_7/doc/userdoc.html)

## 결과물

`outputs/skill-drive-mode-check.md`는 drive가 부드러운 스프링처럼 움직일 수 있는지 가리는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 3 Nm로 밀면서 30을 요청합니다. drive의 스프링은 400입니다. 토크 모드와 position 모드에서 관절이 각각 몇 rad 밀릴까요?
2. 같은 drive에서 admittance layer가 400을 요청합니다. 2 Nm로 밀면 스프링이 얼마로 느껴질까요?
3. `code/main.py`에서 `felt_stiffness(mode, 20.0)`을 `felt_stiffness(mode, 10.0)`으로 바꾸세요. 어느 줄이 바뀔까요?

<details><summary>정답</summary>

1. 토크 모드는 3 / 30 = 0.1 rad이고 position 모드는 3 / 400 = 0.0075 rad입니다.
2. 2 / 400 + 2 / 400 = 0.01 rad이고 2 / 0.01 = 200입니다. 두 스프링이 밀리는 각도가 더해집니다.
3. 토크 모드는 20에서 10으로, admittance는 19.05에서 9.76으로 바뀝니다. position 모드는 400 그대로입니다.

사이트 미션: 약 100(100.19)입니다. drive의 gain이 이기고 내가 보낸 20은 아무것도 바꾸지 못합니다.

</details>
