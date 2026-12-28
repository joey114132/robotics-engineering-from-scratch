# 축-각과 Quaternion

> 로봇 손목이 왜 먼 길로 한 바퀴를 돌아 버리는지, 그리고 그것을 막는 한 줄짜리 검사를 알게 됩니다.

**유형:** 만들기   **선수 지식:** 01/01 회전과 SE(3)   **시간:** 약 15분

## 쉽게 말하면

로봇 손목이 왼쪽으로 아주 조금 돌라는 명령을 받아요. 오른쪽으로 거의 한 바퀴를 돌아도 거의 같은 쪽을 보게 돼요.

quaternion은 자세를 나타내는 숫자 네 개예요. 네 개의 부호를 모두 뒤집어도 같은 자세예요. 그래서 코드는 회전을 짧게 하려고 목표 자세의 부호를 뒤집을 수 있어요.

## 핵심 용어

- **Orientation**: 자세입니다. 어떤 것이 어느 쪽을 보는지를 말합니다.
- **Axis-angle**: 축과 각입니다. 회전을 어느 선(축) 둘레로 얼마나 도는지로 적는 방법입니다.
- **Quaternion**: 사원수입니다. 자세를 나타내는 숫자 네 개이고 각각 제곱해서 더하면 1입니다.
- **Dot product**: 내적입니다. 두 quaternion에서 같은 자리의 숫자끼리 곱해 모두 더한 값입니다.
- **Slerp**: 한 자세에서 다른 자세로 같은 빠르기로 매끄럽게 도는 방법입니다.

## 문제

로봇 손목에 아주 작은 오차를 고치라고 했는데 먼 길로 거의 한 바퀴를 돌았습니다. 목표가 부호가 뒤집힌 채 도착했고 코드가 그것을 그대로 믿었습니다.

## 개념

quaternion은 돈 각도의 절반을 담습니다. 첫 숫자는 그 절반의 cos이고 나머지 셋은 축 방향으로 적은 sin입니다. z축 둘레로 0.1 radian(5.7도) 돈 것과 거기에 한 바퀴를 더 돈 것을 적어 봅시다.

```text
적는 순서: (w, x, y, z)

0.1 rad: 절반은 0.05
cos 0.05 = 0.999   sin 0.05 = 0.050
q = (0.999, 0, 0, 0.050)

0.1 + 6.283 = 6.383 rad: 절반은 3.192
cos 3.192 = -0.999  sin 3.192 = -0.050
q = (-0.999, 0, 0, -0.050)
```

한 바퀴를 더 돌아도 눈에 보이는 자세는 같은데 부호는 모두 뒤집혔습니다.

![q와 -q](../assets/diagram-double-cover.png)

*파란 상자의 숫자 두 벌은 0.1 rad 돈 것(Turn 0.1 rad)과 한 바퀴를 더 돈 것(plus a full turn)입니다. 둘 다 초록 상자의 같은 자세(Same pose)입니다.*

[![손목 두 개, 한 자세](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파란 손목은 0.1 radian을 돌았고 초록 손목은 한 바퀴를 더 돌았습니다. 호박색 바늘은 각도의 절반을 가리키고 끝에는 서로 반대쪽을 봅니다.*

slerp는 dot product가 음수이면 먼 길로 돕니다. 그래서 먼저 확인합니다.

```text
시작 = (1, 0, 0, 0)
목표 = (-0.999, 0, 0, -0.050)
dot: 1 x -0.999 + 0 + 0 + 0 = -0.999
음수이므로 목표의 부호를 뒤집음

목표 = (0.999, 0, 0, 0.050)
dot: 0.999, 양수

안 뒤집으면: 360 - 5.7 = 354.3도
뒤집으면: 5.7도
```

![slerp 부호 확인](../assets/diagram-slerp-sign-fix.png)

*노란 마름모가 검사입니다. dot product가 음수(negative)인지 봅니다. yes(예)이면 보라 상자에서 부호를 뒤집고(Flip the sign) no(아니요)이면 바로 갑니다. 초록 상자는 짧은 길(short way)로 도는 결과입니다.*

![누적 각도](../assets/fig-slerp-long-way.png)

*세로축은 손목 각도(wrist angle)입니다. 검사가 없으면(주황) 거의 한 바퀴를 돌고 검사를 하면(파랑) 5.7도만 돕니다.*

함정이 두 개 더 있습니다. Python 도구인 SciPy는 (x, y, z, w) 순서로 적습니다. 순서를 잘못 읽어도 오류는 나지 않고 다른 회전이 됩니다. 그리고 Rodrigues 공식은 축과 각도를 quaternion이 아니라 회전 행렬로 바꿉니다.

<details><summary>The math (optional)</summary>

축 `k` 둘레로 각도 `t`만큼 도는 회전은 `(cos(t/2), sin(t/2) k)`입니다. `t`에 `2 pi`를 더하면 절반인 각도에는 `pi`가 더해지고 모든 부호가 뒤집힙니다.

Rodrigues 공식은 `R = I + sin(t) K + (1 - cos(t)) K^2`입니다. `K`는 축으로 만든 표입니다.

</details>

## 만들기

```python
def quat_from_axis_angle(axis, angle):   # ([0, 0, 1], 0.1) gives about [0.999, 0, 0, 0.050]
    return np.concatenate([[np.cos(angle / 2)], np.sin(angle / 2) * _unit(axis)])

def slerp(q0, q1, t, fix=True):   # t = 0 gives q0, t = 1 gives q1 (or -q1, the same pose), t = 0.5 is halfway
    d = float(q0 @ q1)   # the dot product
    if fix and d < 0:
        q1, d = -q1, -d   # negative: flip the target's signs, so the turn is short
    om = np.arccos(min(d, 1.0))
    if om < 1e-9:
        return q0
    return (np.sin((1 - t) * om) * q0 + np.sin(t * om) * q1) / np.sin(om)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/03-axis-angle-and-quaternions -q
python3 phases/01-math-foundations/03-axis-angle-and-quaternions/code/main.py
```

## 실제 도구로 보기

SciPy에 `Rotation.from_quat`과 `Slerp`가 있습니다.

출처: Craig, *Introduction to Robotics*, 3판, 2장(Euler parameters, 절 번호는 확인하지 못했습니다).

## 결과물

`outputs/skill-quaternion-sign-check.md`는 두 자세 사이를 도는 코드를 확인하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. z축 둘레로 반 바퀴(180도) 도는 quaternion을 적어 보세요.
2. 목표가 (-0.71, 0, 0, -0.71)입니다. 4분의 1바퀴인데 부호가 뒤집혔습니다. (1, 0, 0, 0)과의 dot product는 얼마일까요? 부호를 뒤집을 때와 안 뒤집을 때 손목은 몇 도를 돌까요?
3. (0.999, 0, 0, 0.050)을 SciPy의 순서로 적어 보세요.

<details><summary>정답</summary>

1. 180도의 절반은 90도이고 cos는 0, sin은 1이므로 (0, 0, 0, 1)입니다.
2. -0.71입니다. 뒤집으면 90도, 안 뒤집으면 360 - 90 = 270도를 돕니다.
3. (0, 0, 0.050, 0.999)입니다.

사이트 미션: 안 뒤집으면 5.28 radian(6.28 - 1)이고 뒤집으면 1.0 radian입니다.

</details>
