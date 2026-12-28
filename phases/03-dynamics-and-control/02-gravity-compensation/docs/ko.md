# 중력 보상 (Gravity Compensation)

> 부드럽게 만든 로봇 팔이 왜 처지는지, 그리고 무게를 잘못 어림한 정도가 처짐의 크기를 어떻게 정하는지 배웁니다.

**유형:** 만들기   **선수 지식:** 01/02 순기구학   **시간:** 약 15분

## 쉽게 말하면

작은 로봇 팔이 손을 뻗고 있으면 자기 무게를 버티는 모터 torque가 필요해요. gravity compensation은 그 무게를 모터가 미리 어림해서 더해 주는 일이에요.

무게를 너무 낮게 어림하면 손이 처지고 너무 높게 어림하면 손이 올라가요. position controller는 팔을 목표 쪽으로 spring처럼 당기고 kp는 오차 한 단위당 당기는 힘이에요. kp가 낮으면 같은 어림 오차에도 손이 더 멀리 밀려나요.

## 핵심 용어

- **Torque**: 모터가 관절을 돌리는 힘입니다.
- **Gravity compensation**: 팔의 무게를 모델로 어림해서 torque로 미리 더해 주는 것입니다.
- **Position gain (`kp`)**: 각도 오차 1 rad당 모터가 팔을 얼마나 세게 되돌리는지입니다.
- **Feedforward (`ff`)**: 오차가 생기기 전에 모델로 미리 더하는 torque입니다.
- **Residual**: 모델의 오차, 곧 feedforward와 실제로 필요한 중력 torque의 차이입니다.
- **Sag**: 팔이 명령한 각도보다 얼마나 아래(또는 위)에 머무는지입니다.

## 문제

사람이 로봇 팔을 밀 수 있게 position gain `kp`를 낮춰서 부드럽게 만듭니다. 그러면 팔이 명령한 자세보다 아래로 처지거나 위로 뜹니다.

## 개념

팔이 수평으로 누워 있습니다. 2 kg인 위팔은 한가운데가 어깨에서 0.2 m 떨어져 있고 1 kg인 아래팔은 0.6 m 떨어져 있습니다. 어깨는 얼마나 비트는 힘을 내야 할까요?

```text
비트는 힘 = 질량 x 9.81 x 가로 거리
위팔:   2 x 9.81 x 0.2 = 3.92
아래팔: 1 x 9.81 x 0.6 = 5.89
합계                     9.81 Nm
```

모델은 무게를 20% 가볍게 어림합니다. 나머지는 spring이 버텨야 합니다.

```text
어림: 0.8 x 9.81 = 7.85
남는 몫: 9.81 - 7.85 = 1.96 Nm

처짐 = 남는 몫 / kp
kp 60:  1.96 / 60 = 0.033 rad  (1.9도)
kp 30:  1.96 / 30 = 0.065 rad  (3.7도)
kp 15:  1.96 / 15 = 0.13  rad  (7.5도)
```

spring이 절반이면 처짐은 두 배입니다. 어림이 정확하면 남는 몫이 없으므로 부드러운 팔도 제자리를 지킵니다.

![잔차를 kp로 나누면 처짐](../assets/diagram-sag-flow.png)

*번호를 따라가세요. 파랑은 어림한 무게(Model feeds forward)입니다. 노랑은 실제 무게(Gravity really pulls)입니다. 빨강은 둘의 차이(Residual)입니다. 보라는 되미는 spring이고 초록은 처짐(Sag)입니다.*

![모델 오차의 세 가지 경우](../assets/diagram-sag-cases.png)

*초록은 정확한 어림(Exact)이고 팔이 버팁니다. 빨강 가운데 가벼운 어림(Too light)은 처지고 무거운 어림(Too heavy)은 뜹니다.*

[![가벼운 모델과 무거운 모델](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*왼쪽 팔은 무게를 가볍게 어림해서 처지고 오른쪽 팔은 무겁게 어림해서 뜹니다. 호박색 공은 명령한 손의 자리입니다. 처짐은 6배로 크게 그렸습니다.*

![kp에 따른 처짐](../assets/fig-gravity-sag.png)

*왼쪽에서 가벼운 어림(too light, 주황)은 처지고 무거운 어림(too heavy, 파랑)은 뜹니다. 둘 다 kp가 커지면 줄어듭니다. 오른쪽은 명령한 팔(commanded, 점선)과 실제로 처진 팔(actual, 주황)입니다.*

수평으로 쭉 뻗은 팔은 무게가 어깨에서 가장 멀어서 가장 많이 처집니다. 똑바로 위로 세우면 무게가 어깨 바로 위에 있어서 비트는 힘이 필요 없습니다.

<details><summary>The math (optional)</summary>

멈춰 있을 때는 `kp (q_des - q) + ff = tau_g(q)`이므로 처짐은 약 `(ff - tau_g) / kp`입니다.
팔이 처지면 중력 몫도 조금 변합니다. 그래서 `kp` 30에서 정확한 답은 20% 가벼울 때 아래로 3.70도, 20% 무거울 때 위로 3.79도입니다.

</details>

## 만들기

```python
def gravity_torque(q, m1, m2, l1, lc1, lc2, g: float = G) -> np.ndarray:   # arm level: [9.81, 1.962] Nm
    q1, q2 = q
    c1, c12 = np.cos(q1), np.cos(q1 + q2)          # 1 when a link is level, 0 when it points straight up
    t2 = m2 * lc2 * g * c12                        # elbow: 1 x 0.2 x 9.81 = 1.962
    t1 = (m1 * lc1 + m2 * l1) * g * c1 + t2        # shoulder: 3.924 + 3.924 + 1.962 = 9.81
    return np.array([t1, t2])

def sag(q_des, kp, ff_scale, **params) -> np.ndarray:   # kp 30 and a guess of 0.8: shoulder -0.065 rad, a droop
    return steady_state(q_des, kp, ff_scale, **params) - np.asarray(q_des, float)
```

같은 파일의 `steady_state()`는 팔이 멈추는 자리를 찾습니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/02-gravity-compensation -q
python3 phases/03-dynamics-and-control/02-gravity-compensation/code/main.py
```

## 실제 도구로 보기

모델의 질량은 자주 틀립니다. 자세 여러 곳에서 처짐을 재서 모델을 고치세요.

## 결과물

`outputs/skill-gravity-comp-check.md`는 잰 처짐을 모델 오차 추정값으로 바꾸는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 같은 팔에서 `kp`가 100이고 어림이 20% 가볍습니다. 얼마나 처질까요?
2. 어떤 팔이 `kp` 40에서 0.05 rad 처집니다. 모델이 빠뜨린 비트는 힘은 얼마일까요?
3. `code/main.py`에서 `0.8`을 `1.2`로 바꾸세요. 팔은 어느 쪽으로 갈까요?

<details><summary>정답</summary>

1. 1.96 / 100 = 0.0196 rad이고 약 1.1도입니다.
2. 0.05 x 40 = 2 Nm입니다.
3. 위로 갑니다. 첫 숫자가 양수가 되고 `kp` 200에서 약 0.0098입니다. 어림이 1.96 Nm만큼 너무 큽니다. 나중에 숫자를 되돌리세요.

사이트 미션: 약 두 배입니다. 어깨가 -0.039 rad에서 -0.077 rad가 됩니다.

</details>
