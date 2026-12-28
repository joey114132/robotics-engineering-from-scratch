# 순기구학 (Forward Kinematics)

> 로봇 팔의 joint 각도를 손의 위치로 바꾸는 법을 알게 됩니다.

**유형:** 만들기   **선수 지식:** 01/01 회전과 SE(3)   **시간:** 약 15분

## 쉽게 말하면

작은 책상용 로봇 팔에는 어깨에 모터가 하나, 팔꿈치에 모터가 하나 있어요.

forward kinematics는 이 회전을 base에서 손까지 따라가요. 각 link는 앞쪽 관절 각도를 모두 합친 방향을 향해요. link마다 그 방향으로 한 걸음씩 나아가 걸음을 모두 더하면 손끝이 어디에 닿는지 알 수 있어요.

## 핵심 용어

- **Link**: 링크입니다. 두 관절 사이의 단단한 막대입니다.
- **Joint angle (`q`)**: 관절 각도입니다. 관절이 각도가 0인 위치에서 얼마나 돌았는지를 말합니다.
- **Forward kinematics (FK)**: 순기구학입니다. 관절 각도로부터 손끝이 어디에 있는지 구하는 계산입니다.
- **Tip pose**: 팔 끝이 어디에 있고 어느 쪽을 향하는지입니다.
- **Workspace**: 작업 공간입니다. 손끝이 닿을 수 있는 모든 곳입니다.

## 문제

로봇 팔에게 손을 한 곳에 놓으라고 말해도 모터는 관절 각도만 압니다. 그래서 코드가 주어진 각도에서 손이 어디에 놓이는지 계산해야 합니다.

## 개념

무엇이든 잡으려면 로봇은 먼저 자기 손이 어디에 있는지 알아야 합니다. base에서 시작해 관절마다 그 각도만큼 돌고 link를 따라 한 걸음씩 나아갑니다.

![돌고 한 걸음](../assets/diagram-fk-walk.png)

*번호를 따라가세요. 회색은 base입니다. 보라 상자는 돌기(Turn, Rz)와 걷기(Step, Tx)를 번갈아 하는 모습입니다. 초록이 팔 끝(Tip pose)입니다. shoulder는 어깨이고 elbow는 팔꿈치입니다.*

link 길이가 1 m와 0.5 m인 팔이 있습니다. 어깨를 위로 90도 돌리고 팔꿈치를 반대로 90도 돌립니다.

```text
link 1의 방향: 90도, 똑바로 위
x: 1 x 0 = 0      y: 1 x 1 = 1

link 2의 방향: 90 - 90 = 0도
x: 0.5 x 1 = 0.5  y: 0.5 x 0 = 0

손끝: (0 + 0.5, 1 + 0) = (0.5, 1)
```

어깨가 돈 것을 빼먹는 실수가 흔합니다.

```text
link 2의 방향을 -90도(아래)로 잘못 읽음
x: 0.5 x 0 = 0    y: 0.5 x -1 = -0.5
손끝: (0, 1 - 0.5) = (0, 0.5)  틀림
```

[![팔이 어깨를 돌리고 이어서 팔꿈치를 돌립니다](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 공이 맞는 손끝 (0.5, 1)이고 빨간 공이 실수로 나온 (0, 0.5)입니다.*

손은 팔을 곧게 폈을 때 가장 멀고 나머지 link가 가장 긴 link 쪽으로 접혔을 때 가장 가깝습니다.

```text
link 3과 1:  가장 멀 때     3 + 1 = 4
             가장 가까울 때 3 - 1 = 2
link 1과 1:  가장 멀 때     1 + 1 = 2
             가장 가까울 때 1 - 1 = 0
```

![팁이 base로 돌아올 수 있는 경우](../assets/diagram-reach-bounds.png)

*파랑은 link 길이입니다. 보라는 가장 가까운 거리와 가장 먼 거리(reach)입니다. 초록은 꽉 찬 원판(Full disc)입니다. 빨강은 긴 link 때문에 가운데에 구멍이 난 고리(Ring with a hole)입니다.*

![작업 공간 표본](../assets/fig-workspace.png)

*파란 점은 두 팔의 손이 닿은 곳 3,000개씩입니다. 주황 고리는 가장 가까운 거리와 가장 먼 거리입니다.*

<details><summary>The math (optional)</summary>

손끝의 pose는 `Rz(q1) Tx(l1) Rz(q2) Tx(l2)`를 차례로 곱한 것입니다. `Rz`는 z축 둘레로 돌리고 `Tx`는 link 자신의 x축을 따라 옮깁니다.
가장 가까운 거리는 `max(0, 2*longest - sum)`입니다. `longest`는 가장 긴 link이고 `sum`은 길이의 합입니다.

</details>

## 만들기

함수 두 개가 서로 다른 방법으로 손끝을 구합니다. 둘이 같은 실수를 하기는 어려우므로 테스트가 두 답이 같은지 확인합니다.

```python
def fk_planar(lengths, angles):   # fk_planar([1.0, 0.5], [np.pi / 2, -np.pi / 2]) gives about (0.5, 1.0, 0.0)
    heading = np.cumsum(angles)   # adds the angles as it goes: [90, -90] degrees gives [90, 0]
    x = float(np.sum(np.asarray(lengths) * np.cos(heading)))
    y = float(np.sum(np.asarray(lengths) * np.sin(heading)))
    return x, y, float(heading[-1])

def fk_chain(angles, lengths) -> np.ndarray:   # the same answer from lesson 11's tables: turn, step, turn, step
    T = np.eye(4)
    for q, l in zip(angles, lengths):
        T = T @ _rz(q) @ _tx(l)
    return T

def reach_bounds(lengths):   # reach_bounds([3.0, 1.0]) gives (2.0, 4.0): nearest, farthest
    hi = float(sum(lengths))
    lo = max(0.0, 2 * max(lengths) - hi)
    return lo, hi
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/02-forward-kinematics -q
python3 phases/01-math-foundations/02-forward-kinematics/code/main.py
```

## 실제 도구로 보기

실제 팔의 link는 URDF 파일(레슨 9)에 적혀 있습니다. 답이 늘 같은 만큼씩 어긋나면 그 파일의 offset과 단위부터 확인하세요.

출처: Craig, *Introduction to Robotics*, 3판, 3장.

## 결과물

`outputs/skill-fk-check.md`는 FK 코드를 두 번째 구현과 비교하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 같은 팔에서 어깨가 0도이고 팔꿈치가 90도입니다. 손끝은 어디에 있을까요?
2. link가 3 m, 1 m, 1 m인 팔이 있습니다. 손은 얼마나 가까이, 얼마나 멀리 갈 수 있을까요?
3. `code/main.py`에서 `[np.pi / 2, -np.pi / 2]`를 `[np.pi / 2, np.pi / 2]`로 바꾸세요. 손끝은 어디에 있을까요?

<details><summary>정답</summary>

1. link 1이 (1, 0)을 주고 link 2는 90도를 향해 (0, 0.5)를 더합니다. 손끝은 (1, 0.5)입니다.
2. 가장 멀 때 3 + 1 + 1 = 5 m이고 가장 가까울 때 3 - 2 = 1 m입니다.
3. link 2가 90 + 90 = 180도, 곧 똑바로 뒤를 향하므로 (-0.5, 1)입니다. 세 번째로 나오는 3.14는 그 방향을 radian으로 적은 값입니다. 나중에 빼기 기호를 되돌리세요.

사이트 미션: 가장 가까울 때 0.5 m이고 가장 멀 때 3.5 m입니다.

</details>
