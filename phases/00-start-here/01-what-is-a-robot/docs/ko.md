# 로봇이란 무엇인가

> 모든 로봇이 되풀이하는 세 단계인 sense(감지), think(판단), act(행동)를 배웁니다.

**유형:** 배우기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

벽을 향해 자전거를 탄다고 떠올려 보세요. 벽이 얼마나 가까운지 보고 멈추기로 정한 다음 브레이크를 잡아요. 그러고는 다시 봐요. 벽이 아까보다 가까워졌으니까요.

로봇도 똑같아요. 큰 계획 하나만 세워 놓고 잘되기를 바라지 않아요. 거리를 재고 할 일을 정하고 움직이는 일을 계속 되풀이해요.

## 핵심 용어

- **Robot**: 로봇입니다. 주변을 재고 할 일을 정해서 움직이는 일을 되풀이하는 기계입니다.
- **Sensor**: 센서입니다. 벽까지의 거리처럼 무언가를 재는 부품입니다.
- **Actuator**: 움직임을 만드는 부품입니다. 바퀴를 돌리는 모터가 그 예입니다.
- **Loop**: 반복입니다. 같은 단계를 계속 되풀이하는 것을 말합니다.
- **Time step**: loop를 한 번 시작한 뒤 다음 번을 시작할 때까지 지난 시간입니다. 여기서는 0.1초입니다.

## 문제

장난감 자동차가 벽 앞에서 멈춰야 합니다. "4초 동안 달려"라고 시킬 수도 있습니다. 하지만 벽이 생각보다 가까우면 자동차는 벽에 부딪힙니다.

## 개념

청소기부터 로봇 팔까지 모든 로봇이 이 loop를 되풀이합니다.

![로봇 loop](../assets/diagram-sense-think-act.png)

*Sense는 벽까지의 거리를 재기, Think는 갈지 멈출지 정하기, Act는 바퀴 돌리기입니다. 자동차가 움직이면(the car moves) 거리를 새로 잽니다(new reading).*

우리 자동차의 규칙은 하나입니다. 벽이 0.5 m보다 멀면 가고 아니면 멈춥니다. 벽은 3 m 앞에 있고 한 번 갈 때마다 0.1 m씩 움직입니다.

```text
횟수   잰 거리   판단
  1    3.0 m    가기
  2    2.9 m    가기
  3    2.8 m    가기
       (매번 같은 규칙)
 25    0.6 m    가기
 26    0.5 m    멈춤
 27    0.5 m    멈춤
```

열 번 도는 데 1초가 걸리므로 자동차는 1초에 1 m를 갑니다.

눈 감은 자동차(blind car)는 계획만 따르고 거리를 재지 않습니다. 4초 동안 4 m를 가서 벽을 1 m 지나칩니다.

![loop가 있을 때와 없을 때](../assets/diagram-with-and-without-loop.png)

*윗줄은 4초 달리는 계획(Plan)입니다. 벽을 한 번도 보지 않아서 부딪힙니다(Crash). 아랫줄은 매번 거리를 재는 loop이고 벽 앞에서 멈춥니다(stops).*

<details><summary>The math (optional)</summary>

한 번 도는 동안 `distance = wall - position`을 구합니다.
`distance`가 0.5 m보다 크면 속도는 1.0 m/s이고 아니면 0입니다.
그다음 `position = position + speed * dt`로 위치를 바꾸고 `dt`는 0.1초입니다.
loop 자동차는 2.5 m에서 멈춥니다.

</details>

[![장난감 자동차가 벽 앞에서 멈춤](../assets/clip.jpg)](../assets/clip.mp4)

*주황색 막대가 잰 거리입니다. 자동차가 멈출 때까지 점점 짧아집니다.*

![loop 자동차와 눈 감은 자동차](../assets/fig-loop-vs-blind.png)

*왼쪽 그래프는 시간에 따른 자동차 위치입니다. loop 자동차(파랑)는 멈추고 눈 감은 자동차(주황)는 벽(wall)을 지나칩니다. 오른쪽에서는 잰 거리(파랑)가 0.5 m가 되면 속도(주황)가 0이 됩니다.*

## 만들기

Python이 처음이라면 지금은 코드를 건너뛰어도 됩니다. 코드를 몰라도 퀴즈를 풀 수 있습니다. 컴퓨터 준비는 레슨 7에서 합니다.

단계마다 작은 함수가 하나씩 있습니다. `drive`가 그 셋을 되풀이합니다.

```python
WALL, STOP_AT, SPEED, DT = 3.0, 0.5, 1.0, 0.1  # metres, metres, metres per second, seconds per pass

def sense(position, wall=WALL):   # sense(2.0) gives 1.0: the wall is 1 m away
    return wall - position

def think(distance, stop_at=STOP_AT):   # think(1.0) gives 1.0 (go), think(0.5) gives 0.0 (stop)
    return SPEED if distance > stop_at else 0.0

def act(position, speed, dt=DT):   # act(2.0, 1.0) gives 2.1: the car moved 0.1 m
    return position + speed * dt

def drive(wall=WALL, seconds=6.0, dt=DT):
    position, run = 0.0, {"position": [], "distance": [], "speed": []}
    for _ in range(round(seconds / dt) + 1):   # one pass of the loop each time
        distance = sense(position, wall)
        speed = think(distance)
        for key, value in (("position", position), ("distance", distance), ("speed", speed)):
            run[key].append(value)   # write down what happened
        position = act(position, speed, dt)
    return run
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/01-what-is-a-robot -q
python3 phases/00-start-here/01-what-is-a-robot/code/main.py
```

## 실제 도구로 보기

진짜 로봇도 진짜 센서와 모터로 같은 loop를 돌립니다. ROS 2(레슨 10) 같은 로봇 소프트웨어는 세 단계를 작은 프로그램으로 나누고 서로 메시지를 주고받게 합니다.

## 결과물

`outputs/skill-sense-think-act-check.md`는 어떤 로봇 작업이든 세 단계로 나누어 보는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 길을 건널 때의 sense, think, act를 하나씩 말해 보세요.
2. 규칙의 0.5 m를 1 m로 바꾸면 자동차는 벽에서 얼마나 떨어져 멈출까요?
3. 규칙은 0.5 m 그대로 두고 한 번에 0.2 m씩 움직이면 어디에서 멈출까요?

<details><summary>정답</summary>

1. sense는 차가 오는지 보기, think는 건널지 기다릴지 정하기, act는 걷기입니다. 그러고는 다시 봅니다.
2. 벽에서 1 m 떨어져 멈춥니다. 확인하려면 `code/main.py`를 열고 둘째 줄의 `STOP_AT` 값 0.5를 1.0으로 바꿔 저장한 뒤 실행하세요.
3. 벽에서 0.4 m 떨어져 멈춥니다. 0.6 m에서는 아직 가야 하고 그다음에 잰 거리가 0.4 m입니다. 확인하려면 0.5를 되돌리고 `SPEED`를 2.0으로 바꾸세요.

확인이 끝나면 두 숫자를 처음 값으로 되돌리세요. 사이트 미션의 답은 0.5입니다. 벽을 옮겨도 규칙은 그대로입니다.

</details>
