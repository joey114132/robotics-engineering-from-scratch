# MuJoCo 첫걸음

> simulator가 물체를 아주 작은 시간 스텝으로 움직이는 법, 잘못된 스텝이 없던 에너지를 만드는 이유, 그리고 한 줄짜리 해결책을 배웁니다.

**유형:** 만들기   **선수 지식:** 00/07 Python 환경과 numpy   **시간:** 약 15분

## 쉽게 말하면

공을 막대에 매달아 그네처럼 놓아 보세요. 아무것도 공을 늦추지 않으면 놓은 곳보다 높이 올라가지 않아요.

컴퓨터는 공을 아주 작은 시간 단위로 나눠 움직여요. 한 단계마다 속도를 먼저 바꾸고 공을 옮겨요. 바뀌기 전 속도로 옮기면 단계마다 에너지가 조금씩 더해져서 흔들림이 커져요. 새 속도로 옮기면 해결돼요.

## 핵심 용어

- **Time step (`dt`)**: 시간 스텝입니다. 컴퓨터가 한 번에 시간을 얼마나 앞으로 넘기는지를 말하고 여기서는 100분의 몇 초입니다.
- **Simulation**: 시뮬레이션입니다. 작은 시간 스텝을 여러 번 되풀이해서 물체가 어떻게 움직일지 예측하는 프로그램입니다.
- **Pendulum**: 진자입니다. 막대 끝에 달려 중력으로 흔들리는 추입니다.
- **Period**: 주기입니다. 한 번 갔다가 돌아오는 데 걸리는 시간입니다.
- **Explicit / semi-implicit Euler**: 스텝을 밟는 두 방법입니다. explicit는 옛 속도로 옮기고 semi-implicit는 새 속도로 옮깁니다. Euler(오일러)는 사람 이름입니다.
- **MuJoCo**: 우리 반복문과 비교할 완성된 무료 simulator입니다.

## 문제

물리 반복문을 베껴서 진자를 돌려 봅니다. 흔들릴 때마다 조금씩 높이 올라가다가 결국 한 바퀴를 돕니다. 틀린 곳은 한 줄뿐입니다.

## 개념

로봇은 먼저 simulation으로 시험하므로 에너지를 지어내는 simulator를 쓰면 시험 결과가 틀립니다.

![물리 한 스텝](../assets/diagram-physics-step.png)

*파란 상자가 시작(Start)입니다. 노란 상자는 중력(Gravity)이 당기는 정도입니다. 보라 상자에서는 속도를 먼저 바꾸고(New speed) 그 새 속도로 공을 옮깁니다(Move ball by NEW v). 초록 상자가 결과(State)입니다.*

진자를 0.5 radian(약 29도)까지 당겼다가 놓습니다. 처음 0.04초를 계산해 봅시다.

```text
시작: 각도 0.5, 속도 0
중력: -9.81 x sin(0.5) = -4.70
새 속도: 0 + -4.70 x 0.04 = -0.188

새 속도로 옮기기
0.5 + -0.188 x 0.04 = 0.4925   내려감

옛 속도로 옮기기
0.5 + 0 x 0.04 = 0.5           안 내려감
```

옛 속도로 옮기면 공은 이미 움직이는데 아직 내려오지 않았습니다. 그 속도는 어디에서도 오지 않은 것입니다. 이것이 공짜로 생긴 에너지이고 스텝마다 더 쌓입니다.

```text
10초 동안 가장 큰 각도, 스텝 0.04초
놓은 각도   0.50 radian
새 속도     0.50 radian
옛 속도     2.46 radian, 약 5배
```

[![진자 세 개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 선은 세 진자를 놓은 높이입니다. 옛 속도를 쓰는 연한 파랑(큰 스텝)과 진한 파랑(작은 스텝)은 선 위로 올라갑니다. 새 속도를 쓰는 초록은 올라가지 않습니다.*

![같은 진자, 우리 반복문과 MuJoCo](../assets/diagram-two-solvers.png)

*파란 상자의 같은 진자(Pendulum)를 보라 상자의 두 프로그램, 곧 우리 반복문(Our numpy loop)과 MuJoCo로 계산했습니다. 초록 상자의 주기(Period)가 서로 같습니다.*

![스텝 크기 오차](../assets/fig-step-size.png)

*왼쪽 그래프는 에너지입니다. 옛 속도(주황, explicit)를 쓰면 계속 오르고 새 속도(파랑, semi-implicit)를 쓰면 그대로입니다. 오른쪽은 새 속도를 쓸 때의 주기 오차(파랑, period error)입니다. 스텝을 작게 하면 크게 줄어듭니다.*

<details><summary>The math (optional)</summary>

작게 흔들릴 때의 주기는 `2 pi sqrt(L/g)`입니다. `L`은 막대 길이이고 `g`는 중력(9.81)입니다.
이 공식은 `sin(theta)`를 각도인 `theta`로 봅니다. 각도가 크면 `sin(theta)`가 더 작아서 중력이 덜 당기고 주기가 길어집니다.

주기 오차는 `dt`의 제곱에 비례합니다.

</details>

## 만들기

두 방식은 한 곳만 다릅니다. 어느 속도가 각도를 움직이느냐입니다.

```python
def step(theta, omega, dt, L=1.0, scheme="semi"):   # theta: angle, omega: speed; step(0.5, 0, 0.04) gives about (0.4925, -0.188)
    omega_new = omega - dt * (G / L) * np.sin(theta)
    return theta + dt * (omega_new if scheme == "semi" else omega), omega_new   # "semi" moves with the NEW speed

def simulate(theta0, dt, seconds, L=1.0, scheme="semi") -> np.ndarray:   # returns the angle after every step
    theta, omega, out = theta0, 0.0, [theta0]
    for _ in range(int(round(seconds / dt))):
        theta, omega = step(theta, omega, dt, L, scheme)
        out.append(theta)
    return np.array(out)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/08-mujoco-hello-world -q
python3 phases/00-start-here/08-mujoco-hello-world/code/main.py
```

## 실제 도구로 보기

`pip install mujoco`로 설치한 뒤 `code/main.py` 끝에 `print(mujoco_period(0.05, 0.001, 20.0))`을 넣으면 같은 진자를 MuJoCo로 흔듭니다.

MuJoCo도 새 속도로 움직이기 때문에 주기가 우리 값과 0.5% 안에서 일치합니다.

출처: https://mujoco.readthedocs.io/en/stable/XMLreference.html

## 결과물

`outputs/skill-sim-sanity-check.md`는 새 simulation을 믿기 전에 보는 짧은 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 새 속도로 스텝 2를 손으로 계산하세요. 이제 중력이 당기는 정도는 -9.81 x sin(0.4925) = -4.64입니다.
2. 막대가 1 m이면 주기가 2.006초입니다. 0.25 m이면 몇 초일까요?
3. 옛 속도를 쓰면 2.46 radian까지 커졌습니다. 스텝을 0.01초로 줄이면 해결될까요? 먼저 예측하고 실행하세요.

```bash
(cd phases/00-start-here/08-mujoco-hello-world/code && python3 -c "from main import *; print(round(float(max(abs(simulate(0.5, 0.01, 10.0, scheme='old')))), 2))")
```

<details><summary>정답</summary>

1. 속도는 -0.188 + -4.64 x 0.04 = -0.374이고 각도는 0.4925 + -0.374 x 0.04 = 0.4775입니다.
2. 막대가 4분의 1로 짧아졌고 4의 제곱근은 2이므로 주기는 절반인 1.003초입니다.
3. 아닙니다. 가장 큰 각도가 2.46에서 0.78로 줄지만 여전히 0.5보다 큽니다. 스텝을 줄이면 커지는 속도만 느려지고 새 속도를 써야 멈춥니다.

사이트 미션: 옛 속도 쪽이 더 큽니다. 0.0149와 0.0123이므로 약 5분의 1만큼 더 많습니다.

</details>
