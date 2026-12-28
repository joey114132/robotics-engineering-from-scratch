# Jacobian: joint 속도, tip 속도, 힘

> joint 속도가 손의 속도를 어떻게 정하는지, 손이 가하는 힘이 모터 torque로 어떻게 바뀌는지 알게 됩니다.

**유형:** 만들기   **선수 지식:** 02/01 DH 표와 URDF origin, 02/02 역기구학   **시간:** 약 15분

## 쉽게 말하면

작은 로봇 팔의 어깨를 일정하게 돌리면 손끝은 어깨를 중심으로 원을 그리며 돌아요. 어깨에서 멀수록 더 빨리 움직여요. 그래서 손끝의 속도와 방향은 자세에 따라 달라져요.

Jacobian은 현재 자세에서 이 관계를 표로 만든 것이에요. 관절 속도를 넣으면 손끝의 움직임이 나와요. 표를 옆으로 뒤집으면 손끝이 가하는 힘을 각 모터가 내야 하는 비트는 힘으로 바꿔 줘요.

## 핵심 용어

- **Jacobian (`J`)**: 야코비안입니다. 현재 자세에서 관절 속도를 손끝의 속도와 방향으로 바꾸는 숫자 표입니다.
- **Tip**: 손끝입니다. 손이나 도구가 달린 팔의 끝입니다.
- **Torque (`tau`)**: 토크입니다. 모터가 관절을 돌리는 힘처럼 비트는 힘입니다.
- **Transpose (`J^T`)**: 전치입니다. 같은 표의 행과 열을 맞바꾼 것입니다.
- **Finite difference**: 유한 차분입니다. 입력을 아주 조금 움직여 출력이 변하는 것을 보고 기울기를 추정하는 방법입니다.

## 문제

로봇 팔의 손을 직선으로 움직이고 싶고 손이 무언가를 누를 때 각 모터가 얼마나 밀어야 하는지도 알고 싶습니다. 부호가 하나 틀려도 위치만 확인하는 테스트에서는 드러나지 않습니다.

## 개념

link가 0.5 m와 0.4 m인 팔에서 어깨는 0도이고 팔꿈치는 90도입니다. 관절이 1초에 1 radian으로 돌면 손끝은 옆으로 움직입니다. 관절에서 손끝까지가 (가로, 위)이면 속도는 (-위, 가로)입니다.

```text
어깨에서 손끝까지 (0.5, 0.4)
손끝의 속도 (-0.4, 0.5) m/s
팔꿈치에서 손끝까지 (0, 0.4)
손끝의 속도 (-0.4, 0) m/s

          어깨      팔꿈치
손끝 x    -0.4     -0.4
손끝 y     0.5      0
```

속도는 행을 따라 계산하고 힘은 열을 따라 계산합니다.

```text
속도: 어깨 1, 팔꿈치 -1
x: -0.4 x 1 + -0.4 x -1 = 0
y:  0.5 x 1 +  0   x -1 = 0.5 m/s, 위로

힘: 위로 10 N을 밀기
어깨:   -0.4 x 0 + 0.5 x 10 = 5 N m
팔꿈치: -0.4 x 0 + 0   x 10 = 0
```

![한 행렬을 두 번 쓴다](../assets/diagram-bridge.png)

*파랑은 넣는 것입니다. 관절 속도(Speeds)와 힘(Force)입니다. 보라는 표(Times J)와 뒤집은 표(Times J^T)를 곱하는 것입니다. 초록은 나오는 것입니다. 손끝 속도(Tip speed)와 토크(Torques)입니다.*

[![뻗는 동안의 torque](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*빨간 화살표는 블록을 받치려고 위로 미는 힘입니다. 호박색 막대는 어깨와 팔꿈치의 토크입니다. 팔을 뻗으면 어깨 토크가 훨씬 커집니다.*

표를 만드는 두 번째 방법은 관절을 하나씩 조금 움직여 손끝을 보는 것입니다.

![J를 만드는 두 방법](../assets/diagram-two-ways.png)

*보라는 공식으로 한 번, 조금씩 움직여서 한 번 만드는 것(Build J twice)입니다. 노랑은 둘이 같은지 묻는 검사(Same J?)입니다. 초록은 둘 다 맞는 것이고 빨강은 버그를 찾아야 하는 것(find the bug)입니다.*

![step 크기와 쉬운 손 움직임](../assets/fig-jacobian.png)

*왼쪽은 움직이는 크기(step)에 따른 오차입니다. 1e-12처럼 너무 작으면(too small) 반올림 잡음에 묻히고 너무 크면(too large) 길이 휜 만큼 틀립니다. 오른쪽 점선은 손끝 속도입니다. 굽은 팔(bent, 파랑)은 어느 쪽으로든 움직입니다. 거의 곧은 팔(nearly straight, 주황)은 팔 방향으로는 거의 못 움직입니다.*

<details><summary>The math (optional)</summary>

`v = J qd`이고 `tau = J^T F`입니다(Craig 5장). 손끝의 일률 `F . v`는 관절의 일률 `tau . qd`와 같습니다.
영상의 블록은 2 kg이고 `F = 2 x 9.81 = 19.62` N입니다. 팔을 수평으로 쭉 펴면 어깨에 19.62 x 0.9 = 17.7 N m가 필요합니다.

</details>

## 만들기

```python
def jacobian(q, L):   # jacobian([0, np.pi / 2], (0.5, 0.4)) gives [[-0.4, -0.4], [0.5, 0]]
    (l1, l2), (q1, q2) = L, q
    s1, c1, s12, c12 = np.sin(q1), np.cos(q1), np.sin(q1 + q2), np.cos(q1 + q2)
    return np.array([[-l1 * s1 - l2 * s12, -l2 * s12], [l1 * c1 + l2 * c12, l2 * c12]])

def jacobian_fd(q, L, eps=1e-6):   # the same table by nudging; main.py finds a gap of about 3e-11, rounding noise
    q = np.asarray(q, float)
    cols = []
    for j in range(len(q)):
        dq = np.zeros_like(q)
        dq[j] = eps
        cols.append((fk(q + dq, L) - fk(q - dq, L)) / (2 * eps))   # how far the tip moved, per radian
    return np.column_stack(cols)

def J_times(J, qd):   # joint speeds (1, -1) give tip speed (0, 0.5)
    return J @ np.asarray(qd, float)

def joint_torque(J, F):   # a push of (0, 10) N gives torques (5, 0) N m
    return J.T @ np.asarray(F, float)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/03-jacobian-and-velocity -q
python3 phases/02-manipulator-kinematics/03-jacobian-and-velocity/code/main.py
```

## 실제 도구로 보기

physics engine은 Jacobian을 돌려줍니다. 하나를 골라 무작위 자세 여러 곳에서 조금씩 움직여 만든 표와 비교하세요. 반듯한 자세에서는 틀린 부호가 숨을 수 있습니다.

## 결과물

`outputs/skill-jacobian-check.md`는 조금씩 움직이는 방법과 일률로 Jacobian을 검사하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 같은 자세에서 두 관절이 모두 1초에 1 radian으로 돕니다. 손끝은 어떻게 움직일까요?
2. 같은 자세에서 위로 20 N을 밉니다. 두 토크는 얼마일까요?
3. 팔을 곧게 폈습니다. 손끝은 어깨에서 (0.9, 0), 팔꿈치에서 (0.4, 0)에 있습니다. 표를 적어 보세요. 그다음 `code/main.py`에서 `[0.3, 0.8]`을 `[0.0, 0.0]`으로 바꾸세요. 관절 속도가 1초에 0.5와 -0.2 radian이면 손끝 속도는 얼마일까요?

<details><summary>정답</summary>

1. x는 -0.4 - 0.4 = -0.8이고 y는 0.5 + 0 = 0.5 m/s입니다.
2. 어깨는 0.5 x 20 = 10 N m이고 팔꿈치는 0입니다.
3. x 행은 0, 0이고 y 행은 0.9, 0.4입니다. 그래서 x는 0이고 y는 0.45 - 0.08 = 0.37 m/s입니다. 나중에 숫자를 되돌리세요.

사이트 미션: 더 큽니다. 약 1.1e-05입니다. step이 크면 휜 길을 더 많이 따라가기 때문입니다.

</details>
