# URDF 읽기

> 로봇의 설명 파일을 읽는 법과, 각 joint의 offset을 왜 바로 앞 부품에서 재는지 알게 됩니다.

**유형:** 만들기   **선수 지식:** 00/07 Python 환경과 numpy   **시간:** 약 15분

## 쉽게 말하면

작은 로봇 팔의 설명 파일(URDF)에는 팔꿈치가 어깨에서 일정한 거리만큼 앞에 있다고 적혀 있어요. 여기서 앞은 방이 아니라 link를 따라가는 방향이라서 어깨를 돌리면 앞이 옆을 가리켜요.

파일은 joint로 이어진 link(단단한 부품)를 나열해요. 각 joint의 offset은 바로 앞 부품의 방향을 기준으로 재요. 그래서 offset마다 앞에서 일어난 회전을 모두 반영한 다음 더해야 해요.

## 핵심 용어

- **Link**: 링크입니다. 윗팔처럼 단단한 부품 하나를 말합니다.
- **Joint**: 관절입니다. 두 링크가 만나는 곳입니다. 대부분은 돌아가는 경첩이고 고정된 joint는 움직이지 않습니다.
- **URDF**: 로봇을 관절로 이어진 링크로 설명하는 텍스트 파일입니다.
- **Frame**: 좌표계입니다. 어떤 대상에 붙은 x, y, z 방향입니다. 링크의 좌표계는 링크와 함께 돌고 방의 좌표계는 돌지 않습니다.
- **Joint offset (`<origin>`)**: 관절이 앞 부품에서 얼마나 떨어져 있고 얼마나 돌아가 있는지를 그 부품 자신의 방향으로 적은 값입니다.
- **Transform**: 변환입니다. 회전 하나와 이동 하나를 담은 4x4 숫자 표입니다.

## 문제

로봇의 설명 파일에는 부품마다 바로 앞 부품에서 얼마나 떨어져 있는지 적혀 있습니다. 그 거리를 모두 더해 손의 위치를 구했더니 팔이 실제로 있는 위치와 많이 다릅니다.

## 개념

많은 simulator가 이 파일에서 출발합니다. 파일 속 joint 두 개는 이렇게 생겼습니다.

```xml
<joint name="shoulder" type="revolute">              <!-- a joint that turns -->
  <parent link="base"/> <child link="upper"/>        <!-- it joins base to upper arm -->
  <origin xyz="0 0 0.1" rpy="0 0 1.5707963"/>        <!-- 0.1 m up; rpy = roll, pitch, yaw: yaw 90 degrees about z -->
  <axis xyz="0 0 1"/>                                <!-- the line it turns about: z -->
  <limit lower="-3.0" upper="3.0" effort="10" velocity="1"/>  <!-- range, strength, speed -->
</joint>
<joint name="elbow" type="revolute">
  <parent link="upper"/> <child link="fore"/>
  <origin xyz="0.3 0 0" rpy="0 0 0"/>                <!-- 0.3 m ahead, along the upper arm -->
  <axis xyz="0 0 1"/>
  <limit lower="-1.0" upper="1.0" effort="10" velocity="1"/>
</joint>
```

위에서부터 차례로 joint의 이름, 이어 주는 두 link(parent와 child), offset(origin), 도는 축(axis), 움직일 수 있는 범위(limit)입니다.

![링크와 joint로 이어진 URDF 트리](../assets/diagram-urdf-tree.png)

*상자는 link이고 via 뒤의 이름은 그 link를 붙들고 있는 joint입니다. base(root)는 맨 처음 link입니다. 초록 상자가 손(hand)이고 회색 카메라(camera)는 옆으로 뻗은 가지입니다. base를 뺀 모든 link에는 부모, 곧 바로 앞 link가 하나씩 있습니다.*

세 번째 joint인 wrist는 손을 팔꿈치에서 0.2 m 앞에 놓습니다. 이제 base에서 손까지 걸어가 봅시다.

```text
             파일에 적힌 값   방에서 본 값
shoulder     (0, 0, 0.1)     (0, 0, 0.1)
여기부터 뒤는 모두 90도 돌아감:
elbow        (0.3, 0, 0)     (0, 0.3, 0)
wrist        (0.2, 0, 0)     (0, 0.2, 0)
모두 더하면 손의 위치:       (0, 0.5, 0.1)
```

레슨 5에서처럼 4분의 1바퀴는 (0.3, 0)을 (0, 0.3)으로 보냅니다. 이 회전을 빼먹으면 다른 곳이 나옵니다.

```text
(0, 0, 0.1) + (0.3, 0, 0) + (0.2, 0, 0)
= (0.5, 0, 0.1)
빗나간 거리: x로 0.5 m, y로 0.5 m
0.25 + 0.25 = 0.5, 제곱근은 0.71 m
```

![elbow offset을 어느 frame으로 읽느냐에 따라 달라지는 위치](../assets/diagram-origin-frame.png)

*노란 상자는 파일에 적힌 팔꿈치 offset(Elbow offset)입니다. 초록 상자는 윗팔 자신의 방향(Parent frame)으로 읽은 것이고 맞습니다(correct). 빨간 상자는 방의 방향(World frame)으로 읽은 것이고 틀립니다.*

[![offset을 두 가지 방식으로 읽는 두 팔](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록은 어깨와 함께 돕니다. 파랑은 offset을 방의 방향으로 더해서 그 자리에 머뭅니다. 빨간 선이 빗나간 거리입니다.*

![어깨를 90도 돌렸을 때 위에서 본 hand 위치 차이](../assets/fig-origin-frames.png)

*위에서 본(top view) 그림입니다. 파랑이 맞는 팔(correct)이고 주황이 틀린 팔(naive)입니다. 위 영상에서는 파랑이 틀린 쪽입니다.*

joint는 로봇이 움직일 때 스스로 돌기도 합니다. 이때는 offset을 먼저 적용하고 그다음에 joint 자신의 각도만큼 `<axis>`에 적힌 축 둘레로 돌립니다. 돌아가는 joint에 `<axis>`가 없으면 우리 프로그램은 추측하지 않고 멈춥니다.

<details><summary>The math (optional)</summary>

`rpy`는 회전 세 개입니다. x축 둘레의 roll, y축 둘레의 pitch, z축 둘레의 yaw입니다.
joint마다 transform이 하나씩 나오고 base에서 손까지 차례로 곱하면 앞의 회전이 모두 뒤로 전해집니다.

</details>

## 만들기

`parse_urdf`는 파일을 읽고 `chain`은 base에서 손까지의 joint를 차례로 늘어놓습니다. 아래 함수들이 위치를 구합니다.

```python
def _vec(e, key):   # reads the text "0.3 0 0" as the numbers [0.3, 0, 0]
    return np.array([float(v) for v in (e.get(key) if e is not None and e.get(key) else "0 0 0").split()])

def naive_position(ch):   # the wrong way: just adds the offsets, gives [0.5, 0, 0.1] for the hand
    return sum(j["xyz"] for j in ch)

def link_positions(ch, q):   # the right way: with both joints at 0 the hand is at [0, 0.5, 0.1]
    T, pos = np.eye(4), {ch[0]["parent"]: np.zeros(3)}   # T holds all the turns and shifts so far
    for j in ch:
        r, p, y = j["rpy"]
        To = np.eye(4)
        To[:3, :3] = _rot(np.array([0, 0, 1.0]), y) @ _rot(np.array([0, 1.0, 0]), p) @ _rot(np.array([1.0, 0, 0]), r)
        To[:3, 3] = j["xyz"]                       # first the offset and turn written in the file
        if j["type"] == "revolute":
            check_limit(j, q[j["name"]])
            To[:3, :3] = To[:3, :3] @ _rot(j["axis"], q[j["name"]])   # then the joint's own angle
        T = T @ To                                 # carry the turn on to the next part
        pos[j["child"]] = T[:3, 3].copy()
    return pos
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/09-reading-a-urdf -q
```

## 실제 도구로 보기

ROS 2(레슨 10)에는 `link_positions`와 같은 일을 하는 `robot_state_publisher`가 있습니다.

출처: https://wiki.ros.org/urdf/XML/joint, https://github.com/ros/robot_state_publisher

## 결과물

`outputs/skill-urdf-reading-check.md`는 URDF 위치가 이상할 때 보는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. shoulder joint가 스스로 90도를 더 돕니다. 손은 어디에 있을까요?
2. 카메라의 offset은 윗팔에서 (0, 0, 0.05)입니다. 카메라는 어디에 있을까요?
3. `code/main.py`에서 wrist의 `xyz="0.2 0 0"`을 `xyz="0 0.2 0"`으로 바꾸세요. 이제 손은 어디에 있을까요?

<details><summary>정답</summary>

1. 모두 180도를 돌아서 offset이 x의 반대쪽을 향합니다. 손은 (-0.5, 0, 0.1)입니다.
2. (0, 0, 0.15)입니다. z축 둘레로 돌려도 위쪽은 그대로이므로 0.1과 0.05를 더하면 됩니다.
3. 4분의 1바퀴는 (0, 0.2)를 (-0.2, 0)으로 보내므로 손은 (-0.2, 0.3, 0.1)입니다. 확인하려면 사이트 미션의 명령을 실행하고 나중에 숫자를 되돌리세요.

사이트 미션: 두 번째인 (0, 0.5, 0.1)이 맞습니다. 첫 번째는 어깨의 회전을 빼먹었습니다.

</details>
