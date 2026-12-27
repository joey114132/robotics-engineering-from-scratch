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

실제 드론은 하루 종일 바람과 싸우므로 밀림에 맞서면서도 수평을 지켜야 합니다.

단순한 제어는 돌풍 토크를 gain `kp`로 나눈 만큼 기웁니다. 0.1 / 0.9 = 0.11 rad입니다.

해결책은 기억입니다. 드론이 수평이 아닌 동안 기억이 되미는 힘을 계속 더해서 돌풍과 같아지게 합니다.

![각도에 거는 PD 루프 하나는 기울기가 남는 그림](../assets/diagram-single-pd.png)

*단순한 제어는 기울기가 남습니다.*

![바깥 각도 루프가 안쪽 속도 루프를 감싼 cascade](../assets/diagram-cascade.png)

*바깥은 각도, 안쪽은 회전 속도인 두 루프에 기억이 붙습니다.*

[![같은 되미는 힘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*둘 다 같은 힘으로 되밀지만 수평인 것은 초록뿐입니다.*

돌풍이 멈춰도 기억에 되미는 힘이 아직 남아 있어서 드론이 반대쪽으로 조금 흔들립니다. 실제 드론은 기억이 끝없이 커지지 못하도록 제한합니다(windup).

![돌풍 응답](../assets/fig-gust-response.png)

*단순한 제어는 기울어진 채 남고 기억은 수평으로 돌아옵니다.*

<details><summary>The math (optional)</summary>

바깥 루프는 각도 오차 `e`를 회전 속도 명령 `omega_ref = k_theta * e`로 바꾸고 안쪽 루프는 회전 속도 오차를 토크로 바꿉니다.
안쪽이 P이면 `tau = k_w (k_theta e - omega)`이고 이것은 `kp = k_w k_theta`, `kd = k_w`인 PD와 똑같습니다.
일정한 돌풍 토크 `d`는 단순 PD에 오차 `d / kp`를 남깁니다.
회전 속도 오차의 적분(gain `k_i`)은 오차가 0일 때만 커지기를 멈추므로 결국 돌풍과 같은 크기가 됩니다.
안정하려면 `I s^3 + k_w s^2 + (k_w k_theta + k_i) s + k_i k_theta = 0`의 모든 근의 실수부가 음수여야 합니다.
`I = 0.004`, `kp = 0.9`, `kd = 0.084`, `k_i = 0.5`일 때 0.1 Nm 돌풍은 PD 루프를 0.11 rad(6.4도)에 붙잡아 둡니다.
캐스케이드는 약 4도에서 가장 크게 기울고 0.5초쯤에는 0.5도까지 줄어든 채 0.1 Nm로 되밉니다.
`k_i = 0`으로 두면 다시 단순 PD가 됩니다.

</details>

## 만들기

```python
def cascade(k_theta, k_w, k_i):
    z = [0.0]
    def ctrl(ref, th, w, dt):
        e_w = k_theta * (ref - th) - w
        z[0] += e_w * dt
        return k_w * e_w + k_i * z[0]
    return ctrl
```

기억을 끄면 단순 PD와 같습니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/10-legged-and-aerial/04-cascaded-attitude-control -q
python3 phases/10-legged-and-aerial/04-cascaded-attitude-control/code/main.py
```

## 실제 도구로 보기

마지막 테스트가 안정성을 완성된 SciPy 도구와 비교합니다.

## 결과물

`outputs/skill-cascade-loop-check.md`는 자세 캐스케이드의 적분과 windup 제한을 검토합니다.

## 연습 문제

1. 기억 `ki`를 `0.5`에서 `2.0`으로 키워 보세요. 돌풍 뒤의 흔들림이 줄어서 가장 낮은 기울기가 -3.91도에서 -2.1도가 됩니다. 왜 그럴까요?
2. `cascade` 안 `ctrl`의 return 줄을 아래로 바꿔 토크를 제한하고, 그다음 0.10도 써 보세요. 가장 크게 기운 각도를 보세요.
   ```python
   return float(np.clip(k_w * e_w + k_i * z[0], -0.12, 0.12))
   ```
3. `kd = 0.04`, `ki = 2.0`을 써 보세요. 드론이 걷잡을 수 없이 흔들립니다.
