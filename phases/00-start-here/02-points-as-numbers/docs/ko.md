# 숫자로 나타낸 점

> 위치를 원점에서 센 숫자로 나타내는 법과 두 위치 사이의 거리를 구하는 법을 배웁니다.

**유형:** 배우기   **선수 지식:** 00/01 로봇이란 무엇인가   **시간:** 약 15분

## 쉽게 말하면

친구에게 보물이 묻힌 곳을 알려 준다고 해 보세요. 울타리 구석에서 이만큼 옆으로 가고 다시 이만큼 위로 가라고 말하면 돼요. 숫자 두 개면 충분해요.

로봇도 똑같이 해서 모든 위치를 숫자 한 쌍으로 나타내요. 다른 구석에서 세면 숫자는 바뀌지만 두 위치 사이의 간격은 그대로예요.

## 핵심 용어

- **Point**: 점입니다. 위치 하나를 (2, 1.5) 같은 숫자 한 쌍으로 적습니다. 3D에서는 숫자 세 개입니다.
- **Origin**: 원점입니다. 숫자를 세기 시작하는 구석이고 (0, 0)으로 적습니다.
- **Coordinates**: 좌표입니다. 점이 가로로 얼마, 세로로 얼마인지 나타내는 숫자입니다.
- **Distance**: 거리입니다. 두 점을 잇는 직선의 길이입니다.
- **Hypotenuse**: 빗변입니다. 직각삼각형에서 비스듬한 가장 긴 변입니다.

## 문제

바퀴 달린 작은 로봇 차(rover)가 바닥에 표시한 세 점 A, B, C를 차례로 찾아갑니다. 모두 얼마나 달릴까요? A에서 C로 곧장 가면 더 짧을까요?

## 개념

로봇은 숫자로 적힌 위치에만 찾아갈 수 있습니다.

![점은 숫자 두 개](../assets/diagram-point-from-origin.png)

*원점(origin)에서 시작해 가로(across)로 2 m, 세로(up)로 1.5 m를 셉니다. 그 점이 (2, 1.5)입니다.*

두 점의 가로 간격과 세로 간격, 그리고 두 점을 잇는 직선은 직각삼각형을 만듭니다. 이 직선이 빗변입니다. 빗변의 길이는 두 간격을 각각 제곱해서 더하고 제곱근을 구하면 나옵니다.

```text
A (0, 0)에서 C (2, 1.5)까지

가로 간격: 2 - 0   = 2
세로 간격: 1.5 - 0 = 1.5

2 x 2     = 4
1.5 x 1.5 = 2.25
4 + 2.25  = 6.25
6.25의 제곱근 = 2.5
(2.5 x 2.5 = 6.25이므로)

거리: 2.5 m

간격이 3과 4라면:
9 + 16 = 25, 제곱근은 5
```

![거리 구하는 순서](../assets/diagram-distance-recipe.png)

*위 계산을 그림으로 나타냈습니다. 빼서(subtract) 두 간격(gap)을 구하고 대각선(Diagonal)의 길이를 구합니다. `math.hypot`은 제곱, 더하기, 제곱근을 한 번에 하는 Python 기능입니다. 2.5 m는 A에서 C까지의 거리입니다.*

rover는 중간에 B (2, 0)에 들릅니다.

```text
A에서 B: 2 m
B에서 C: 1.5 m
B를 거치는 길: 2 + 1.5 = 3.5 m
곧장 가는 길:  2.5 m
```

[![rover가 세 곳을 방문](../assets/clip.jpg)](../assets/clip.mp4)

*rover가 A에서 B로, B에서 C로 달립니다.*

이번에는 B를 원점으로 삼아 봅시다. 모든 점에서 B의 숫자를 뺍니다.

```text
A: (0 - 2, 0 - 0)   = (-2, 0)
C: (2 - 2, 1.5 - 0) = (0, 1.5)
```

-2는 왼쪽으로 2 m라는 뜻입니다. 두 간격은 여전히 2와 1.5이므로 거리도 그대로 2.5 m입니다.

![경로와 원점](../assets/fig-route-and-origin.png)

*왼쪽 그래프에서 파란 선은 B를 거치는 길이고 주황 점선은 A에서 C로 곧장 가는 길입니다. 오른쪽 막대는 원점을 방 구석, B, C로 바꿔도 거리가 똑같다는 것을 보여 줍니다.*

<details><summary>The math (optional)</summary>

두 간격이 `dx`와 `dy`이면 거리는 `sqrt(dx² + dy²)`입니다. `sqrt`는 제곱근입니다.
3D에서는 제곱을 하나 더 더합니다. (0, 0, 0)에서 (1, 2, 2)까지는 `sqrt(1 + 4 + 4)` = 3입니다.

</details>

## 만들기

Python이 처음이라면 지금은 코드를 건너뛰어도 됩니다. 코드를 몰라도 퀴즈를 풀 수 있습니다. `#` 뒤에는 무엇을 넣으면 무엇이 나오는지 적었습니다.

```python
def shift(point, move):   # shift((2, 1), (3, -1)) gives (5, 0)
    return tuple(c + d for c, d in zip(point, move))

def measured_from(point, origin):   # measured_from((0, 0), (2, 0)) gives (-2, 0)
    return tuple(c - o for c, o in zip(point, origin))

def distance(p, q):   # distance((0, 0), (3, 4)) gives 5.0
    return math.hypot(*(b - a for a, b in zip(p, q)))

def path_length(points):   # add up the distance of every leg
    return sum(distance(a, b) for a, b in zip(points, points[1:]))

def lerp(p, q, t):   # a point between p and q: t=0 is p, t=1 is q, t=0.5 is halfway
    return tuple(a + (b - a) * t for a, b in zip(p, q))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/02-points-as-numbers -q
python3 phases/00-start-here/02-points-as-numbers/code/main.py
```

## 실제 도구로 보기

Python에 들어 있는 `math.dist(p, q)`도 우리가 만든 `distance`와 같은 거리를 돌려줍니다.

## 결과물

`outputs/skill-point-and-distance-check.md`는 위치와 거리를 다룰 때 보는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. rover가 C에서 D (0, 1.5)까지 더 갑니다. 처음부터 모두 몇 m를 달릴까요?
2. C를 원점으로 삼으면 A와 B는 각각 어떤 숫자가 될까요? 둘 사이의 거리는 얼마일까요?
3. A와 C의 한가운데 점은 어디일까요?

<details><summary>정답</summary>

1. C에서 D까지 2 m이므로 3.5 + 2 = 5.5 m입니다. 코드에서는 `path_length`가 구합니다.
2. A는 (-2, -1.5), B는 (0, -1.5)입니다. 간격이 2와 0이므로 거리는 그대로 2 m입니다. 코드에서는 `measured_from`이 구합니다.
3. (1, 0.75)입니다. C의 두 숫자를 각각 절반으로 나눈 값입니다. 코드에서는 `lerp`가 구합니다.

사이트 미션: 꺾이는 길은 3 + 4 = 7 m이고 곧장 가면 5 m이므로 2 m 짧습니다.

</details>
