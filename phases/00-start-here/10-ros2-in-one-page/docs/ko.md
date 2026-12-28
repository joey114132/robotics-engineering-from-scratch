# ROS 2 한 장 요약

> 로봇 프로그램이 서로 데이터를 주고받는 방법과 대기열을 길게 하면 로봇이 왜 늦게 반응하는지 알게 됩니다.

**유형:** 배우기   **선수 지식:** 00/07 Python 환경과 numpy   **시간:** 약 15분

## 쉽게 말하면

카메라는 미끄러지는 컵을 따라가며 보고를 보내요. 그런데 팔의 프로그램이 읽는 것보다 보고가 더 빨리 와요. 읽지 못한 보고는 queue(대기열)에서 기다리고 프로그램은 가장 오래된 보고부터 가져가요.

queue가 가득 차면 새 보고가 올 때마다 가장 오래된 보고가 밀려나요. queue가 길면 가장 오래된 보고가 반 초나 지난 것일 수 있어요. 보고를 하나만 담는 queue는 언제나 가장 새 보고를 줘요.

## 핵심 용어

- **ROS 2**: 로봇을 작은 프로그램 여러 개로 나눠 서로 메시지를 주고받게 하는 로봇 소프트웨어입니다.
- **Node**: 노드입니다. ROS 2 시스템에서 돌아가는 프로그램 하나입니다.
- **Topic**: 토픽입니다. 이름이 붙은 메시지 흐름입니다. 여기에 보내는 프로그램이 publisher이고 읽는 프로그램이 subscriber입니다.
- **Service**: 서비스입니다. 요청 하나에 답 하나를 돌려주는 방식이고 끝없이 흐르는 topic과 다릅니다.
- **Queue depth**: 대기열 길이입니다. 아직 읽지 않은 메시지를 몇 개까지 담아 두는지를 말합니다.
- **QoS**: quality of service의 약자입니다. 메시지를 어떻게 보관하고 전달할지 정하는 설정입니다.

## 문제

카메라는 컵의 위치를 1초에 100번 보고하는데 팔은 1초에 40번만 읽습니다. 보고를 잃지 않으려고 대기열을 50개로 늘렸더니 팔이 늦게 반응합니다.

## 개념

로봇은 작은 프로그램 여러 개로 이루어져 있습니다. 데이터를 어떻게 주고받느냐에 따라 얼마나 새로운 데이터가 도착하는지가 정해집니다.

![topic과 service로 대화하는 노드들](../assets/diagram-ros-parts.png)

*노란 프로그램이 보내고 파란 프로그램이 받습니다. 왼쪽은 topic(보라)입니다. 카메라(camera)가 보내고(publish) 팔(arm)이 받으며(subscribe) 답은 없습니다. 오른쪽은 service(보라)입니다. 조작 프로그램(operator)이 요청(request) 하나를 보내면 모터 프로그램(driver)이 점선 화살표로 답(reply) 하나를 돌려줍니다.*

읽는 쪽마다 대기열이 하나씩 있습니다. 여기서는 자리가 3개입니다.

```text
오래된 것부터 적음
1 2 3    가득 참
2 3 4    4가 오고 1이 버려짐
3 4 5    5가 오고 2가 버려짐
4 5      팔은 5가 아니라 3을 읽음
```

![느린 구독자 앞에서 가득 찬 짧은 대기열](../assets/diagram-queue-depth.png)

*카메라(노랑, camera)가 팔(파랑, arm)보다 빨라서 대기열(보라, queue)이 가득 찬 채로 있습니다. 그래서 가장 오래된 보고가 버려집니다(빨강, oldest report is dropped).*

팔이 읽는 보고는 얼마나 오래된 것일까요?

```text
1 ms는 1000분의 1초
새 보고는 10 ms마다 하나씩 옴
가장 새 보고는 길어야 5 ms 전 것
한 자리 뒤로 갈 때마다 10 ms가 더해짐

대기열 1개:   5 ms
대기열 10개:  5 +  9 x 10 =  95 ms
대기열 50개:  5 + 49 x 10 = 495 ms
(495 ms는 약 0.5초)
```

대기열을 길게 해도 보고를 지키지 못합니다.

```text
1초마다: 100개 보내고 40개 읽음
100 - 40 = 60개가 남음
```

보고가 잠깐 몰려올 때만 도움이 됩니다. 그것도 몰려온 보고가 대기열에 다 들어갈 때만입니다.

[![대기열 길이가 다른 세 팔이 같은 컵을 쫓는 모습](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*대기열이 1개(초록), 10개(연한 파랑), 50개(진한 파랑)인 팔입니다. 투명한 컵은 팔이 읽은 보고에 적힌 옛 위치입니다.*

![대기열이 깊을수록 읽는 메시지가 낡는다는 그래프](../assets/fig-queue-depth.png)

*왼쪽 그래프는 읽은 보고가 얼마나 오래됐는지(age)를 나타냅니다. 대기열이 1개이면 파랑, 10개이면 연한 파랑, 50개이면 주황입니다. 오른쪽은 읽은 것(파랑, delivered), 버린 것(주황, dropped), 아직 기다리는 것(회색, still queued)입니다.*

<details><summary>The math (optional)</summary>

읽는 쪽이 더 느리면 읽은 보고의 나이는 약 `(depth - 1) / 1초에 보내는 횟수`입니다. 여기서는 보내는 간격의 절반까지 더해집니다.

</details>

## 만들기

`code/main.py`에서 대기열을 다루는 부분입니다. 코드를 몰라도 퀴즈를 풀 수 있습니다.

```python
def publish(self, topic, msg):   # a full line [1, 2, 3] that gets 4 becomes [2, 3, 4]
    for s in self.subs.get(topic, []):
        if len(s.q) == s.depth:   # full: the oldest message is thrown away
            s.q.popleft()
            s.dropped += 1
        s.q.append(msg)

def take(self, s):   # the arm reads the oldest: [2, 3, 4] gives 2
    return s.q.popleft() if s.q else None

def burst_drops(burst, depth):   # burst_drops(10, 3) gives 7, burst_drops(10, 10) gives 0
    bus = Bus()
    s = bus.subscribe("/q", depth)
    for i in range(burst):
        bus.publish("/q", i)
    return s.dropped
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/10-ros2-in-one-page -q
python3 phases/00-start-here/10-ros2-in-one-page/code/main.py
```

## 실제 도구로 보기

ROS 2에서는 이것이 QoS 설정 `keep last`와 깊이입니다. 제어 신호에는 대기열을 짧게 두세요.

출처: https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html

## 결과물

`outputs/skill-qos-depth-check.md`는 topic의 데이터가 버려지는지, 너무 오래됐는지 확인하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 자리가 3개인 대기열에 보고 1번부터 10번까지가 한꺼번에 옵니다. 무엇이 남을까요?
2. 카메라는 1초에 20번 보내고 팔은 10번 읽으며 대기열은 5개입니다. 읽는 보고는 몇 ms 전 것일까요?
3. 카메라는 1초에 50번 보내고 팔은 100번 읽습니다. 몇 개가 버려질까요?

<details><summary>정답</summary>

1. 8, 9, 10이 남고 나머지 7개는 버려집니다.
2. 보고는 50 ms마다 오고 뒤에 더 새로운 보고 4개가 기다리므로 4 x 50 = 200 ms입니다.
3. 하나도 버려지지 않습니다. 확인하려면 `code/main.py`의 `run(100, 40, d, 10.0)`을 `run(50, 100, d, 10.0)`으로 바꾸세요. 어느 길이에서나 dropped 0이 나옵니다. 나중에 되돌리세요.

사이트 미션: 995 ms로 거의 1초입니다(5 + 99 x 10).

</details>
