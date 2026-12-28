# M(q)는 어디서 오는가: 팔 동역학 유도

> 팔의 관성 숫자가 어디서 나오는지 이해하면 로봇이 바뀌었을 때도 그 숫자를 다시 만들 수 있습니다.

**유형:** 만들기   **선수 지식:** 02/03 야코비안, 03/05 Computed Torque   **시간:** 약 15분

## 쉽게 말하면

모터가 밀지 않는 상태에서 링크가 둘인 작은 로봇 팔이 자유롭게 흔들린다고 해 보세요. 흔들리는 아래팔이 윗팔을 함께 잡아당겨서 두 관절을 하나씩 따로 다룰 수 없어요.

미적분 한 단계(접힌 부분 참고)로 팔의 움직임 에너지에서 관성 행렬과 그 잡아당김을 얻어요. 힘을 더해 가는 두 번째 방법도 같은 답을 줘야 해요.

## 핵심 용어

- **Joint angles (`q`)**: 각 관절이 얼마나 돌았는지입니다.
- **Torque**: 비트는 힘입니다. 예를 들어 모터가 관절을 미는 힘입니다.
- **Kinetic energy**: 어떤 것이 움직이기 때문에 갖는 에너지입니다.
- **Inertia matrix (`M`)**: 팔이 각 관절에 얼마나 무겁게 느껴지는지, 그리고 관절끼리 어떻게 서로 잡아당기는지를 나타내는 숫자 네 개의 표입니다.
- **Fast-motion torques (`h`)**: 팔이 빠르게 움직일 때 나타나는 비트는 힘입니다. 자세에 따라 팔이 무겁게 느껴지는 정도가 달라지기 때문에 생깁니다.
- **Lagrange equation**: 팔의 움직임 에너지를 관절 torque로 바꾸는 규칙입니다(수학은 접힌 부분에 있습니다).

## 문제

팔에 더 무거운 도구를 달면 팔의 관성과 swing 힘을 계산하는 공식이 더 이상 맞지 않습니다. 부호 하나만 잘못 적어도 팔을 움직이는 프로그램은 엉뚱한 팔 모델로 일합니다.

## 개념

운동 에너지는 관성에 속도의 제곱을 곱한 값의 절반입니다. 그래서 관절 하나를 1 rad/s로 돌려 에너지를 구하고 두 배를 하면 `M`의 숫자 하나가 나옵니다. 링크가 1 kg과 1.5 kg이고 팔꿈치를 편 팔입니다.

```text
어깨만:   에너지 0.54
   2 x 0.54   = 1.08    어깨의 숫자
팔꿈치만: 에너지 0.0925
   2 x 0.0925 = 0.185   팔꿈치의 숫자
둘 다:    에너지 1.0425
   1.0425 - 0.54 - 0.0925 = 0.41   잡아당김
```

둘을 함께 돌리면 따로 돌린 합보다 에너지가 더 듭니다. 더 든 만큼이 두 관절을 잇는 숫자입니다.

```text
팔꿈치를 폈을 때   팔꿈치가 90도일 때
1.08   0.41        0.63   0.185
0.41   0.185       0.185  0.185
```

[![혼자 돌 때와 함께 돌 때의 에너지](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑과 연한 파랑을 쌓은 막대는 관절을 하나씩 돌린 에너지입니다. 호박색 막대는 둘을 함께 돌린 에너지입니다. 높이의 차이가 잡아당김이고 팔꿈치에 따라 변합니다.*

![잡아당기는 torque가 어디서 나오는지](../assets/diagram-energy-parts.png)

*파랑은 에너지입니다. 초록은 거기서 읽어 낸 `M`(read it off)입니다. 노랑은 `M`이 팔꿈치에 따라 변해서(M changes with q) 빠른 움직임에 힘이 더 생긴다는 뜻입니다. 보라는 둘을 더한 토크입니다.*

두 번째 길은 링크마다 힘을 더해 가고 에너지는 쓰지 않습니다.

![두 길, 하나의 토크](../assets/diagram-two-roads.png)

*왼쪽은 에너지로 가는 길(Energy road)이고 오른쪽은 힘으로 가는 길(Force road)입니다. 파랑에서 시작해 보라의 계산을 거칩니다. 초록에서 답이 같아야 하고(Same tau?) 다르면 한쪽에 버그가 있습니다.*

자유롭게 흔들리는 팔은 세 번째 검사가 됩니다. 미는 것이 없으므로 에너지가 그대로여야 합니다.

![팔꿈치 각도에 따른 M과 부호가 틀린 에너지](../assets/fig-inertia-and-energy.png)

*왼쪽은 팔꿈치 각도에 따른 `M`이고 점선은 아래팔이 3 kg일 때입니다. 오른쪽에서 맞는 부호(correct h, 파랑)는 에너지를 지키고 뒤집힌 부호(sign flipped, 주황)는 지키지 못합니다.*

<details><summary>The math (optional)</summary>

관절 속도가 `qd`일 때 `T = 1/2 qd' M(q) qd`입니다. Lagrange 방정식 `tau = d/dt(dT/dqd) - dT/dq`에서 `tau = M qdd + h`가 나옵니다. `h`의 토크를 Coriolis와 centripetal 토크라고 부르고 `M`이 `q`에 따라 변하기 때문에 생깁니다(Craig 6장).

</details>

## 만들기

```python
def kinetic(q, qd, p):   # elbow straight: only the shoulder at 1 rad/s gives 0.54, both joints give 1.0425
    perp = lambda a: np.array([-np.sin(a), np.cos(a)])
    v1 = p["lc1"] * qd[0] * perp(q[0])
    v2 = p["l1"] * qd[0] * perp(q[0]) + p["lc2"] * (qd[0] + qd[1]) * perp(q[0] + q[1])
    return 0.5 * (p["m1"] * v1 @ v1 + p["m2"] * v2 @ v2 + p["I1"] * qd[0] ** 2 + p["I2"] * (qd[0] + qd[1]) ** 2)

def mass(q, p):   # elbow straight: [[1.08, 0.41], [0.41, 0.185]]
    e = np.eye(2)                                  # e[0]: only the shoulder moves   e[1]: only the elbow
    T = lambda v: kinetic(q, v, p)
    off = T(e[0] + e[1]) - T(e[0]) - T(e[1])       # 1.0425 - 0.54 - 0.0925 = 0.41
    return np.array([[2 * T(e[0]), off], [off, 2 * T(e[1])]])

def lagrange_tau(q, qd, qdd, p, h_sign=1):   # the energy road; h_sign=-1 puts the mistake in on purpose
    dM = [(mass(q + E * e, p) - mass(q - E * e, p)) / (2 * E) for e in np.eye(2)]
    dMdt = sum(dM[k] * qd[k] for k in range(2))
    dTdq = np.array([(kinetic(q + E * e, qd, p) - kinetic(q - E * e, qd, p)) / (2 * E) for e in np.eye(2)])
    return mass(q, p) @ qdd + h_sign * (dMdt @ qd - dTdq)
```

같은 파일의 `newton_euler()`가 힘으로 가는 길입니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/07-deriving-arm-dynamics -q
python3 phases/03-dynamics-and-control/07-deriving-arm-dynamics/code/main.py
```

## 실제 도구로 보기

MuJoCo는 같은 표를 `mj_fullM`으로 계산합니다.

출처: [MuJoCo API reference](https://mujoco.readthedocs.io/en/stable/APIreference/APIfunctions.html), 2026년 11월 10일에 확인했습니다.

## 결과물

`outputs/skill-arm-dynamics-derivation-check.md`는 동역학 모델을 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 팔꿈치를 완전히 접으면 에너지가 0.09(어깨만), 0.0925(팔꿈치만), 0.1425(둘 다)입니다. 표를 적어 보세요.
2. 팔꿈치를 편 채 어깨만 2 rad/s로 돌립니다. 에너지는 얼마일까요?
3. `code/main.py`에서 `[0.3, 1.0]`을 `[0.3, 0.0]`으로 바꿔 팔꿈치를 펴세요. `M =` 줄에는 무엇이 나올까요?

<details><summary>정답</summary>

1. 0.18과 0.185이고 둘을 잇는 숫자는 0.1425 - 0.09 - 0.0925 = -0.04입니다. 접으면 두 링크의 움직임이 일부 상쇄되어 음수가 됩니다.
2. 1.08 x 2 x 2의 절반인 2.16 J이고 0.54의 네 배입니다.
3. 위의 표 그대로 1.08, 0.41, 0.41, 0.185입니다. 나중에 되돌리세요.

사이트 미션: `h_sign`이 1일 때 0에 머뭅니다. 틀린 부호는 0.189 J에서 0.869 J로 더 많이 흔들립니다.

</details>
