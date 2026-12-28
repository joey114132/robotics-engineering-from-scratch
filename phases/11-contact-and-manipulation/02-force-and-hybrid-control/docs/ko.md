# 힘 제어와 하이브리드 제어 (Force and Hybrid Control)

> 표면이 얼마나 무른지 모르는 상태에서 로봇이 알맞은 힘으로 누르는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 11/01 접촉 모델   **시간:** 약 15분

## 쉽게 말하면

스펀지로 책상을 닦을 때는 옆으로 움직이면서 아래로 눌러요. 같은 깊이까지 눌러도 스펀지가 더 무르면 힘이 달라져요.

force control은 누르는 힘을 재고 약하면 더 들어가고 강하면 물러나요. hybrid control은 미끄러지는 방향에는 위치 목표를 주고 누르는 방향에는 힘 목표를 줘요.

## 핵심 용어

- **Force control**: 계획한 위치가 아니라 잰 힘에 따라 도구를 움직이는 제어입니다.
- **Hybrid control**: 어떤 축은 위치 제어로, 나머지 축은 힘 제어로 다루는 방식입니다.
- **Stiffness (`ke`)**: 표면을 1 m 누르면 그 표면이 되미는 힘의 크기입니다.
- **Gain (`ki`)**: 힘 오차를 도구 속도로 바꾸는 배율입니다.
- **Time constant**: 오차가 약 3분의 2만큼 줄어드는 데 걸리는 시간입니다.
- **Selection matrix (`S`)**: 방향마다 힘 제어와 위치 제어 중 하나를 고르는 스위치입니다.

## 문제

로봇이 스펀지를 일정한 힘으로 눌러야 한다고 상상해 보세요. 스펀지가 얼마나 무른지 짐작하고 정해 둔 깊이까지 누릅니다. 스펀지가 짐작보다 뻣뻣하면 훨씬 세게 누르게 됩니다.

[![팔 세 대](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*왼쪽부터 부드러운(옅은 색), 짐작한(호박색), 뻣뻣한(짙은 색) 스펀지를 같은 깊이로 누릅니다. 빨강은 힘입니다.*

## 개념

로봇은 10 N을 원합니다. 5000 N/m라고 짐작하고 2 mm 깊이로 누릅니다. 그런데 스펀지 윗면이 짐작보다 0.4 mm 낮습니다.

```text
실제로 눌린 깊이: 2.0 - 0.4 = 1.6 mm

무름      1000 N/m x 0.0016 m =  1.6 N
짐작대로  5000 N/m x 0.0016 m =  8 N
뻣뻣함   25000 N/m x 0.0016 m = 40 N
```

![위치 제어의 실패](../assets/diagram-position-miss.png)

*파랑은 원하는 힘(Want 10 N)이고 회색은 짐작(Assume)입니다. 보라는 그래서 누르는 깊이(Push 2 mm deep)입니다. 노랑은 실제 스펀지(Real sponge)이고 빨강은 실제 힘(Real force)입니다.*

힘 제어는 힘을 직접 잽니다. 모자란 힘 1 N마다 0.01 m/s로 움직입니다. 5000 N/m 스펀지에서 0.5 N이 모자랄 때를 계산합니다.

```text
속도:  0.01 x 0.5        = 0.005 m/s
1 ms 동안 더 들어감        0.005 mm
힘:    5000 x 0.000005   = 0.025 N 늘어남
이제 모자란 힘: 0.5 - 0.025 = 0.475 N
```

1 ms마다 차이의 5%가 줄어들어 10 N에 이릅니다.

![강성에 따른 힘](../assets/fig-force-vs-stiffness.png)

*주황은 위치 제어(position)이고 스펀지마다 힘이 다릅니다. 파랑은 힘 제어(force)이고 언제나 10 N입니다. 오른쪽 가로축은 스펀지의 뻣뻣함(stiffness)입니다.*

닦는 도구에는 둘 다 필요합니다. 책상을 따라서는 위치가, 책상 쪽으로는 힘이 필요합니다.

![selection 행렬이 축마다 제어 법칙 하나를 고르는 그림](../assets/diagram-hybrid-selection.png)

*파랑은 고르는 스위치(Selection)입니다. 초록은 x가 위치를 따르는 것(position law)이고 빨강은 y가 힘을 따르는 것(force law)입니다. 보라는 둘을 합친 도구의 속도(Tool velocity)입니다.*

![범프 표면](../assets/fig-hybrid-bumpy.png)

*회색은 울퉁불퉁한 면(surface)입니다. 주황은 위치만 쓴 것(position only)이고 힘이 0에서 20 N까지 흔들립니다. 파랑은 hybrid이고 7.3에서 12.7 N 사이입니다.*

<details><summary>The math (optional)</summary>

도구의 속도는 `v = ki (fd - f)`입니다. 한 번 움직일 때마다 차이에 `1 - ke ki dt`가 곱해지고 여기서는 0.95입니다. `ke ki dt`가 2를 넘으면 차이가 커지고 도구가 떨립니다.

</details>

## 만들기

```python
# "position" on 1000 N/m -> 1.6 N,  "force" on 1000 N/m -> 10 N
def probe(mode, ke, fd=FD, xs=XS, dt=1e-3, T=3.0, vmax=VMAX):
    x, n = 0.09, int(T / dt)
    out = {"t": np.arange(n) * dt, "x": np.zeros(n), "f": np.zeros(n)}
    for i in range(n):
        f = ke * max(x - xs, 0.0)                    # what the sensor reads
        if mode == "position":
            v = KP * (X_EST + fd / K_EST - x)        # go to the guessed depth
        else:
            v = KI * (fd - f)                        # too weak: deeper, too strong: back
        out["x"][i], out["f"][i] = x, f
        x += np.clip(v, -vmax, vmax) * dt
    return out

# S = [0, 1]: x follows a position, y follows a force -> 7.3 to 12.7 N on the bumps
def tool(S, ke, fd=FD, dt=1e-3):
    S, p, n = np.asarray(S, float), np.array([0.0, 0.099]), int(T_TOOL / dt)
    out = {k: np.zeros(n) for k in ("t", "x", "y", "f")}
    for i in range(n):
        t = i * dt
        f = ke * max(p[1] - (Y0 + BUMP * np.sin(2 * np.pi * p[0] / LAM)), 0.0)
        v_pos = KP * (np.array([VX * t, Y0 + fd / K_EST]) - p)
        v_frc = np.array([0.0, KI * (fd - f)])
        lim = np.array([1.0, VMAX if S[1] else 1.0])
        for k, val in zip(out, (t, p[0], p[1], f)):
            out[k][i] = val
        p = p + np.clip((1 - S) * v_pos + S * v_frc, -lim, lim) * dt    # each axis takes one of the two
    return out
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/02-force-and-hybrid-control -q
python3 phases/11-contact-and-manipulation/02-force-and-hybrid-control/code/main.py
```

## 실제 도구로 보기

물리 simulator인 MuJoCo에서 같은 누르기를 실행하고 안정된 힘을 강성에 깊이를 곱한 값과 비교하세요.

출처: Craig(11장)와 원 논문은 열어 보지 못했으므로 둘 다 대조하지 않았습니다.

## 결과물

`outputs/skill-force-control-check.md`는 접촉 작업에서 뻣뻣함에 따라 힘이 달라지는 명령과 너무 높은 gain을 찾는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 2000 N/m 스펀지가 3 mm 눌렸습니다. 힘은 얼마일까요?
2. 25000 N/m에서 0.5 N이 모자라고 힘 제어는 1 ms 동안 0.000005 m 더 들어갑니다. 그 뒤에는 얼마가 모자랄까요?
3. `code/main.py`에서 `0.100, 0.1004`를 `0.1004, 0.1004`로 바꾸세요. 로봇이 스펀지의 시작을 정확히 압니다. 위치 제어의 힘은 얼마가 될까요?

<details><summary>정답</summary>

1. 2000 x 0.003 = 6 N입니다.
2. 25000 x 0.000005 = 0.125 N 늘어나므로 0.375 N입니다. 뻣뻣할수록 빠릅니다.
3. 2, 10, 50 N입니다. 짐작한 뻣뻣함에서만 맞습니다.

사이트 미션: 10000 x 0.0016 = 16이므로 16 N입니다. 힘 제어는 여전히 10 N입니다.

</details>
