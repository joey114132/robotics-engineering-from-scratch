# Particle Filter 위치 추정 (Particle Filter Localisation)

> 길을 잃었거나 번쩍 들려 옮겨진 로봇이 여러 추측을 들고 자기 위치를 찾는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 08/01 차동 구동과 Odometry   **시간:** 약 15분

## 쉽게 말하면

로버가 기둥 네 개가 서 있는 방에 있어요. 로버는 각 기둥까지의 거리를 재요.
로버는 자기가 있을 만한 자리를 여러 곳 짐작해 둬요. 잘 맞는 추측은 복제하고 안 맞는 추측은 버려요.
그다음 추측을 모두 로버가 간 만큼 옮겨요.

이제 누가 로버를 다른 구석으로 옮겨 놓아요. 옛 추측은 모두 새 자리에서 멀어요. 방 곳곳에 무작위 추측을 조금 흩어 두면 새 측정으로 찾아낼 수 있는 추측이 생겨요.

## 핵심 용어

- **Particle**: 로봇이 어디에 있고 어느 쪽을 보는지에 대한 추측 하나입니다.
- **Particle filter**: particle 무리를 옮기고 측정으로 점수를 매긴 뒤 resampling하는 방식입니다.
- **Landmark**: 로봇이 거리를 잴 수 있는, 위치를 아는 물체입니다. 예를 들면 기둥입니다.
- **Weight**: 이 추측이 맞다면 보였을 거리가 로봇이 실제로 잰 거리와 얼마나 가까운지를 나타내는 점수입니다.
- **Resampling**: weight가 큰 particle은 복제하고 작은 것은 버리면서 개수는 그대로 둡니다.
- **Kidnap**: 아무 말 없이 로봇을 들어서 다른 곳에 놓는 일입니다.

## 문제

복도 두 개가 똑같이 생긴 건물에 로봇이 있다고 상상해 보세요. 가장 좋은 추측 하나로는 "어느 복도든"이라고 말할 수 없습니다. 추측 무리는 두 복도를 모두 가리킬 수 있습니다. 하지만 무리가 틀린 쪽에 너무 일찍 뭉칠 수도 있습니다.

## 개념

로버가 기둥까지의 거리를 잽니다. 추측 세 개는 각자 자기 자리에서 보였을 거리를 말하고 필터가 비교합니다. 센서는 0.3 m쯤 틀립니다.

```text
추측  차이    weight  몫     8개 가운데
A     0.1 m   0.95    0.875  7개
B     0.6 m   0.14    0.125  1개
C     1.2 m   0.0003  0      0개
```

몫은 weight를 모든 weight의 합으로 나눈 값입니다. 이 단계가 끝나면 A가 일곱 개이고 C는 사라집니다. 그다음 모든 추측이 로버가 간 만큼 움직입니다. 저마다 조금씩 다르게 흔들려서(motion noise) 복제된 추측이 다시 퍼집니다.

![Particle filter 한 주기](../assets/diagram-pf-cycle.png)

*번호를 따라가세요. 파랑은 추측 무리(Cloud of guesses)입니다. 보라는 움직이고(Predict) 점수를 매기는 것(Weight)입니다. 초록은 좋은 것을 복제하고 나쁜 것을 버리는 것(copy good, drop bad)입니다.*

![참 자세로 모이는 particle](../assets/fig-pf-collapse.png)

*주황은 추측 1000개(particles)이고 파란 별은 로버의 실제 자리(true pose)입니다. 회색은 기둥(landmarks)입니다. 한 걸음 만에 별 둘레로 모입니다.*

이제 누군가 로버를 들어서 옮깁니다. 추측은 모두 옛 자리에 있습니다.

![kidnap 도식](../assets/diagram-pf-kidnap.png)

*번호를 따라가세요. 초록은 잘 모인 무리이고 노랑은 로버를 옮긴 것(Rover is carried)입니다. 빨강은 모든 추측이 틀린 상태(Every guess is far)입니다. 파랑은 해결책인 무작위 추측(Random guesses)입니다.*

그래서 걸음마다 추측의 5%를 무작위 추측으로 바꿉니다.

```text
1000의 5% = 무작위 추측 50개
방: 10 x 10 = 100 m^2
걸음마다 2 m^2에 하나씩 떨어짐
```

곧 하나가 로버 가까이에 떨어지고 잘 맞아서 복제됩니다.

[![일반 구름과 무작위 구름](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색은 다른 구석으로 옮겨진 로버입니다. 파랑은 무작위 추측이 없어서 길을 잃은 채로 있습니다. 초록은 무작위 추측이 있어서 로버를 다시 찾습니다.*

![kidnap 뒤 오차](../assets/fig-pf-kidnap.png)

*주황은 무작위 추측이 없을 때(plain filter)이고 초록은 5%를 넣을 때(5% random particles)입니다. 점선은 로버를 옮긴 때(robot is carried away)입니다.*

<details><summary>The math (optional)</summary>

추측 하나는 자세 `(x, y, heading)`입니다. weight는 `exp(-(차이 / 0.3)^2 / 2)`를 모든 기둥에 대해 곱한 값입니다. 참값에서 멀면 컴퓨터에서 모든 weight가 0이 되므로 로그로 두었다가 가장 큰 값을 뺀 뒤 `exp`를 씁니다. 흔들림이 너무 작으면 추측이 한곳에 몰려서 갑자기 밀려난 로버를 따라가지 못합니다.

</details>

## 만들기

```python
# guess (3, 4) -> distances to the posts at (0, 0), (10, 0), (10, 10), (0, 10): 5, 8.06, 9.22, 6.71
def ranges(P, lm=LANDMARKS):
    return np.linalg.norm(P[:, None, :2] - lm[None], axis=2)

# every guess gets a score: 0 is a perfect fit, -50 is a bad one
def log_weights(P, z, sigma, lm=LANDMARKS):
    return -0.5 * (((ranges(P, lm) - z) / sigma) ** 2).sum(axis=1)

# shares 0.75 and 0.25 of 4 guesses -> guess 0 three times, guess 1 once
def systematic_resample(w, rng):
    n = len(w)
    idx = np.searchsorted(np.cumsum(w), (rng.random() + np.arange(n)) / n)
    return np.minimum(idx, n - 1)

def pf_step(P, v, w, dt, z, sigma, rng, sv=0.4, sw=1.0, inject=0.0, box=(0, 10)):
    P = move(P, v, w, dt, rng, sv, sw)              # move every guess, each a little differently
    lw = log_weights(P, z, sigma)
    wt = np.exp(lw - lw.max())                      # the best guess gets weight 1
    P = P[systematic_resample(wt / wt.sum(), rng)]  # copy the good, drop the bad
    k = int(inject * len(P))
    if k:                                           # a few new random guesses
        P[:k] = np.column_stack([rng.uniform(*box, (k, 2)), rng.uniform(-np.pi, np.pi, k)])
    return P
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/02-particle-filter-localisation -q
python3 phases/08-mobile-robots/02-particle-filter-localisation/code/main.py
```

## 실제 도구로 보기

Nav2는 로봇 내비게이션 패키지입니다. 여기에는 레이저 스캔으로 알려진 지도 위의 로봇 위치를 찾는 이 방법의 완성된 구현이 들어 있습니다.

출처: Nav2 `nav2_amcl` README, github.com/ros-navigation/navigation2, 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-particle-filter-check.md`는 particle filter의 추측이 한곳에 몰리지 않는지, 로봇을 옮겨도 다시 찾는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 추측 네 개의 weight가 0.6, 0.2, 0, 0입니다. 각각 몇 개로 복제될까요?
2. 추측이 500개이고 2%가 무작위이면 몇 개일까요?
3. `code/main.py`에서 `z, 0.3, rng)`를 `z, 0.3, rng, inject=0.05)`로 바꾸세요. 여기서는 아무도 로버를 옮기지 않습니다. 무작위 추측이 해가 될까요?

<details><summary>정답</summary>

1. 몫이 0.75, 0.25, 0, 0이므로 3개, 1개, 0개, 0개입니다.
2. 500 x 0.02 = 10개이고 10 m^2에 하나입니다.
3. 아닙니다. 오차는 0.106 m이고 무작위 추측이 없을 때는 0.110 m였습니다.

사이트 미션: 0.11에서 2.47 m로 커집니다. 추측 20개 가운데 로버에서 1.5 m 안쪽에서 출발한 것이 없습니다.

</details>
