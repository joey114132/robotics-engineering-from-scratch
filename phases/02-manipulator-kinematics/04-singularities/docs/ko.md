# Singularity와 damped least squares

> 거의 펴진 팔에서 관절이 왜 미친 듯이 도는지, 그리고 그것을 가라앉히는 작은 요령을 알게 됩니다.

**유형:** 만들기   **선수 지식:** 02/03 Jacobian   **시간:** 약 15분

## 쉽게 말하면

작은 로봇 팔이 팔꿈치를 펴면서 손을 바깥으로 보내요. 거의 다 편 상태에서는 link들이 일직선에 가까워져서 팔꿈치를 돌리면 손이 주로 옆으로 움직여요. 팔꿈치는 점점 더 빨리 돌아야 하고 완전히 펴면 어떤 회전도 손을 바깥으로 보내지 못해요.

이 자세가 singularity예요. 이때 일반적인 방법으로 관절 속도를 구하면 엄청나게 큰 속도를 요구해요. damped least squares라는 요령이 그 속도에 상한을 둬요.

## 핵심 용어

- **Singularity**: 특이 자세입니다. 완전히 곧게 뻗은 팔처럼 손끝이 움직일 수 있는 방향 하나를 잃은 자세입니다.
- **Jacobian inverse**: 원하는 손의 움직임을 다시 관절 속도로 바꾸는 표입니다.
- **Manipulability**: 손끝이 얼마나 자유롭게 움직일 수 있는지 나타내는 점수입니다.
- **Damped least squares**: 정확도를 일부 포기해서 속도가 상한을 넘지 않게 하는 관절 속도 계산법입니다.

## 문제

로봇의 손을 바깥쪽으로 느긋하게 움직이라고 명령합니다. 팔이 거의 다 뻗으면 프로그램이 팔꿈치에 엄청나게 빠른 속도를 요구합니다. 그러면 모터가 한계에 걸려 손이 경로를 벗어납니다.

## 개념

[![합쳐지는 두 화살표](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*어깨가 돌 때(호박색 화살표)와 팔꿈치가 돌 때(파란 화살표) 손이 가는 방향입니다. 완전히 뻗으면 둘 다 옆을 가리킵니다.*

관절을 한 단위 돌릴 때 손이 바깥으로 얼마나 가는지를 `s`라고 합시다. 원하는 손 속도는 0.1 m/s입니다.

```text
일반: 관절 속도 = 0.1 / s
굽은 팔        s = 0.5    0.1 / 0.5  = 0.2
거의 곧은 팔   s = 0.01   0.1 / 0.01 = 10
곧은 팔        s = 0      답이 없음
```

![일이 벌어지는 순서](../assets/diagram-chain.png)

*번호를 따라가세요. 노랑은 팔꿈치가 펴지는 것입니다. 보라는 점수 det J가 0으로 줄어드는 것입니다. 빨강은 그 결과입니다. 방향 하나를 잃고(One tip direction is lost) 엄청난 속도를 요구하다가(huge joint speed) 손이 경로를 벗어납니다(tip leaves the path).*

이 점수 `det J`를 보면 미리 알 수 있습니다. 팔이 곧게 펴지거나 접히면 0입니다.

```text
0.5 x 0.4 x sin(팔꿈치)
90도          0.2 x 1   = 0.2   가장 좋음
30도          0.2 x 0.5 = 0.1
0도나 180도   0.2 x 0   = 0
```

damping은 작은 숫자 `lam`을 더해서 나눗셈이 폭발하지 않게 합니다.

```text
damped: 관절 속도
      = 0.1 x s / (s x s + lam x lam)
lam = 0.05, s = 0.01
0.001 / (0.0001 + 0.0025) = 0.38 (10이 아님)
손: 0.01 x 0.38 = 0.004 m/s (0.1이 아님)

상한: 0.1 / (2 x lam) = 0.1 / 0.1 = 1
```

그 대가로 손은 잃어버린 방향으로 거의 멈춥니다.

![damped least squares가 속도를 제한하는 그림](../assets/diagram-damping.png)

*파랑은 원하는 손 속도(Wanted hand velocity)입니다. 빨강은 일반 방법(Plain inverse)이고 속도에 한계가 없습니다. 초록은 damped 방법이고 속도가 상한 아래에 머뭅니다. 대가는 손끝이 명령에 뒤처지는 것(the tip lags the command)입니다.*

![joint 속도와 tip 오차](../assets/fig-speed-blowup.png)

*가로축은 팔꿈치 각도이고 왼쪽 끝이 곧은 팔입니다. 주황은 일반 방법(plain inverse)입니다. 파랑은 damped 방법이고 실선은 `lam` 0.05, 점선은 0.15입니다. 왼쪽 그림은 관절 속도(joint speed)이고 오른쪽 그림은 손 속도의 오차(tip velocity error)입니다. 손이 멈추면 100%입니다.*

<details><summary>The math (optional)</summary>

`det J = L1 L2 sin q2`입니다(Craig 5장 5.8절). manipulability는 `sqrt(det(J J^T))`이고 여기서는 `det J`의 크기와 같습니다.
`s`는 singular value라고 하며 `J`가 한 방향을 얼마나 늘리는지 나타냅니다. damped 식은 `s = lam`일 때 가장 크고 그 값이 상한 `|v| / (2 lam)`입니다.

</details>

## 만들기

```python
def manipulability(J):   # elbow at 90 degrees gives 0.2, a straight arm gives 0
    return float(np.sqrt(max(np.linalg.det(J @ J.T), 0.0)))

def solve(J, v, lam):   # solve([[0.01]], [0.1], 0.0) gives 10.  solve([[0.01]], [0.1], 0.05) gives 0.38
    J, v = np.asarray(J, float), np.asarray(v, float)
    if lam == 0.0:
        return np.linalg.solve(J, v)   # plain division
    return J.T @ np.linalg.solve(J @ J.T + lam**2 * np.eye(len(v)), v)   # damped: never above |v| / (2 lam)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/04-singularities -q
python3 phases/02-manipulator-kinematics/04-singularities/code/main.py
```

## 실제 도구로 보기

로봇 라이브러리에도 저마다 이런 안전장치가 있습니다. 하나를 골라 팔꿈치 각도 0.01 radian 근처에서 `solve`와 비교해 보세요.

## 결과물

`outputs/skill-singularity-guard.md`는 속도 명령 앞에 manipulability 감시를 두는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. `s`가 0.002이고 손을 0.1 m/s로 움직이고 싶습니다. 일반 방법은 관절 속도를 얼마로 요구할까요?
2. `lam`이 0.1이면 상한은 얼마일까요? 손은 0.05일 때보다 명령을 더 잘 따를까요, 덜 따를까요?
3. `code/main.py`에서 `(0.5, 0.1, 0.02, 0.005)`를 `(3.0, 3.1, 3.14)`로 바꾸세요. 팔이 접힙니다. 일반 방법의 속도는 어떻게 될까요?

<details><summary>정답</summary>

1. 0.1 / 0.002 = 50입니다. 1초에 50 radian입니다.
2. 0.1 / (2 x 0.1) = 0.5입니다. 상한이 낮을수록 명령을 더 많이 포기하므로 덜 따릅니다.
3. 다시 폭발합니다. 1.45, 4.95, 129.44로 커집니다. damped 속도는 1 아래에 머뭅니다. 나중에 숫자를 되돌리세요.

사이트 미션: 0.04에서 0.00으로 내려갑니다. 손은 바깥으로 가는 움직임을 거의 다 포기합니다.

</details>
