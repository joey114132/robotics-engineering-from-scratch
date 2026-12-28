# 2링크 팔의 역기구학

> 팔의 손이 한 점에 닿게 하는 joint 각도를 구하는 법과, 닿을 수 없는 경우를 알아내는 법을 알게 됩니다.

**유형:** 만들기   **선수 지식:** 01/02 순기구학, 02/01 DH 표와 URDF origin   **시간:** 약 15분

## 쉽게 말하면

작은 로봇 팔은 link가 두 개이고 손이 공에 닿아야 해요. base와 팔꿈치와 공이 삼각형을 이뤄요. 팔꿈치는 base에서 공까지 이은 선의 양쪽 어느 쪽에든 놓일 수 있어서 닿는 방법이 두 가지예요.

팔을 쭉 폈을 때보다 먼 곳에는 닿지 못해요. inverse kinematics(IK)는 목표에 맞는 관절 각도를 구하고 forward kinematics(FK)는 그 각도를 확인해요.

## 핵심 용어

- **Inverse kinematics (IK)**: 역기구학입니다. 손이 목표에 놓이도록 관절 각도를 구하는 계산입니다.
- **Elbow down / elbow up**: 같은 목표에 닿는 두 가지 팔 모양입니다. 팔꿈치가 아래에 있거나 위에 있습니다.
- **Law of cosines**: 코사인 법칙입니다. 삼각형의 세 변 길이로부터 각도를 구하는 규칙입니다.
- **Reach band**: 팔이 닿을 수 있는 목표의 띠입니다. 두 link 길이의 차보다 가깝지 않고 합보다 멀지 않은 곳입니다.
- **Not-a-number (`nan`)**: 코사인이 2인 각도를 구하라는 것처럼 답이 없는 계산이 내놓는 결과입니다.
- **Tolerance**: 허용 오차입니다. 반올림 잡음을 실패로 보지 않도록 허용하는 아주 작은 차이입니다.

## 문제

로봇 팔에게 한 점을 건드리라고 했는데 계산이 `nan`으로 실패하거나 팔이 엉뚱한 방향으로 접힙니다. 닿을 수 없는 목표를 숨기는 solver는 팔을 엉뚱한 곳으로 보냅니다.

## 개념

삼각형의 세 변을 알고 있습니다. link 두 개와 공까지의 거리입니다. 코사인 법칙은 이 셋으로 팔꿈치 각도를 구합니다. 팔꿈치 각도는 팔을 곧게 폈을 때 0입니다.

link가 둘 다 1 m이고 공이 (1, 1)에 있습니다.

```text
거리의 제곱: 1 x 1 + 1 x 1 = 2

cos(팔꿈치) = (2 - 1 x 1 - 1 x 1)
              / (2 x 1 x 1)
            = 0 / 2 = 0
팔꿈치 = 90도 또는 -90도
```

![삼각형으로 푸는 IK](../assets/diagram-triangle.png)

*번호를 따라가세요. 파랑은 base에서 r만큼 떨어진 공(Ball)입니다. 보라는 계산입니다. 코사인 법칙(Law of cosines)으로 팔꿈치 각도 q2를 구하고 끝으로 어깨 각도 q1을 구합니다. 노랑은 답이 둘(two elbows)이라는 뜻입니다.*

팔꿈치가 선의 양쪽에 놓일 수 있어서 답이 둘입니다. 두 팔을 따라 걸어 확인합니다.

```text
elbow down: 어깨 0도, 팔꿈치 90도
(1, 0) + (0, 1) = (1, 1)

elbow up: 어깨 90도, 팔꿈치 -90도
(0, 1) + (1, 0) = (1, 1)
```

[![원을 도는 목표를 따라가는 elbow](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파란 팔은 elbow down이고 초록 팔은 elbow up입니다. 검은 선은 base에서 공까지의 거리입니다. 공이 돌아도 거리가 그대로라서 팔꿈치 각도도 그대로입니다.*

계산하기 전에 공이 닿는 띠 안에 있는지 먼저 봅니다.

```text
link 0.5와 0.4
가장 멀 때:     0.5 + 0.4 = 0.9
가장 가까울 때: 0.5 - 0.4 = 0.1
```

![도달 검사와 FK 검사](../assets/diagram-decision.png)

*노랑은 띠 안에 있는지 묻는 검사(r inside the band?)입니다. 빨강은 거부(Refuse)입니다. 보라는 답 두 개(Two answers)입니다. 초록은 FK로 확인하면 공에 닿아야 한다는 뜻입니다.*

![두 elbow와 도달 한계](../assets/fig-two-elbows.png)

*파랑은 elbow down이고 주황은 elbow up입니다. 오른쪽은 목표가 바깥으로 갈 때의 관절 각도(joint angle)입니다. 두 답은 완전히 뻗은 곳에서 하나로 합쳐집니다. 회색은 닿지 않는 곳(unreachable)입니다.*

<details><summary>The math (optional)</summary>

`cos q2 = (r² - L1² - L2²) / (2 L1 L2)`입니다(Craig 4장). `q1`은 공을 향한 방향에서 삼각형의 base 쪽 각도를 뺀 값입니다.
link 0.5 m와 0.4 m에서 목표가 (0.6, 0.3) m이면 `cos q2 = 0.1`이고 `q2 = ±1.47` rad(84°)입니다.

</details>

## 만들기

`ik()` 함수의 핵심입니다. `l1`과 `l2`는 link 길이이고 `(x, y)`는 공의 위치입니다.

```python
c2 = (x * x + y * y - l1 * l1 - l2 * l2) / (2 * l1 * l2)  # links 1 and 1, ball (1, 1): (2 - 1 - 1) / 2 = 0
if abs(c2) > 1 + tol:                                     # tol: a tiny allowance for rounding, 1e-9
    raise ValueError(f"unreachable: |p| = {np.hypot(x, y):.4f} m, reachable band is {abs(l1 - l2):.4f} to {l1 + l2:.4f} m")
c2 = np.clip(c2, -1.0, 1.0)                               # 1.0000000001 becomes 1
s2 = np.sqrt(1 - c2 * c2) * (1 if elbow == "down" else -1)   # the sign picks the elbow: 1 or -1
q2 = np.arctan2(s2, c2)                                   # 90 or -90 degrees, in radians
q1 = np.arctan2(y, x) - np.arctan2(l2 * s2, l1 + l2 * c2)    # down: 45 - 45 = 0.  up: 45 + 45 = 90 degrees
```

테스트는 목표 200개를 IK에 넣고 나온 각도를 다시 FK에 넣어 봅니다. 두 팔꿈치 모두에서 합니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/02-inverse-kinematics-2link -q
python3 phases/02-manipulator-kinematics/02-inverse-kinematics-2link/code/main.py
```

## 실제 도구로 보기

관절이 더 많은 팔은 수치 solver(레슨 20)를 씁니다. 하나를 골라 이 공식과 비교해 보세요.

## 결과물

`outputs/skill-ik-answer-check.md`는 모든 IK 답을 팔이 움직이기 전에 검사하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. link가 3 m와 4 m이고 공이 5 m 떨어져 있습니다. 팔꿈치 각도는 몇 도일까요?
2. link가 3 m와 1 m입니다. 1 m 떨어진 공에 손이 닿을까요? 4 m 떨어진 공은 어떨까요?
3. `code/main.py`에서 `(0.6, 0.3)`을 `(0.5, 0.4)`로 바꾸세요. elbow down일 때 어깨와 팔꿈치 각도는 얼마일까요?

<details><summary>정답</summary>

1. (25 - 9 - 16) / 24 = 0이므로 90도 또는 -90도입니다.
2. 1 m에는 닿지 않습니다. 가장 가까운 거리가 3 - 1 = 2 m입니다. 4 m에는 완전히 뻗어서 닿고 답은 하나뿐입니다.
3. 첫 link가 x축을 따라 눕고 둘째 link가 위를 향합니다. 0도와 90도이고 radian으로 [0. 1.5708]이 나옵니다. 나중에 목표를 되돌리세요.

사이트 미션: 두 답 모두 0과 0입니다. 완전히 뻗으면 두 팔꿈치가 곧은 팔 하나로 합쳐집니다. -0.도 0입니다.

</details>
