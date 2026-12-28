# 쿼드로터 모델

> 드론이 옆으로 가려면 왜 기울어야 하는지, 기운 드론이 더 세게 밀지 않으면 왜 가라앉는지 알아봅니다.

**유형:** 만들기   **선수 지식:** 10/01 도립진자와 ZMP   **시간:** 약 15분

## 쉽게 말하면

드론은 프로펠러가 공기를 아래로 던지고 그 공기가 드론을 위로 밀어서 떠 있어요. 그 힘이 추력(thrust)이에요.

떠 있는 드론을 기울이면 그 힘의 일부가 드론을 옆으로 밀기 때문에 위로 받치는 힘이 줄어요. 추력이 그대로면 기운 드론은 내려가요.

## 핵심 용어

- **Quadrotor**: 프로펠러가 네 개인 드론입니다.
- **Thrust (`T`)**: 드론 몸체의 축을 따라 작용하는 프로펠러 힘의 합입니다. 드론과 함께 기웁니다.
- **Pitch (`theta`)**: 드론 몸체가 기운 각도입니다.
- **Torque (`tau`)**: 드론을 기울이는 비틀림입니다. 기울기를 바꾸는 유일한 방법입니다.
- **Hover**: 한 높이에 머무는 것입니다.
- **Integration**: 변화율을 시간에 따라 더해서 총량을 얻는 일입니다. 속도에서 거리를 얻는 것이 그 예입니다.

## 문제

드론에 오른쪽으로 가라고 명령한다고 상상해 보세요. 처음에는 명령을 무시하는 것처럼 보이다가 기울어 떠내려가면서 높이도 잃습니다. 이 평면 모델에서 조종할 수 있는 것은 추력 하나와 비틀림 하나뿐인데 움직여야 할 것은 옆 방향, 위아래, 기울기 셋이기 때문입니다.

## 개념

0.5 kg 드론의 무게는 4.9 N입니다. 그래서 추력 4.9 N이면 가만히 떠 있습니다. 이제 추력은 그대로 두고 20도 기울입니다.

```text
옆으로:  4.9 x sin 20 = 4.9 x 0.34 = 1.7 N
위로:    4.9 x cos 20 = 4.9 x 0.94 = 4.6 N
모자람:  4.9 - 4.6 = 0.3 N, 그래서 가라앉음

높이를 지키려면:  4.9 / 0.94 = 5.2 N
```

이 드론은 옆으로 날 때 추력이 6% 더 듭니다.

![기울기가 thrust를 옆 방향과 위 방향으로 나누는 모습](../assets/diagram-thrust-split.png)

*노랑은 기운 추력(Thrust T, tilted)입니다. 보라는 옆으로 미는 부분(Sideways)이고 초록은 위로 미는 힘에서 무게를 뺀 것(Up force)입니다. 빨강은 그 결과이고 가라앉습니다(it sinks).*

[![드론 둘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 선은 처음 높이입니다. 파랑은 4.9 N을 그대로 써서 가라앉습니다. 초록은 5.2 N을 써서 선의 높이를 지킵니다.*

옆으로 가는 것은 늦게 시작됩니다. 드론이 먼저 기울어야 하기 때문입니다. 작은 비틀림(0.002 Nm)을 계속 주면 이렇게 됩니다.

```text
0.27초 뒤:  1도 기움, 거의 안 움직임
0.47초 뒤:  1 cm 움직임
1.0초 뒤:   20 cm 움직임
```

![torque가 먼저 drone을 기울이고 옆 이동은 천천히 커지는 과정](../assets/diagram-torque-to-position.png)

*번호를 따라가세요. 파랑은 비틀림(Torque)입니다. 보라는 차례로 도는 속도(Pitch rate), 기울기(Pitch angle), 옆으로 미는 가속도(Sideways acceleration)입니다. 초록은 마지막에 바뀌는 위치(Position)입니다.*

![thrust를 늘리면 올라가기만 하고 torque를 주면 기울고 나서 움직이는 그래프](../assets/fig-tilt-then-move.png)

*왼쪽은 추력을 10% 올린 것이고 높이(height, 파랑)만 커집니다. 오른쪽은 비틀림을 준 것이고 기울기(pitch, 파랑)가 먼저, 옆 이동(sideways, 주황)이 나중에 커집니다.*

<details><summary>The math (optional)</summary>

`m x'' = T sin(theta)`, `m z'' = T cos(theta) - m g`, `I theta'' = tau`입니다. `I`는 드론이 얼마나 비틀기 힘든지를 나타냅니다. 떠 있다가 일정한 비틀림을 받으면 작은 기울기에서 `x = g tau t^4 / (24 I)`입니다. 네 번 이어서 더한 값이라 처음이 느립니다.

</details>

## 만들기

```python
# 0.5 kg -> 4.9 N
def hover_thrust(m, g: float = G):
    return m * g

# tilted 20 degrees at 4.905 N (m g) -> 3.36 m/s^2 sideways, -0.59 m/s^2 up
def deriv(s, T, tau, m, I, g: float = G):
    th = s[2]
    return np.array([s[3], s[4], s[5], T * np.sin(th) / m, T * np.cos(th) / m - g, tau / I])

# many small steps; control gives (thrust, twist) at every step
def simulate(s0, control, m, I, dt, t_end, g: float = G):
    n = int(round(t_end / dt))
    t, s = np.arange(n + 1) * dt, np.empty((n + 1, 6))
    s[0] = s0
    for i in range(n):
        T, tau = control(t[i], s[i])
        f = lambda y: deriv(y, T, tau, m, I, g)
        k1 = f(s[i]); k2 = f(s[i] + dt / 2 * k1); k3 = f(s[i] + dt / 2 * k2); k4 = f(s[i] + dt * k3)
        s[i + 1] = s[i] + dt / 6 * (k1 + 2 * k2 + 2 * k3 + k4)
    return t, s
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/10-legged-and-aerial/03-quadrotor-model -q
python3 phases/10-legged-and-aerial/03-quadrotor-model/code/main.py
```

## 실제 도구로 보기

마지막 테스트가 최종 상태를 완성된 SciPy solver와 비교합니다.

## 결과물

`outputs/skill-quadrotor-model-check.md`는 드론 모델의 호버 추력, 기울기의 영향, 단위를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 1 kg 드론이 떠 있습니다(중력 9.81 m/s^2). 추력은 얼마일까요?
2. 그 드론이 60도 기웁니다. cos은 0.5입니다. 높이를 지키려면 추력이 얼마나 필요할까요?
3. `code/main.py`에서 `m, I = 0.5, 0.004`를 `m, I = 0.5, 0.008`로 바꾸세요. 비틀기가 두 배 힘든 드론입니다. 기울기와 거리는 어떻게 될까요?

<details><summary>정답</summary>

1. 1 x 9.81 = 9.81 N입니다.
2. 9.81 / 0.5 = 19.6 N이고 두 배입니다.
3. 둘 다 절반이 됩니다. 14.3도가 7.2도로, 0.204 m가 0.102 m로 줄어듭니다.

사이트 미션: 28.6도와 0.405 m이고 두 배쯤입니다. 추력은 그대로라서 4 cm 가라앉기도 합니다.

</details>
