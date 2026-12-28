# 점 돌리기

> 점을 원점 둘레로 각도만큼 돌리는 법을 먼저 보통 식으로, 그다음 작은 숫자 표로 배웁니다.

**유형:** 배우기   **선수 지식:** 00/04 관절과 링크   **시간:** 약 15분

## 쉽게 말하면

펜 한쪽 끝을 손가락 끝으로 누르고 책상 위에서 돌려 보세요. 펜 위의 모든 점은 손가락 끝을 중심으로 원을 따라 움직여요. 손가락 끝과의 거리는 변하지 않아요.

점을 돌리는 것도 똑같아요. 손가락 끝이 origin(원점)이에요. 모든 것이 그 둘레를 도는 기준점이에요. 점은 그 둘레를 각도만큼 돌고 거리는 그대로예요.

## 핵심 용어

- **Origin**: 원점입니다. 위치를 재는 기준인 (0, 0)이고 여기서는 모든 것이 그 둘레를 돕니다.
- **Rotate**: 회전입니다. 점을 원점 둘레로 각도만큼 돌리는 것입니다.
- **Counter-clockwise**: 반시계 방향입니다. 시곗바늘과 반대로 도는 방향입니다. 각도가 양수이면 이쪽으로 돌고 음수이면 반대로 돕니다.
- **Rotation matrix**: 회전 행렬입니다. 각도로 만든 숫자 네 개짜리 표이고 점과 곱하면 점이 돌아갑니다.
- **At sign (`@`)**: 표와 점을 곱하는 기호입니다. 숫자 표를 다루는 Python 도구인 numpy에서 씁니다.

## 문제

드론이 제자리에서 돌아 다른 쪽을 봅니다. 기체 앞쪽의 표식도 같이 돌아야 합니다. 돈 뒤에 표식은 어디에 있습니까?

## 개념

드론이 돌 때도, 팔의 joint가 돌 때도, 카메라가 고개를 돌릴 때도 모두 이 한 동작을 씁니다.

![점 돌리기](../assets/diagram-turn-point.png)

*파란 상자는 돌리기 전의 점(Point)입니다. 보라 상자는 원점 둘레로 4분의 1바퀴 돌리기(Turn a quarter)입니다. 초록 상자는 돌린 뒤의 새 점(New point)이고 똑바로 위에 있습니다.*

이 방법에는 레슨 4에서 본 각도의 cos와 sin만 있으면 됩니다. 두 값을 표로 적습니다.

```text
아무 각도      90도 (cos 0, sin 1)
cos  -sin      0  -1
sin   cos      1   0
```

한 줄이 새 숫자 하나를 만듭니다. 곱한 다음 더하면 됩니다.

```text
(1, 0)을 90도 돌리기
가로: 0 x 1 + -1 x 0 = 0
위:   1 x 1 +  0 x 0 = 1
새 점: (0, 1)

(2, 1)을 90도 돌리기
가로: 0 x 2 + -1 x 1 = -1
위:   1 x 2 +  0 x 1 = 2
새 점: (-1, 2)
```

![표로 쓴 방법](../assets/diagram-turn-table.png)

*파란 상자의 각도(Angle)로 보라 상자의 숫자 네 개짜리 표(Table of four numbers)를 만듭니다. 그 표를 점과 곱하면(Table @ point) 초록 상자의 돌아간 점(Turned point)이 나옵니다.*

원점에서 떨어진 거리는 그대로입니다.

```text
레슨 2처럼 제곱해서 더하기
(2, 1):   4 + 1 = 5
(-1, 2):  1 + 4 = 5
```

![점이 일정한 거리를 두고 원을 따라 도는 모습](../assets/fig-turn-circle.png)

*왼쪽 그래프의 파란 점이 출발점입니다. 주황 점은 같은 점을 점점 더 많이 돌린 자리입니다. 오른쪽의 평평한 선은 원점에서 떨어진 거리(distance from the origin)이고 언제나 1입니다.*

이어서 돌리면 각도가 더해집니다. 20도를 돌리고 55도를 더 돌리면 75도를 한 번 돌린 것과 같습니다.

[![돌아가는 드론](../assets/clip.jpg)](../assets/clip.mp4)

*호박색 공은 드론이 돌아도 늘 기체 앞쪽에 있습니다. 흐린 공은 출발 자리입니다.*

<details><summary>The math (optional)</summary>

점 (`x`, `y`)를 각도 `a`만큼 돌리면 (`x cos a - y sin a`, `x sin a + y cos a`)에 놓입니다.

</details>

## 만들기

Python이 처음이라면 지금은 코드를 건너뛰어도 됩니다. 코드를 몰라도 퀴즈를 풀 수 있습니다.

```python
import math

import numpy as np

def rotate(point, angle):   # rotate((2, 1), math.radians(90)) gives about (-1, 2)
    x, y = point
    c, s = math.cos(angle), math.sin(angle)
    return x * c - y * s, x * s + y * c

def rotation_table(angle):   # 90 degrees (in radians) gives about [[0, -1], [1, 0]]
    c, s = math.cos(angle), math.sin(angle)
    return np.array([[c, -s], [s, c]])

def rotate_with_table(point, angle):   # the same answer as rotate, with the table doing the work
    return tuple(rotation_table(angle) @ np.asarray(point, dtype=float))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/05-turning-a-point -q
python3 phases/00-start-here/05-turning-a-point/code/main.py
```

이 프로그램에는 numpy가 필요합니다. 설치는 레슨 7에서 합니다.

## 실제 도구로 보기

numpy의 `@`가 곱하기와 더하기를 모두 해 주므로 `table @ point` 한 줄이면 됩니다.

출처: https://numpy.org/doc/stable/reference/generated/numpy.matmul.html (`@` 연산자만).

## 결과물

`outputs/skill-rotation-check.md`는 회전을 확인하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 표를 써서 (0, 1)을 90도 돌리세요. 어디에 놓일까요?
2. (2, 1)을 90도씩 네 번 돌리세요. 멈춘 자리를 모두 적어 보세요.
3. -90도에서는 cos가 0이고 sin이 -1입니다. 표를 적고 (1, 0)을 돌려 보세요.

<details><summary>정답</summary>

1. (-1, 0)입니다. 가로는 0 x 0 + -1 x 1 = -1이고 위는 1 x 0 + 0 x 1 = 0입니다.
2. (-1, 2), (-2, -1), (1, -2), (2, 1)입니다. 4분의 1바퀴를 네 번 돌면 한 바퀴라서 처음 자리로 돌아옵니다.
3. 표의 첫 줄은 0, 1이고 둘째 줄은 -1, 0입니다. 점은 똑바로 아래인 (0, -1)에 놓입니다. 각도가 음수이면 시계 방향으로 돕니다.

하나를 확인하려면 `code/main.py`에서 25번째 줄의 `90`과 26, 27번째 줄의 `(1.0, 0.0)`을 바꿔 실행하고 나중에 되돌리세요.

사이트 미션: (-1, 0)입니다. 원점 반대편의 똑바로 옆자리입니다.

</details>
