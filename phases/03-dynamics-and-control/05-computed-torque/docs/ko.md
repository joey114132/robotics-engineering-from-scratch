# Computed Torque 제어

> 팔 자신이 만드는 swing의 힘을 미리 상쇄해서 빠른 움직임도 경로를 지키게 하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 03/03 임피던스 제어, 03/04 PID와 튜닝   **시간:** 약 15분

## 쉽게 말하면

링크가 둘인 팔이 테이블 위를 쓸고 지나가는 모습을 떠올려 보세요. 팔꿈치를 펴면 같은 swing에 어깨 torque가 더 많이 들고 빠르게 swing하면 링크가 서로를 잡아당겨요.

computed torque는 팔의 방정식으로 이런 영향이 요구하는 torque를 계산해서 미리 넣어 줘요. 남는 오차는 작은 보정이 맡아요.

## 핵심 용어

- **Torque**: 비트는 힘입니다. 예를 들어 모터가 관절을 미는 힘입니다.
- **Dynamics**: torque와 관절 운동을 이어 주는 방정식입니다.
- **Computed torque**: 팔의 방정식으로 동역학을 상쇄하고 남은 것만 제어하는 방법입니다.
- **Inertia matrix (`M`)**: 팔이 각 관절에 얼마나 무겁게 느껴지는지를 나타냅니다. 팔꿈치 각도에 따라 바뀝니다.
- **Coriolis torque**: 링크가 빠르게 swing할 때 서로에게 가하는 당기는 힘입니다.
- **PD controller**: 팔이 계획에서 벗어난 정도에 비례해서 밀고 속도에 비례해서 브레이크를 거는 컨트롤러입니다.

## 문제

단순한 컨트롤러(팔을 움직이는 프로그램)는 로봇 팔이 느린 움직임을 잘 따라가게 합니다. 같은 움직임을 네 배 빠르게 하면 팔이 뒤처지고 흔들립니다.

## 개념

관성 표 `M`은 속도를 한 단위 올릴 때 관절마다 비트는 힘이 얼마나 드는지 알려 줍니다. 왼쪽 위 숫자가 어깨가 느끼는 무게입니다.

```text
팔꿈치를 폈을 때   팔꿈치가 90도일 때
0.6650  0.2075     0.4150  0.0825
0.2075  0.0825     0.0825  0.0825
```

계획은 팔꿈치를 가만히 두고 어깨의 속도를 1초에 10 rad/s씩 올리는 것입니다.

```text
팔꿈치를 폈을 때
어깨:   0.665  x 10 = 6.65 Nm
팔꿈치: 0.2075 x 10 = 2.08 Nm
팔꿈치가 90도일 때
어깨:   0.415  x 10 = 4.15 Nm
```

가만히 있는 팔꿈치도 제자리를 지키려면 2.08 Nm가 필요합니다. 링크가 서로를 잡아당기기 때문입니다.

![빠르면 PD가 실패합니다](../assets/diagram-pd-blind-spot.png)

*화살표를 따라가세요. 노랑은 빠른 swing입니다. 빨강은 무게가 변하고 힘이 다른 관절까지 가서(Torque lands on the other joint too) 오차가 커지는 것(Tracking error grows)입니다. 회색은 PD에게 이것이 뜻밖의 힘(surprise push)으로만 보인다는 뜻입니다.*

![관성과 PD가 무시하는 토크](../assets/fig-model-terms.png)

*왼쪽에서 어깨가 느끼는 무게(joint 1 inertia, 파랑)는 팔꿈치를 편 0도에서 가장 큽니다. 오른쪽은 움직이는 동안 PD가 예상하지 못하는 힘의 크기(torque norm)입니다.*

computed torque는 이 힘을 미리 넣어 줍니다. 벗어난 만큼은 작은 보정이 맡습니다. 여기서는 0.01 rad 벗어났습니다.

```text
원하는 가속: 10 + 400 x 0.01 = 14
어깨: 0.665 x 14 = 9.31 Nm
```

![두 층으로 된 computed torque](../assets/diagram-computed-torque.png)

*파랑은 계획(Planned swing)입니다. 보라는 보정을 더하고(Outer PD) 모델로 비트는 힘을 구하는 것(Model inverse)입니다. 노랑은 실제 팔(Real arm)이고 초록은 벗어난 만큼이 사라진다는 식(Error obeys)입니다.*

![추종 오차](../assets/fig-tracking-error.png)

*주황은 PD(joint PD)입니다. 파랑은 모델이 정확할 때(exact model)이고 오차가 약 300배 작습니다. 회색은 질량이 20% 틀릴 때(masses off by 20%)인데 그래도 PD보다 낫습니다.*

[![틀린 질량](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*모델의 질량이 틀린 경우입니다. 얇고 어두운 막대가 계획입니다. 파란 팔(PD)은 최대 0.19 rad 벗어나고 초록 팔(computed torque)은 0.038 rad 벗어납니다.*

<details><summary>The math (optional)</summary>

`tau = M(q) a + h(q, qd)`이고 `a = qdd_d + kd ed + kp e`입니다. `h`는 swing 때문에 생기는 항입니다. 모델이 정확하면 벗어난 만큼은 `e'' + kd e' + kp e = 0`을 따릅니다. 여기서 `kp = 400`이고 `kd = 40`입니다.
비트는 힘도 마찰도 없이 자유롭게 흔들리는 팔은 운동 에너지를 그대로 유지합니다.

</details>

## 만들기

```python
def mass(q, p):   # elbow straight: [[0.665, 0.2075], [0.2075, 0.0825]]
    c2 = np.cos(q[1])   # 1 with the elbow straight, 0 at 90 degrees
    a = p["m2"] * p["l1"] * p["lc2"] * c2
    m22 = p["I2"] + p["m2"] * p["lc2"] ** 2
    m11 = p["I1"] + p["m1"] * p["lc1"] ** 2 + p["m2"] * (p["l1"] ** 2 + p["lc2"] ** 2) + p["I2"] + 2 * a
    return np.array([[m11, m22 + a], [m22 + a, m22]])

def coriolis(q, qd, p):   # elbow at 90 degrees, shoulder at 2 rad/s: [0, 0.5], a tug on the elbow
    h = p["m2"] * p["l1"] * p["lc2"] * np.sin(q[1])
    return np.array([-h * (2 * qd[0] * qd[1] + qd[1] ** 2), h * qd[0] ** 2])

def computed_torque(q, qd, ref, model):   # ref: planned angle, speed and speed-up
    (qr, vr, ar), e, ed = ref, ref[0] - q, ref[1] - qd
    return mass(q, model) @ (ar + 2 * OMEGA * ed + OMEGA**2 * e) + coriolis(q, qd, model)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/05-computed-torque -q
python3 phases/03-dynamics-and-control/05-computed-torque/code/main.py
```

## 실제 도구로 보기

MuJoCo의 `mj_inverse`도 같은 힘을 계산하므로 직접 만든 식을 확인하는 데 쓸 수 있습니다.

출처: [MuJoCo API reference](https://mujoco.readthedocs.io/en/stable/APIreference/APIfunctions.html), 2026년 11월 9일에 확인했습니다.

## 결과물

`outputs/skill-computed-torque-check.md`는 모델 기반 컨트롤러를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 팔꿈치를 편 상태에서 두 관절의 속도를 모두 1초에 10 rad/s씩 올려야 합니다. 어깨에는 얼마의 힘이 필요할까요?
2. 0.02 rad 벗어났고 계획한 가속은 0입니다. 보정은 가속을 얼마나 요구할까요?
3. `code/main.py`에서 `2 * np.pi`를 `np.pi`로 바꾸면 swing이 두 배 오래 걸립니다. PD의 오차는 약 2배 줄까요, 약 4배 줄까요?

<details><summary>정답</summary>

1. 0.665 x 10 + 0.2075 x 10 = 8.73 Nm입니다.
2. 400 x 0.02 = 8입니다. 1초에 8 rad/s씩입니다.
3. 약 4배 줄어서 0.24에서 0.058이 됩니다. 속도가 절반이면 가속은 4분의 1만 필요합니다. 나중에 되돌리세요.

사이트 미션: 이깁니다. PD는 0.28 rad 벗어나고 computed torque는 0.038 rad 벗어납니다.

</details>
