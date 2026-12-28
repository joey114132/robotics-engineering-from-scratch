# 접촉 모델 (Contact Models)

> 손목을 기울이면 잡은 부품이 왜 미끄러져 빠지는지, 미끄러지기 시작하는 각도를 예측하는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

교과서 위에 지우개를 놓고 책을 천천히 기울여 보세요. 중력은 지우개를 경사 아래로 당겨요. 면 사이의 달라붙는 힘인 마찰력은 지우개를 위쪽으로 잡아 줘요.

마찰력에는 상한이 있어요. 지우개를 책에 누르는 힘에 `mu`를 곱한 값까지만 낼 수 있어요. 누르는 힘과 낼 수 있는 마찰력의 짝을 모은 것이 friction cone이에요. 필요한 마찰력이 상한을 넘으면 지우개는 미끄러져요.

## 핵심 용어

- **Contact model**: 두 물체가 닿는 곳의 힘을 simulator가 계산하는 규칙입니다.
- **Normal force**: 면이 닿아 있는 물체를 면에 수직인 방향으로 밀어내는 힘입니다.
- **Friction coefficient (`mu`)**: 표면이 얼마나 잘 붙는지를 나타내는 값입니다.
- **Friction cone**: 접촉에서 가능한 normal force와 옆 방향 마찰력의 조합입니다.
- **Stick and slip**: 접촉의 두 상태입니다. 붙어서 멈춰 있거나 미끄러집니다.
- **Penetration**: simulator 안에서 물체가 면 속으로 파고든 깊이입니다.

## 문제

로봇 손이 부품을 잡고 있다고 상상해 보세요. 손목을 몇 도만 기울여도 부품이 미끄러져 빠집니다. 더 평평하게 들었다면 붙어 있었을 것입니다.

## 개념

1 kg 블록이 경사면에 놓여 있습니다. 마찰은 블록이 면을 누르는 힘의 0.5배까지만 버팁니다.

```text
              25도      35도
면을 누름     8.9 N     8.0 N
아래로 당김   4.1 N     5.6 N
한도 x 0.5    4.4 N     4.0 N
              버팀      미끄러짐
```

각도의 tangent를 쓰면 더 빠릅니다. 당기는 힘을 누르는 힘으로 나눈 값이고 0.47과 0.70입니다. 0.5보다 작으면 버팁니다. 바뀌는 각도는 26.6도입니다.

[![기울어지는 판자](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑은 점점 기우는 판자이고 호박색은 블록입니다. 옅은 판자는 26.6도를 표시합니다. 이 각도를 넘으면 블록이 미끄러집니다.*

![stick인가 slip인가](../assets/diagram-stick-slip.png)

*파랑은 필요한 마찰(Friction needed)이고 회색은 한도 안인지(at most mu?) 묻습니다. 초록은 멈춰 있는 것(block stays), 빨강은 미끄러지는 것(block slides)입니다.*

시뮬레이터는 블록이 면 속으로 조금 파고들게 둡니다. 여기서는 0.9 mm쯤입니다. 뻣뻣한 스프링이 블록을 밀어내고 옆 방향 스프링이 한도까지 블록을 붙잡습니다.

![penalty 접촉의 두 층인 스프링 힘과 마찰 상한](../assets/diagram-penalty-layers.png)

*파랑은 조금 파고드는 것(sinks a little)이고 보라는 밀어내는 힘(normal force)입니다. 빨강은 마찰의 한도(Friction cap)이고 노랑은 옆 방향 스프링(Sideways spring)입니다. 초록은 그렇게 정해진 마찰(Friction ft)입니다.*

![마찰 cone 안에서는 붙고 모서리에서는 미끄러지는 그래프](../assets/fig-stick-slip.png)

*왼쪽의 회색 부채꼴은 가능한 마찰(friction cone)입니다. 파란 블록은 그 안에서 멈춰 있고(sticks) 주황 블록은 가장자리에서 미끄러집니다(slides). 오른쪽에서는 0.5부터 미끄러지기 시작합니다.*

<details><summary>The math (optional)</summary>

경사면에서 `fn = m g cos(theta)`이고 필요한 마찰은 `m g sin(theta)`입니다. 그래서 `tan(theta) <= mu`이면 버팁니다. 넘으면 `g (sin(theta) - mu cos(theta))`로 빨라지고 35도에서는 1.6 m/s^2입니다. 질량은 약분되어 사라집니다.

</details>

## 만들기

```python
# mu 0.5 -> 0.464 rad, which is 26.6 degrees
def critical_angle(mu: float) -> float:
    return float(np.arctan(mu))

# 25 degrees, mu 0.5 -> stays, fn 8.9 N, friction -4.1 N. 35 degrees -> 3.2 m/s after 2 s
def simulate(theta: float, mu: float, T: float = 2.0) -> dict:
    s = v = n = nv = anchor = 0.0                                 # s down the slope, n above it
    out = {k: np.zeros(int(T / DT)) for k in ("t", "s", "v", "fn", "ft")}
    for i in range(out["t"].size):
        pen = max(-n, 0.0)                                        # how deep the block sinks
        fn = max(K * pen - C * nv, 0.0) if pen > 0 else 0.0       # stiff spring pushes it out
        ft = 0.0
        if pen > 0:
            ft = -KT * (s - anchor) - CT * v                      # sideways spring holds it
            cap = mu * fn
            if abs(ft) > cap:                                     # too much: it slips
                ft = np.sign(ft) * cap
                anchor = s + ft / KT
        else:
            anchor = s
        v += (G * np.sin(theta) + ft / M) * DT
        nv += (-G * np.cos(theta) + fn / M) * DT
        s, n = s + v * DT, n + nv * DT
        for k, x in zip(out, (i * DT, s, v, fn, ft)):
            out[k][i] = x
    return out
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/01-contact-models -q
python3 phases/11-contact-and-manipulation/01-contact-models/code/main.py
```

## 실제 도구로 보기

MuJoCo는 물리 simulator이며 다른 soft-contact solver를 씁니다. 같은 블록을 MuJoCo에서 만들고 미끄러지기 시작하는 각도를 비교하세요.

출처: MuJoCo 문서 Computation 장(2026년 11월 9일 열람).

## 결과물

`outputs/skill-contact-model-check.md`는 로봇의 제어 코드를 탓하기 전에 접촉 설정에서 미끄러질 곳이 없는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 블록이 두 배 무거워집니다. 이제 25도에서 미끄러질까요?
2. 표면의 `mu`가 0.3입니다. 20도의 tangent는 0.36입니다. 블록이 버틸까요?
3. `code/main.py`에서 `(15, 25, 28, 35)`를 `(26, 27)`로 바꾸세요. 각도마다 어떻게 될까요?

<details><summary>정답</summary>

1. 아닙니다. 누르는 힘, 당기는 힘, 한도가 모두 두 배가 됩니다. 8.3 N은 여전히 8.9 N보다 작습니다.
2. 아닙니다. 0.36이 0.3보다 크므로 미끄러집니다.
3. 26도는 멈춰 있고 27도는 미끄러져서 2초 뒤 0.17 m/s입니다. 바뀌는 각도 26.6도가 그 사이에 있습니다.

사이트 미션: 25, 28, 35도는 미끄러지고 15도는 버팁니다. 바뀌는 각도가 16.7도가 되었기 때문입니다.

</details>
