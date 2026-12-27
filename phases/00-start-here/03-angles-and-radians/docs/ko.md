# 각도와 radian

> 각도의 두 단위인 degree(도)와 radian(라디안)을 서로 바꾸는 법을 배웁니다.

**유형:** 배우기   **선수 지식:** 00/02 숫자로 나타낸 점   **시간:** 약 15분

## 쉽게 말하면

거리를 마일이나 킬로미터로 쓸 수 있듯이 각도도 두 가지 단위로 잴 수 있어요. degree는 한 바퀴를 아주 많은 똑같은 조각으로 나눠요. radian은 원의 가장자리를 따라 걸은 거리가 반지름의 몇 배인지를 봐요.

Python의 sin과 cos는 각도를 radian으로 받아요. 두 계산의 뜻은 다음 레슨에서 봐요. degree를 그대로 넣으면 경고 없이 틀린 답이 나와요.

## 핵심 용어

- **Full turn**: 한 바퀴입니다. 처음 향한 방향으로 돌아올 때까지 도는 것입니다.
- **Angle**: 각도입니다. 처음 방향에서 얼마나 돌았는지를 말합니다.
- **Degree**: 도입니다. 한 바퀴를 똑같은 360조각으로 나눈 한 조각입니다.
- **Radian**: 라디안입니다. 원의 가장자리를 따라 반지름만큼 걸었을 때 돈 각도가 1 radian이고 약 57도입니다. 코드는 이 단위를 씁니다.
- **Wrap**: 가리키는 방향은 그대로 두고 각도를 한 바퀴 안의 값으로 바꾸는 일입니다.

## 문제

로봇 팔꿈치에 달린 센서가 90이라고 알려 줍니다. degree라면 4분의 1바퀴이고 radian이라면 열네 바퀴가 넘습니다. 숫자만 보고는 어느 쪽인지 알 수 없습니다.

## 개념

로봇 팔의 경첩은 모두 각도만큼 돕니다. 그래서 팔을 움직이는 프로그램은 단위를 맞게 써야 합니다.

원의 가장자리 길이는 반지름의 약 6.28배입니다. 2 x pi이고 pi(원주율)는 약 3.14입니다. 그래서 한 바퀴는 6.28 radian입니다.

```text
한 바퀴       360도   6.28 radian
반 바퀴       180도   3.14 radian
4분의 1바퀴    90도   1.57 radian

90 radian: 90 / 6.28 = 약 14.3바퀴
```

![하나의 회전 두 가지 이름](../assets/diagram-two-names.png)

*4분의 1바퀴(A quarter turn)는 90도라고도 하고 1.57 radian이라고도 합니다. 코드에서는 radian을 씁니다(Code uses radians).*

반 바퀴는 180도이고 pi radian입니다. 그래서 180으로 나누고 pi를 곱하면 radian이 됩니다. 거꾸로 하면 degree가 됩니다.

```text
60도를 radian으로:
60 / 180 x 3.14 = 1.05

1.57 radian을 도로:
1.57 / 3.14 x 180 = 90
```

[![팔이 4분의 1바퀴 돎](../assets/clip.jpg)](../assets/clip.mp4)

*경첩이 누워 있는 주황색 막대에서 서 있는 주황색 막대까지 4분의 1바퀴를 돕니다.*

각도는 한 바퀴보다 클 수도 있습니다. 한 바퀴를 더 돌거나 덜 돌아도 팔이 가리키는 방향은 같습니다. 그래서 0도와 360도 사이의 값이 될 때까지 한 바퀴씩 빼거나 더합니다.

```text
450 - 360 = 90도
-90 + 360 = 270도
```

-90도는 반대쪽으로 4분의 1바퀴 돌았다는 뜻입니다.

![큰 각도를 한 바퀴 안으로 바꾸기](../assets/diagram-wrap-angle.png)

*450도에서 한 바퀴를 빼면(Take away full turns) 90도입니다. 450도와 90도는 같은 방향(same direction)을 가리킵니다.*

![변환과 wrap](../assets/fig-conversion-and-wrap.png)

*왼쪽 그래프의 가로축은 degree, 세로축은 radian입니다. 오른쪽은 처음 각도(가로축)를 wrap한 값(세로축)입니다. 한 바퀴가 찰 때마다 0으로 돌아갑니다.*

<details><summary>The math (optional)</summary>

`deg_to_rad(d) = d * pi / 180`이고 `rad_to_deg(r) = r * 180 / pi`입니다.
`wrap_turn(a)`는 `a % (2 * pi)`입니다. 여기서 `%`는 퍼센트가 아니라 온전한 바퀴를 모두 빼고 남은 값을 구하는 기호입니다.

</details>

## 만들기

Python이 처음이라면 지금은 코드를 건너뛰어도 됩니다. 코드를 몰라도 퀴즈를 풀 수 있습니다.

```python
FULL_TURN = 2 * math.pi        # about 6.28
QUARTER_TURN = FULL_TURN / 4   # about 1.57

def deg_to_rad(degrees):   # deg_to_rad(90) gives about 1.57
    return degrees * math.pi / 180

def rad_to_deg(radians):   # rad_to_deg(1.57) gives about 90
    return radians * 180 / math.pi

def wrap_turn(angle):   # takes radians; % keeps what is left after whole turns
    return angle % FULL_TURN
```

`math.cos(90)`은 90을 radian으로 받습니다. 오류는 나지 않고 답만 틀립니다. `math.cos(deg_to_rad(90))`으로 써야 합니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/03-angles-and-radians -q
python3 phases/00-start-here/03-angles-and-radians/code/main.py
```

## 실제 도구로 보기

Python에는 두 변환이 `math.radians`와 `math.degrees`로 이미 들어 있습니다.

## 결과물

`outputs/skill-angle-unit-check.md`는 틀린 각도 단위를 찾아내는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 45도와 270도를 radian으로 바꾸고 위 그래프의 왼쪽에서 맞는지 확인하세요.
2. 720도와 -450도를 한 바퀴 안의 값으로 바꾸세요.
3. 센서가 3.14라고 알려 줍니다. radian이라면 얼마나 돈 것일까요? degree라면 얼마나 돈 것일까요?

<details><summary>정답</summary>

1. 약 0.79와 4.71입니다.
2. 0도와 270도입니다. 코드로 할 때는 먼저 radian으로 바꿉니다. `wrap_turn(deg_to_rad(-450))`은 4.71이고 270도입니다.
3. radian이라면 반 바퀴입니다. degree라면 아주 조금 돈 것입니다. 반 바퀴가 180도이기 때문입니다.

사이트 미션: 약 -0.45와 `6.12e-17`이 나옵니다. 뒤의 것은 Python이 거의 0인 수를 적는 방법입니다. 4분의 1바퀴의 답은 0이 맞습니다.

</details>
