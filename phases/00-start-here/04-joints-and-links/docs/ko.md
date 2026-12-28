# 관절과 링크

> 경첩마다 돈 정도와 막대의 길이만으로 로봇 팔의 손이 어디에 있는지 알아내는 법을 배웁니다.

**유형:** 배우기   **선수 지식:** 00/03 각도와 radian   **시간:** 약 15분

## 쉽게 말하면

팔은 단단한 막대 몇 개를 경첩으로 이은 것이에요. 어깨와 팔꿈치를 떠올려 보세요. 팔꿈치만 굽히면 손은 팔꿈치를 중심으로 원을 그리며 움직여요. 아래팔이 늘어나지 않기 때문이에요.

그래서 막대의 길이와 경첩이 돈 정도를 알면 손의 위치를 정확히 알 수 있어요.

## 핵심 용어

- **Joint**: 관절입니다. 돌아가는 경첩이고 얼마나 돌았는지는 각도로 나타냅니다.
- **Link**: 링크입니다. 두 관절 사이의 단단한 막대이고 휘거나 늘어나지 않습니다.
- **Hand**: 손입니다. 마지막 링크의 끝이고 우리가 원하는 곳에 놓고 싶은 지점입니다.
- **cos and sin**: 코사인과 사인입니다. 길이 1인 막대가 어떤 각도로 서 있을 때 끝이 가로로 간 거리가 cos이고 위로 간 거리가 sin입니다.

## 문제

손이 컵에 닿게 하고 싶지만 시킬 수 있는 것은 joint를 얼마나 돌릴지뿐입니다. 그래서 손이 어디에 놓이는지 알아야 합니다.

## 개념

로봇 팔의 프로그램은 손이 어디에 있는지 알아야 컵에 손을 댈 수 있습니다.

![팔의 부품](../assets/diagram-arm-parts.png)

*회색 상자(Base)는 바닥에 고정된(fixed) 받침입니다. 노란 상자(Joint)는 경첩(hinge)이고 바로 뒤에 있는 파란 상자(Link), 곧 단단한 막대(rigid bar)를 돌립니다. 초록 상자가 손(Hand)입니다.*

각도는 옆으로 곧게 뻗은 방향을 0도로 두고 위로 올라가며 셉니다. 계산기를 도(degree)로 맞추고 cos와 sin 버튼을 누르면 이 표가 나옵니다.

```text
길이 1인 막대
각도     가로 (cos)   위 (sin)
  0도     1           0
 30도     0.87        0.5
 60도     0.5         0.87
 90도     0           1
120도    -0.5         0.87
(-0.5: 똑바로 선 것을 지나 뒤로 기욺)
```

막대 길이가 1이 아니면 그 길이를 곱합니다. 두 번째 link는 첫 번째 link의 끝에서 시작하고 각도도 첫 번째 link를 기준으로 잽니다. 그래서 각도를 먼저 더하고 그다음에 거리를 더합니다.

```text
link 1: 0.4 m, 30도 돌림
가로: 0.4 x 0.87 = 0.35
위:   0.4 x 0.5  = 0.2

link 2: 0.3 m, 거기서 60도 더 돌림
향하는 방향은 30 + 60 = 90도
가로: 0.3 x 0 = 0
위:   0.3 x 1 = 0.3

손
가로: 0.35 + 0  = 0.35 m
위:   0.2 + 0.3 = 0.5 m
```

![각도에서 위치로](../assets/diagram-angle-to-position.png)

*파란 상자의 관절 각도(Joint angle)와 막대 길이(Link length)를 넣습니다. 보라 상자의 cos와 sin이 초록 상자의 두 숫자, 곧 가로 거리(How far across)와 위로 간 거리(How far up)로 바꿉니다.*

[![두 link가 뻗는 모습](../assets/clip.jpg)](../assets/clip.mp4)

*호박색 공은 코드가 계산한 손 위치입니다. 손이 공마다 정확히 닿습니다.*

![닿는 범위의 고리](../assets/fig-reach-ring.png)

*주황 선은 방금 계산한 팔입니다. 파란 점은 손이 닿을 수 있는 모든 곳(places the hand can reach)입니다. 곧게 펴면 0.4 + 0.3 = 0.7 m까지 닿습니다. 끝까지 접어도 0.4 - 0.3 = 0.1 m가 남아서 가운데는 비어 있습니다.*

<details><summary>The math (optional)</summary>

길이가 `L`인 link 하나가 각도 `q`에 있으면 가로는 `L cos q`이고 위는 `L sin q`입니다.

link가 두 개이면 가로는 `L1 cos q1 + L2 cos(q1 + q2)`이고 위는 `L1 sin q1 + L2 sin(q1 + q2)`입니다.

</details>

## 만들기

Python이 처음이라면 지금은 코드를 건너뛰어도 됩니다. 코드를 몰라도 퀴즈를 풀 수 있습니다.

```python
import math

def hand_position(length, angle):   # hand_position(0.4, math.radians(30)) gives about (0.35, 0.2)
    return length * math.cos(angle), length * math.sin(angle)

def two_link_position(length1, length2, angle1, angle2):   # 0.4, 0.3 and 30, 60 degrees (in radians) give about (0.35, 0.5)
    x1, z1 = hand_position(length1, angle1)            # tip of the first link
    x2, z2 = hand_position(length2, angle1 + angle2)   # the second link adds its own turn to the first
    return x1 + x2, z1 + z2
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/04-joints-and-links -q
python3 phases/00-start-here/04-joints-and-links/code/main.py
```

## 실제 도구로 보기

Python의 `math` 모듈에 `cos`와 `sin`이 있습니다. 둘 다 각도를 radian으로 받으므로 먼저 `math.radians`로 바꿉니다.

출처: https://docs.python.org/3/library/math.html (cos와 sin만).

## 결과물

`outputs/skill-hand-position-check.md`는 손 위치를 확인하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 첫 번째 link(0.4 m)만 똑바로 위를 향합니다. 끝은 어디에 있을까요?
2. 어깨는 30도 그대로 두고 팔꿈치를 반대쪽으로 -30도 돌립니다. 손은 어디에 있을까요?
3. 어깨를 0도로 두고 팔꿈치를 끝까지(180도) 접습니다. 손은 어깨에서 얼마나 떨어져 있을까요?

<details><summary>정답</summary>

1. (0, 0.4)입니다. 가로로는 가지 않고 0.4 m가 모두 위로 갑니다.
2. 두 번째 link는 30 - 30 = 0도를 향합니다. 가로로 0.3을 더하고 위로는 더하지 않으므로 (0.65, 0.2)입니다. 확인하려면 `code/main.py` 마지막 줄의 `math.radians(60)`을 `math.radians(-30)`으로 바꿔 실행하고 나중에 되돌리세요. Python은 숫자를 더 길게 보여 줍니다. 0.6464...가 우리가 구한 0.65입니다.
3. 0.4 - 0.3 = 0.1 m입니다. 두 번째 link가 똑바로 되돌아오기 때문입니다.

사이트 미션: 가로로 약 0.2 m, 위로 약 0.46 m입니다. 두 번째 link가 120도를 향해서 뒤로 기웁니다.

</details>
