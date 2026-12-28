# Frame과 Transform 트리

> 위치가 어느 부품의 시점에서 잰 것인지 헷갈리지 않게 해 주는 이름 짓기 습관을 알게 됩니다.

**유형:** 만들기   **선수 지식:** 01/01 회전과 SE(3)   **시간:** 약 15분

## 쉽게 말하면

마스트에 달린 카메라는 컵의 위치를 카메라 자신의 시점에서 알려 주지만 팔에는 자기 base에서 잰 위치가 필요해요.

각 부품의 자리는 그 부품이 매달린 부품을 기준으로 저장돼요. 이 자리들을 한 부품에서 다른 부품까지 사슬을 따라 곱하면 한 부품의 시점에서 잰 위치를 다른 부품의 시점으로 바꿀 수 있어요.

## 핵심 용어

- **Frame**: 좌표계입니다. 카메라나 base 같은 부품에 붙은 x, y, z 방향의 묶음입니다.
- **Transform**: 변환입니다. 위치를 한 좌표계의 시점에서 다른 좌표계의 시점으로 바꿔 주는 숫자들입니다.
- **Transform tree**: 변환 트리입니다. 좌표계마다 부모가 하나씩만 있는 지도입니다.
- **Transform name (`T_to_from`)**: 변환의 이름입니다. 앞에는 도착하는 좌표계를 적고 뒤에는 출발하는 좌표계를 적습니다.
- **Shared parent**: 공통 부모입니다. 트리에서 두 좌표계의 위쪽 길이 처음 만나는 곳입니다.
- **tf2**: 변환 트리를 저장하는 ROS 2 라이브러리입니다.

## 문제

팔은 자기 base에서 잰 컵의 위치가 필요합니다. 누군가 transform을 잘못된 순서로 곱하거나 엉뚱한 transform을 반대 방향으로 쓰면(inverse) 그럴듯해 보이지만 잘못된 위치가 나옵니다.

## 개념

로봇의 부품은 저마다 자기 자리에서 세상을 보므로 모든 측정값을 바꿔 주어야 합니다. 카메라는 (0.5, 0, 0.4)에 있고 반 바퀴 돌아서 있습니다. 카메라에는 컵이 (0.2, 0, 0.5)에 보입니다.

```text
T_base_cam: 반 바퀴 돌린 다음 옮기기
반 바퀴 돌리면 x와 y의 부호가 바뀜:
(0.2, 0, 0.5) → (-0.2, 0, 0.5)
(0.5, 0, 0.4)를 더함: (0.3, 0, 0.9)
이것이 base에서 본 컵

손은 (0.3, 0, 0.7)에 있고 돌지 않음
0.3 - 0.3 = 0,  0.9 - 0.7 = 0.2
손에서 본 컵: (0, 0, 0.2)
```

[![같은 컵을 카메라와 base와 손에서 잰 모습](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*컵 하나를 가리키는 화살표가 셋입니다. 카메라에서 본 것(파랑), base에서 본 것(초록), 손에서 본 것(짧은 호박색)입니다.*

모든 transform에 양 끝의 이름을 붙입니다. 곱할 때 안쪽 이름이 서로 같아야 하고 같은 이름은 지워집니다.

```text
T_base_cam @ T_cam_cup = T_base_cup   맞음
T_cam_cup @ T_base_cam    cup, base   틀림
```

![잘못된 곱의 비용](../assets/fig-wrong-order-error.png)

*카메라가 돌아 있는 각도(가로축, camera yaw)에 따라 컵 위치가 얼마나 틀리는지(세로축, error)입니다. 주황은 순서를 바꾼 것(factors swapped)이고 파랑은 transform 하나를 실수로 뒤집은 것(inverse used by mistake)입니다.*

![frame마다 부모가 하나인 트리](../assets/diagram-tf-tree.png)

*화살표 하나가 transform 하나입니다. 카메라(cam)와 손(tool)은 보라 상자이고 둘 다 파란 상자인 base(팔의 밑동, arm foot)에 달려 있습니다. world는 방 전체입니다.*

부모가 하나씩이면 꼭대기로 가는 길도 하나뿐입니다. 부모가 둘이면 답이 두 개가 되므로 코드가 두 번째 부모를 거부합니다.

![조회는 공통 부모까지 올라갑니다](../assets/diagram-tf-lookup.png)

*양쪽에서 올라가(파랑, Climb) 공통 부모에서 만나고(노랑, Meet at base) 하나로 합칩니다(초록).*

공통 부모가 없으면 답도 없으므로 코드는 오류를 내고 멈춥니다.

<details><summary>The math (optional)</summary>

`T_a_b @ T_b_c = T_a_c`이고 `T_a_b`의 inverse는 `T_b_a`입니다. 그래서 `T_tool_cup = inv(T_base_tool) @ T_base_cup`입니다.
위의 카메라에서 곱의 순서를 바꾸면 컵이 (0.7, 0, 0.9)에 나오고 0.4 m 어긋납니다.

</details>

## 만들기

`TFTree`라는 class에 있는 함수 두 개입니다.

```python
def _to_ancestor(self, frame, ancestor):   # multiplies the transforms while climbing: cup, cam, base
    T = np.eye(4)
    while frame != ancestor:
        T, frame = self.T[frame] @ T, self.parent[frame]
    return T

def lookup(self, to, frm):   # lookup("tool", "cup") gives T_tool_cup: the cup as the hand sees it
    up_to, up_from = self._up(to), self._up(frm)
    common = next((f for f in up_from if f in up_to), None)   # the shared parent
    if common is None:
        raise ValueError(f"{to} and {frm} are in different trees")
    return invert_T(self._to_ancestor(to, common)) @ self._to_ancestor(frm, common)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/04-frames-and-transform-trees -q
python3 phases/01-math-foundations/04-frames-and-transform-trees/code/main.py
```

## 실제 도구로 보기

ROS 2의 `tf2`도 같은 트리를 저장합니다. `lookup_transform`도 답을 얻고 싶은 frame을 먼저 받습니다.

출처: 이 시그니처는 로컬 ROS 2 Jazzy 설치의 `tf2_ros/buffer.py`에서 확인했습니다.

## 결과물

`outputs/skill-frame-naming-review.md`는 transform 곱과 frame 이름을 확인하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. T_base_tool @ T_tool_finger는 무엇이 될까요? T_base_cam @ T_tool_cup은 올바른 곱일까요?
2. 손이 (0.3, 0, 0.6)으로 내려갔습니다. 손에서 보면 컵은 어디에 있을까요?
3. `code/main.py` 맨 끝에 `    t.add("cam", "tool", np.eye(4))` 줄을 넣으세요. 어떻게 될까요?

<details><summary>정답</summary>

1. T_base_finger입니다. 두 번째는 cam과 tool이 서로 달라서 올바른 곱이 아닙니다.
2. 0.9 - 0.6 = 0.3이므로 (0, 0, 0.3)입니다.
3. "cam already has a parent"(cam에는 이미 부모가 있다)라는 오류로 멈춥니다. 나중에 그 줄을 지우세요.

사이트 미션: [0.339 -0.1 -0.419]이고 예전 숫자의 부호만 바꾼 값이 아닙니다. 손과 카메라가 서로 다른 쪽을 보고 있어서 같은 간격도 frame마다 다른 숫자가 됩니다.

</details>
