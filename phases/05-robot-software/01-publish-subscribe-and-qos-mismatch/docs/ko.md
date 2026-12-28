# Publish-Subscribe와 QoS 불일치

> 두 ROS 프로그램이 둘 다 잘 돌아가는데도 메시지를 전혀 주고받지 못하는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 00/10 한 페이지로 보는 ROS 2   **시간:** 약 15분

## 쉽게 말하면

로버가 메시지로 자기 위치를 로봇 팔에 알려 줘요. 연결하기 전에 양쪽은 각자 전달 약속을 밝혀요. 이 약속을 QoS(quality of service)라고 불러요.

로버는 보내 보겠다고만 약속하는데 팔은 반드시 전달되는 방식만 받겠다고 해요. 그러면 둘은 연결되지 않고 아무도 불평하지 않으며 팔은 가만히 있어요.

## 핵심 용어

- **Node**: 로봇 소프트웨어 틀인 ROS 2에서 실행 중인 프로그램입니다.
- **Topic**: node들이 메시지를 보내고 받는 이름 붙은 통로입니다.
- **Publisher / Subscriber**: topic에서 보내는 쪽과 듣는 쪽입니다.
- **QoS**: quality of service로 연결하기 전에 양쪽이 밝히는 전달 약속입니다.
- **Callback**: 메시지가 도착할 때마다 그것을 처리하는 함수입니다.
- **Queue depth**: 읽지 않은 메시지가 몇 개까지 기다릴 수 있는지입니다. 넘으면 가장 오래된 것을 버립니다.

## 문제

로버는 자기 위치를 보내고 팔은 듣고 있지만 팔이 전혀 움직이지 않습니다. 두 프로그램은 모두 계속 실행 중입니다. 원인은 둘이 서로 다른 전달 보장을 요구해서 ROS가 둘을 연결하지 않은 것입니다.

## 개념

best effort는 메시지를 한 번만 보냅니다. reliable은 사라진 메시지를 다시 보냅니다. best effort를 1, reliable을 2라고 하겠습니다.

```text
제공 >= 요구 이면 연결됨

로버가 1을 제공, 팔이 2를 요구:  안 됨
로버가 2를 제공, 팔이 1을 요구:  됨
로버가 2를 제공, 팔이 2를 요구:  됨
```

첫 번째 쌍에서는 메시지 20개가 나가고 0개가 도착합니다. 오류도 나오지 않아서 센서가 고장 난 것처럼 보입니다.

![요구와 제공](../assets/diagram-qos-match.png)

*파랑은 로버의 제공(Rover offers best effort)이고 노랑은 팔의 요구(Arm asks for reliable)입니다. 보라는 더 많이 요구했는지(Asked for more?) 묻습니다. 빨강은 연결도 오류도 없다는 것(No match, no error)입니다.*

지난 메시지도 같은 규칙을 따릅니다. 지난 메시지를 요구하는(`transient local`) 팔은 그것을 보관하지 않는(`volatile`) 로버와 연결되지 않습니다.

연결된 쌍도 queue가 짧으면 메시지를 잃습니다. 8개가 한꺼번에 오고 팔은 tick(프로그램의 한 걸음)마다 1개를 처리합니다.

```text
자리 1개:  8 - 1 = 7개 버림
자리 3개:  8 - 3 = 5개 버림
자리 8개:  8 - 8 = 0개 버림
```

![깊이가 있는 queue](../assets/diagram-qos-queue.png)

*파랑은 한꺼번에 보낸 메시지 8개입니다. 노랑은 최신 N개를 지키는 queue(Queue keeps the newest N)이고 초록은 tick마다 1개를 처리하는 팔입니다. 빨강은 가득 찼을 때 버리는 가장 오래된 메시지(Oldest dropped when full)입니다.*

[![메시지 8개와 팔 두 개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 공은 기다리는 메시지이고 빨간 공은 버린 메시지입니다. 파란 쪽 queue는 자리가 1개이고 초록 쪽은 8개입니다. 그래서 초록 팔은 모든 메시지를 따라 움직입니다.*

![전달과 손실](../assets/fig-qos-delivery.png)

*왼쪽 막대는 전달된 비율(messages delivered)입니다. pub은 보내는 쪽, sub은 듣는 쪽입니다. 맨 오른쪽 쌍은 0%입니다. 79%인 쌍은 메시지가 사라지는 통신에서 best effort를 씁니다. 오른쪽은 버린 비율(messages dropped)입니다. 자리가 8개이면 한꺼번에 온 8개(burst, 파랑)는 모두 지키지만 계속 넘치는 경우(주황)는 막지 못합니다.*

<details><summary>The math (optional)</summary>

깊이가 `d`인 queue에 `n`개가 한꺼번에 오면 `n - d`개를 버립니다. tick마다 2개가 오고 1개를 처리하면 queue는 가득 찰 때까지 1개씩 늘어납니다. 그 뒤에는 깊이와 상관없이 tick마다 1개를 버립니다.

</details>

## 만들기

```python
@dataclass(frozen=True)
class Qos:
    reliability: str = "reliable"
    durability: str = "volatile"          # keeps no old messages. "transient_local" keeps them
    depth: int = 10                       # how many unread messages may wait

# compatible(Qos("best_effort"), Qos("reliable")) -> (False, "reliability: ...")
# compatible(Qos("reliable"), Qos("best_effort")) -> (True, "ok")
def compatible(pub: Qos, sub: Qos) -> tuple[bool, str]:
    if pub.reliability == "best_effort" and sub.reliability == "reliable":
        return False, "reliability: publisher offers best_effort, subscriber requests reliable"
    if pub.durability == "volatile" and sub.durability == "transient_local":
        return False, "durability: publisher offers volatile, subscriber requests transient_local"
    return True, "ok"

# depth 3, push 1 2 3 4 5 -> items [3, 4, 5], dropped 2
class Queue:
    def __init__(self, depth: int):
        self.depth, self.items, self.dropped = depth, [], 0

    def push(self, msg):
        self.items.append(msg)
        if len(self.items) > self.depth:
            self.items.pop(0)             # the oldest one goes
            self.dropped += 1
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/01-publish-subscribe-and-qos-mismatch -q
python3 phases/05-robot-software/01-publish-subscribe-and-qos-mismatch/code/main.py
```

## 실제 도구로 보기

`compatible()`을 아래 문서의 호환성 표와 비교해 보세요.

출처: ROS 2 Jazzy, "Quality of Service settings" (https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html), 2026년 11월 9일 확인.

## 결과물

`outputs/skill-qos-mismatch-check.md`는 조용한 topic을 profile, 호환성, queue 순서로 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 자리가 5개인 queue에 메시지 12개가 한꺼번에 옵니다. 몇 개를 버릴까요?
2. 자리는 3개입니다. tick마다 메시지 2개가 온 다음 1개를 처리합니다. 몇 번째 tick에서 처음으로 버릴까요?
3. `code/main.py`에서 `Qos(depth=1)`을 `Qos(depth=8)`로 바꾸세요. `delivered`와 `dropped`는 얼마가 될까요?

<details><summary>정답</summary>

1. 12 - 5 = 7개이고 가장 오래된 것들입니다.
2. 3번째입니다. tick 1 뒤에는 1개, tick 2 뒤에는 2개가 남습니다. tick 3에서는 자리 3개에 4개가 됩니다.
3. `delivered`는 1에서 8로, `dropped`는 7에서 0으로 바뀝니다.

사이트 미션: `connected`가 True가 되고 20개가 모두 전달됩니다. 로버의 제공은 그대로 best effort이지만 팔이 더 많이 요구하지 않습니다.

</details>
