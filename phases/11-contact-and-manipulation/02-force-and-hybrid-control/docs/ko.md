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

*같은 깊이로 스펀지 세 개를 누르면 힘이 크게 다릅니다.*

## 개념

force control은 누르는 힘을 직접 재서 짐작을 건너뜁니다. 힘은 강성에 눌린 깊이를 곱한 값입니다. 5000 N/m x 0.002 m = 10 N입니다.

step마다 이렇게 됩니다.
```text
힘 차이 = 힘 차이 * (1 - ke * ki * dt)
약 1 / (ke * ki)초 만에 자리를 잡는다
뻣뻣한 표면 = 큰 ke = 더 빠르다
ke * ki * dt 가 2를 넘으면 step마다 더 크게 흔들린다
```

![위치 제어의 실패](../assets/diagram-position-miss.png)

*명령은 짐작한 강성에서만 맞습니다.*

![강성에 따른 힘](../assets/fig-force-vs-stiffness.png)

*force control은 모든 표면에서 목표에 도달합니다.*

실제 작업은 둘 다 필요합니다. 이것이 hybrid control입니다.

![selection 행렬이 축마다 제어 법칙 하나를 고르는 그림](../assets/diagram-hybrid-selection.png)

*x 방향은 위치, y 방향은 힘입니다.*

![범프 표면](../assets/fig-hybrid-bumpy.png)

*하이브리드 제어는 범프 위에서 힘의 변동을 줄입니다.*

<details><summary>The math (optional)</summary>

로봇이 10 N으로 누르려고 5000 N/m로 가정하고 2 mm만큼 누르라고 명령하지만 스펀지 윗면이 0.4 mm 낮아서 1.6 mm만 눌립니다.
그러면 강성이 1000 N/m인 스펀지는 1.6 N, 5000 N/m는 8 N, 25000 N/m는 40 N의 힘이 나옵니다.
힘 루프는 도구 끝을 속도 `v = ki * (fd - f)`로 움직입니다.
`fd`는 원하는 힘이고 `f`는 잰 힘입니다.
spring 표면 `f = ke * x`에서는 차이가 `1 / (ke * ki)`초마다 약 3분의 2씩 줄어듭니다.
한 스텝(`dt`)마다 차이에 `1 - ke * ki * dt`가 곱해집니다. `ke * ki * dt < 1`이면 차이가 꾸준히 줄어서 더 뻣뻣한 표면일수록 더 빨리 안정됩니다. 1과 2 사이에서는 스텝마다 부호가 뒤집히고 더 느리게 안정되며 2를 넘으면 흔들립니다.
선택 행렬 `S`는 각 축에 제어 법칙을 하나씩 정해 줍니다. 코드는 그 대각 성분만 `S = [0, 1]`로 저장하며 x는 위치, y는 힘 제어입니다.

</details>

## 만들기

축마다 자기 규칙을 씁니다.

```python
v = (1 - S) * v_pos + S * v_frc
p = p + np.clip(v, -lim, lim) * dt
```

가정은 도구가 명령대로 정확히 움직이고 스펀지가 spring처럼 작용하며 힘 측정에 잡음이 없다는 것입니다.

`main.py`는 울퉁불퉁한 표면도 지나갑니다. 0.5초 뒤부터 위치 제어만 쓰면 힘이 0에서 20 N까지 출렁입니다. hybrid는 7.3에서 12.7 N 사이에 머뭅니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/02-force-and-hybrid-control -q
python3 phases/11-contact-and-manipulation/02-force-and-hybrid-control/code/main.py
```

## 실제 도구로 보기

물리 simulator인 MuJoCo에서 같은 누르기를 실행하고 안정된 힘을 강성에 깊이를 곱한 값과 비교하세요.

출처: Craig(11장)와 원 논문은 열어 보지 못했으므로 둘 다 대조하지 않았습니다.

## 결과물

`outputs/skill-force-control-check.md`는 접촉 작업에서 강성에 민감한 명령과 높은 gain을 점검합니다.

## 연습 문제

1. `X_EST`를 실제 표면 위치인 `0.1004`로 두세요(출력의 `5000.0` 행에서는 `K_EST`가 이미 맞습니다). 위치 제어도 10 N에 닿지만 그 표면에서만 그렇습니다.
2. 힘을 흔들어 보세요. `code/main.py`에서 `KI`를 `0.5`로, `VMAX`를 `1.0`으로 바꾸고 `print(probe("force", 5e3)["f"][-5:])`를 마지막에 들여 써서 추가하세요.
3. `probe`의 `v = KI * (fd - f)` 줄을 아래 줄로 바꿔 힘을 20 ms 늦게 읽으세요. 2번의 print 줄은 두고 `VMAX`는 `0.01`로 한 뒤 `KI`에 0.01과 0.02를 넣어 보세요.
   ```python
   v = KI * (fd - out["f"][max(i - 20, 0)])
   ```
