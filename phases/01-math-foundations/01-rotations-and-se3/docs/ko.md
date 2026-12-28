# 회전과 SE(3)

> 물체가 어디에 있고 어느 쪽을 보는지 나타내는 법과, 회전 두 개의 순서가 왜 중요한지 알게 됩니다.

**유형:** 만들기   **선수 지식:** 00/05, 00/07   **시간:** 약 15분

## 쉽게 말하면

드론의 코가 문을 향하게 들어 보세요. 문까지 이은 선을 축으로 직각만큼 굴린 다음 수직선을 축으로 직각만큼 돌리면 코가 왼쪽을 향해요. 먼저 돌리고 같은 선을 축으로 굴리면 코가 천장으로 올라가요.

pose는 어느 쪽을 보는지와 어디에 있는지를 합친 것이에요. pose를 순서대로 합치면 방향과 위치를 함께 따라갈 수 있어요. 이때 순서가 중요해요.

## 핵심 용어

- **Rotation matrix**: 회전 행렬입니다. 점을 늘이지 않고 돌리는 숫자 표이고 3D에서는 3행 3열입니다.
- **Pose**: 물체가 어느 쪽을 보는지와 어디에 있는지를 합친 것입니다.
- **Transform (`T`)**: 변환입니다. 회전 하나와 이동 하나를 담은 4x4 표이고 이 표에 pose를 담을 수 있습니다.
- **Frame**: 좌표계입니다. 카메라나 팔의 base 같은 대상에 붙은 x, y, z축입니다.
- **Inverse**: 역변환입니다. 다른 변환을 되돌리는 변환입니다.
- **Drift**: 반올림된 숫자를 여러 번 곱하면서 천천히 쌓이는 오차입니다.

## 문제

마스트에 달린 카메라가 컵을 보고 팔은 자기 base에서 잰 컵의 위치가 필요합니다. 카메라의 pose와 컵의 pose를 잘못된 순서로 합치면 팔은 거기 없는 점으로 손을 뻗습니다.

## 개념

로봇은 각 부품이 어디에 있고 어느 쪽을 보는지 알아야 합니다. 아래 표는 z축 둘레로 4분의 1바퀴 돌린 다음 (1, 2, 0)만큼 옮깁니다.

```text
회전        이동
0  -1  0    1
1   0  0    2
0   0  1    0
0   0  0    1   (마지막 줄은 늘 같음)

점 (1, 0, 0)을 넣으면
x: 0 x 1 + -1 x 0 + 0 x 0 + 1 = 1
y: 1 x 1 +  0 x 0 + 0 x 0 + 2 = 3
z: 0 x 1 +  0 x 0 + 1 x 0 + 0 = 0
(1, 3, 0)에 놓임
```

![transform과 inverse](../assets/diagram-transform-chain.png)

*파란 상자는 카메라가 본 컵(Cup seen by camera)입니다. 보라 상자가 돌린 다음 옮깁니다(turn, then shift). 초록 상자는 같은 컵을 base가 본 것(Cup seen by base)입니다. inverse를 쓰면 거꾸로 돌아갑니다(inverse goes back).*

이번에는 순서를 바꿔 봅시다. pose를 되돌릴 때는 이동을 먼저 되돌리고 그다음에 회전을 되돌립니다.

```text
돌린 다음 옮기기
(1, 0, 0) → (0, 1, 0) → (1, 3, 0)

옮긴 다음 돌리기
(1, 0, 0) → (2, 2, 0) → (-2, 2, 0)

되돌리기: 이동부터, 그다음 회전
(1, 3, 0) → (0, 1, 0) → (1, 0, 0)
```

[![반대 순서의 드론 두 대](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록 드론은 돌고 나서 움직여 회색 목표에 닿습니다. 파란 드론은 먼저 움직이므로 회전할 때 출발점 둘레로 크게 휘돌아 갑니다.*

![회전 순서 두 가지](../assets/diagram-rotation-order.png)

*맨 앞에서 본 드론입니다. 출발(파랑, Nose at door)과 회전 두 개(보라)는 같지만 코가 왼쪽(초록, Nose left)이나 위(빨강, Nose up)를 향하며 끝납니다. Roll x는 x축 둘레로 굴리기, spin z는 z축 둘레로 돌리기입니다.*

진짜 회전이라면 표의 열마다 길이가 1이고 열끼리 직각을 이룹니다. 거울처럼 뒤집는 표도 그렇습니다. 그래서 determinant(행렬식)라는 숫자를 하나 더 봅니다. 회전이면 +1이고 거울이면 -1입니다.

반올림 때문에 이 성질이 조금씩 망가지므로 프로그램은 가끔 표를 바로잡습니다.

![drift와 보정 효과](../assets/fig-rotation-drift.png)

*가로축은 회전을 곱한 횟수이고 세로축은 오차(drift)입니다. 바로잡지 않으면(주황, no repair) 오차가 계속 커지고 100번마다 바로잡으면(파랑) 아주 작게 유지됩니다.*

<details><summary>The math (optional)</summary>

pose는 점을 `R`로 돌린 다음 `p`만큼 옮깁니다. 식으로는 `R x + p`입니다. inverse는 `[R^T, -R^T p]`이고 `R^T`는 `R`의 행과 열을 맞바꾼 표입니다.
`A @ B`에서는 오른쪽 것이 먼저 작용합니다. 이런 pose 전체를 SE(3)라고 부릅니다.

</details>

## 만들기

같은 파일의 `is_rotation`과 `reorthonormalize`는 회전을 검사하고 바로잡습니다.

```python
def make_T(R: np.ndarray, p) -> np.ndarray:   # puts a turn R and a shift p into one 4x4 table
    T = np.eye(4)
    T[:3, :3] = R
    T[:3, 3] = p
    return T

def transform_point(T: np.ndarray, point) -> np.ndarray:   # turn first, then shift: [1, 0, 0] gives [1, 3, 0] with the pose above
    return T[:3, :3] @ np.asarray(point, dtype=float) + T[:3, 3]

def invert_T(T: np.ndarray) -> np.ndarray:   # the pose that undoes T: [1, 3, 0] gives [1, 0, 0] back
    R, p = T[:3, :3], T[:3, 3]
    return make_T(R.T, -R.T @ p)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/01-rotations-and-se3 -q
python3 phases/01-math-foundations/01-rotations-and-se3/code/main.py
```

## 실제 도구로 보기

SciPy는 Python 도구이고 `Rotation`이 회전 부분을 해 줍니다.

출처: Craig, *Introduction to Robotics*, 3판, 2장.

## 결과물

`outputs/skill-transform-sanity.md`는 pose 버그가 하드웨어에 닿기 전에 잡는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. (0, 1, 0)을 위의 표에 넣어 보세요. 그다음 옮기기를 먼저 하고 돌리기를 나중에 해 보세요.
2. 점 (1, 4, 0)에서 pose를 되돌려 보세요.
3. 어떤 표의 열이 (1.01, 0, 0), (0, 1.01, 0), (0, 0, 1.01)입니다. 진짜 회전일까요?

<details><summary>정답</summary>

1. 돌리면 (-1, 0, 0)이고 옮기면 (0, 2, 0)입니다. 순서를 바꾸면 (1, 3, 0)이 된 다음 (-3, 1, 0)이 됩니다.
2. 이동을 되돌리면 (0, 2, 0)이고 회전을 되돌리면 (2, 0, 0)입니다.
3. 아닙니다. 열의 길이가 1.01이라서 모든 점을 1%씩 늘입니다.

사이트 미션: (0, 2, 0)입니다. 반 바퀴를 돌리면 (1, 0, 0)이 (-1, 0, 0)이 되고 거기에 (1, 2, 0)을 더합니다.

</details>
