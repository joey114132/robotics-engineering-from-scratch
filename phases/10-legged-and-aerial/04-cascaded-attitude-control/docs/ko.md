# 캐스케이드 자세 제어

> 일정한 바람 속에서도 기억하는 제어 규칙으로 드론이 수평을 지키는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 10/03 쿼드로터 모델   **시간:** 약 15분

## 쉽게 말하면

일정한 돌풍이 드론의 앞머리를 눌러요. 단순한 규칙은 기울어진 만큼에 비례해서 되밀어요. 그래서 돌풍만큼 세게 밀려면 드론이 기울어진 채로 있어야 해요.

cascaded attitude control은 integral(오차의 누적합)이라는 기억을 더해요. 드론이 수평이 아닌 동안 이 기억이 되미는 힘을 더 쌓아서 돌풍과 같아지게 해요. 그러면 드론은 수평으로 돌아오고 돌풍에는 계속 맞서요.

## 핵심 용어

- **Attitude**: 드론이 공간에서 기울어진 모습입니다.
- **PD control**: 오차에 비례하는 힘과 오차가 변하는 빠르기에 비례하는 힘으로 되미는 제어입니다.
- **Cascade**: 바깥의 각도 루프가 안쪽의 회전 속도 루프에 속도를 명령하는 두 겹의 루프입니다.
- **Integral**: 오차의 누적합입니다. 오차가 남아 있는 동안 계속 커집니다.
- **Gain**: 오차를 힘으로 바꾸는 배율입니다.
- **Stable**: 외란이 커지지 않고 사라지는 성질입니다.

## 문제

떠 있는 드론을 돌풍이 1초 동안 민다고 상상해 보세요. 단순한 규칙은 돌풍이 부는 내내 기울어진 상태를 유지하기 때문에 드론이 밀려갑니다. 각도 gain을 키우면 기울기는 줄지만 돌풍에 맞서 버티는 토크는 그대로입니다.

## 개념

돌풍이 드론을 0.1 Nm로 비틉니다. 단순한 규칙은 1 rad 기울 때마다 0.9 Nm로 되밉니다. 그래서 되밀려면 기울어 있어야 합니다.

```text
0.9 x 기울기 = 0.1
기울기 = 0.1 / 0.9 = 0.11 rad = 6.4도
```

이제 드론이 기울어 있는 동안 계속 커지는 기억을 더합니다. 기억이 미는 힘의 일부를 맡습니다.

```text
기억    기울기의 몫   기울기
0       0.10 / 0.9    6.4도
0.05    0.05 / 0.9    3.2도
0.10    0             0, 수평
```

수평이 되면 기억은 더 커지지 않고 돌풍을 계속 막습니다. 실제 드론은 기억이 끝없이 커지는 것(windup)을 막으려고 한도를 둡니다.

![각도에 거는 PD 루프 하나는 기울기가 남는 그림](../assets/diagram-single-pd.png)

*파랑은 기울어진 정도(Angle error)이고 보라는 되미는 힘(PD pushes back)입니다. 노랑은 돌풍을 맞는 드론(tau + gust)입니다. 기억이 없어서 6.4도가 남습니다.*

![바깥 각도 루프가 안쪽 속도 루프를 감싼 cascade](../assets/diagram-cascade.png)

*보라 두 개가 두 루프입니다. 바깥 루프(Outer P)는 도는 속도를 주문하고 기억이 있는 안쪽 루프(Inner PI)는 그 속도를 맞춥니다.*

[![같은 되미는 힘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*빨강은 돌풍이고 호박색은 되미는 힘인데 둘 다 크기가 같습니다. 파랑은 기억이 없어서 기울어 있습니다. 초록은 기억이 있어서 수평입니다.*

![돌풍 응답](../assets/fig-gust-response.png)

*주황은 기억이 없는 규칙(single PD)이고 파랑은 기억이 있는 것(cascade)입니다. 회색 띠는 돌풍(gust)이 부는 동안입니다. 돌풍이 끝나면 파랑은 반대쪽으로 기웁니다. 기억이 아직 밀고 있기 때문입니다.*

<details><summary>The math (optional)</summary>

바깥 루프는 도는 속도 `k_theta e`를 주문하고 안쪽 루프는 `k_w (k_theta e - omega)`로 밉니다. 여기까지는 `kp = k_w k_theta`, `kd = k_w`인 단순한 규칙과 같습니다. 기억은 속도 오차를 더한 값에 `k_i`를 곱해서 보탭니다. `k_w`가 약한데 기억이 너무 세면 흔들림이 점점 커집니다.

</details>

## 만들기

```python
# kp 0.9, leaning 0.111 rad, not turning -> pushes back 0.1 Nm
def pd(kp, kd):
    return lambda ref, th, w, dt: kp * (ref - th) - kd * w

# the same lean -> 0.1 Nm at first, then a little more at every tick
def cascade(k_theta, k_w, k_i):
    z = [0.0]                                   # the memory

    def ctrl(ref, th, w, dt):
        e_w = k_theta * (ref - th) - w          # outer loop: how fast it should turn, minus how fast it does
        z[0] += e_w * dt
        return k_w * e_w + k_i * z[0]           # inner loop: push on that error, plus the memory

    return ctrl

# gust 0.1 Nm at 0.5 s -> after 1 s of it pd leans 6.4 degrees, cascade 0.05
def simulate(ctrl, I, dt, t_end, disturbance, ref):
    n = int(round(t_end / dt))
    t = np.arange(n + 1) * dt
    th, w, tau = np.zeros(n + 1), np.zeros(n + 1), np.zeros(n + 1)
    for i in range(n):
        tau[i] = ctrl(ref(t[i]), th[i], w[i], dt)
        w[i + 1] = w[i] + (tau[i] + disturbance(t[i])) / I * dt
        th[i + 1] = th[i] + w[i + 1] * dt
    tau[n] = tau[n - 1]
    return t, th, w, tau
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/10-legged-and-aerial/04-cascaded-attitude-control -q
python3 phases/10-legged-and-aerial/04-cascaded-attitude-control/code/main.py
```

## 실제 도구로 보기

마지막 테스트가 안정성을 완성된 SciPy 도구와 비교합니다.

## 결과물

`outputs/skill-cascade-loop-check.md`는 두 겹 루프의 기억과 그 한도를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 돌풍은 0.1 Nm이고 단순한 규칙의 gain을 두 배인 1.8로 올립니다. 얼마나 기울고 얼마나 세게 되밀까요?
2. 돌풍이 0.2 Nm이고 기억이 0.11을 맡고 있습니다. gain이 0.9이면 기울기는 얼마나 남을까요?
3. `code/main.py`에서 `0.084, 0.5`를 `0.084, 2.0`으로 바꾸세요. 기억이 더 빨리 커집니다. cascade의 최대 기울기는 어떻게 될까요?

<details><summary>정답</summary>

1. 0.1 / 1.8 = 0.056 rad이고 3.2도입니다. 되미는 힘은 그대로 0.1 Nm입니다.
2. 0.09 / 0.9 = 0.1 rad이고 5.7도입니다.
3. 3.93도에서 2.1도로 줄어듭니다. 돌풍 뒤의 반대쪽 흔들림도 -3.91도에서 -2.1도로 줄어듭니다.

사이트 미션: 단순 PD와 똑같습니다. 최대 6.65도이고 돌풍이 끝나는 1.5초에 6.37도입니다. 기억이 없으면 두 루프는 단순한 규칙과 같습니다.

</details>
