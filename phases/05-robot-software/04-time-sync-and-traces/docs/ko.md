# 시간 동기화와 Trace

> 두 시계를 맞추는 법과 단계별 기록으로 실행이 처음 틀어진 곳을 찾는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

자동차에 IMU(움직임 센서)와 카메라가 서로 다른 컴퓨터에 달려 있어요. 두 값을 합치는 소프트웨어는 각 값의 time stamp를 믿어서 시계가 앞서가면 사건이 엉뚱한 순서로 들어와요.

## 핵심 용어

- **Time stamp**: 값을 잰 컴퓨터의 시계가 그 값에 적어 넣은 시각입니다.
- **Clock offset**: 한 컴퓨터의 시계가 다른 컴퓨터보다 얼마나 앞서가는지입니다.
- **Round trip**: 요청이 나가고 응답이 돌아오는 데 걸리는 시간입니다.
- **Sensor fusion**: 여러 센서의 값을 합쳐 하나의 추정값을 만드는 일입니다.
- **Trace**: 단계마다 기록 하나를 남기고 그 전후 상태를 담은 로그입니다.
- **Intent**: 한 단계가 이루어야 하는 일입니다.

## 문제

자동차의 추적 위치가 튀는데 센서 값은 모두 맞습니다. 두 컴퓨터의 시계가 어긋났기 때문입니다. 그리고 각 단계가 상태를 남기지 않았다면 실패한 실행을 추적하기 어렵습니다.

## 개념

다른 컴퓨터에 지금 몇 시인지 묻습니다. 그 시계는 50 ms 앞서 있고 오가는 데 각각 20 ms가 걸립니다.

```text
묻는다        내 시계:     t0 = 0
질문을 받는다  상대 시계:   t1 = 20 + 50 = 70
답한다        상대 시계:   t2 = 70
답을 받는다    내 시계:     t3 = 40

갈 때:  t1 - t0 = 70    50 더하기 이동 시간
올 때:  t2 - t3 = 30    50 빼기 이동 시간
시계 차이 = (70 + 30) / 2 = 50 ms
```

이동 시간은 갈 때와 올 때가 같아야 지워집니다. 갈 때 30, 올 때 10이면 (80 + 40) / 2 = 60이 되어 10만큼 틀립니다. 그래서 여러 번 묻고 round trip이 가장 짧은 것을 믿습니다.

![타임스탬프 넷](../assets/diagram-offset-exchange.png)

*번호를 따라가세요. 파랑은 내 시계(client clock)이고 노랑은 상대 시계(server clock)입니다. 보라는 계산한 시계 차이(offset)입니다.*

![offset 추정과 순서 오류](../assets/fig-time-sync.png)

*왼쪽은 추정한 값의 오차입니다. 한 번 물은 것(one exchange)은 주황이고 8번 가운데 가장 짧은 것(lowest delay of 8)은 파랑입니다. 오른쪽은 10 ms 간격으로 번갈아 재는 두 센서입니다. 시계 차이가 10 ms를 넘으면 값의 순서가 뒤바뀝니다(주황). 고친 시계(offset estimate removed)는 바뀌지 않습니다(파랑).*

trace는 다른 질문에 답합니다. 실행이 처음 틀어진 곳은 어디일까요? 각 단계는 손을 자기 번호까지 보내야 합니다.

```text
단계 1:  전 0, 후 1   맞음
단계 2:  전 1, 후 1   움직이지 않음, 멈춤
단계 3:  전 1, 후 3   확인하지 않음
```

고장 이름은 `not_executed`, `no_motion`, `wrong_motion`입니다.

![trace를 순서대로 읽다가 처음 어긋난 줄에서 멈추는 reader](../assets/diagram-trace-reader.png)

*파랑은 할 일(Intent)이고 노랑은 trace의 전후 상태(pre and post)입니다. 보라는 순서대로 확인하는 reader(Reader checks steps in order)이고 빨강은 처음 어긋난 단계(First mismatch)입니다.*

[![목표 두 번째를 건너뛴 팔](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 공은 목표입니다. reader는 첫 번째를 초록으로 바꾸고 팔이 놓친 두 번째를 빨강으로 바꾼 뒤 멈춥니다.*

<details><summary>The math (optional)</summary>

시계 차이는 `((t1 - t0) + (t2 - t3)) / 2`입니다. 갈 때와 올 때가 다르면 그 차이의 절반이 오차로 남고 오차는 round trip `(t3 - t0) - (t2 - t1)`의 절반을 넘지 않습니다. 그래서 가장 짧은 것이 가장 안전합니다.

</details>

## 만들기

```python
# exchange(50, 20, 20) -> (0, 70, 70, 40)      its clock is 50 ahead, each trip takes 20
def exchange(offset, d_fwd, d_back, t0=0.0, proc=0.0):
    t1 = t0 + d_fwd + offset                   # it gets the question, on its clock
    t2 = t1 + proc                             # it answers
    t3 = t0 + d_fwd + proc + d_back            # I get the answer, on my clock
    return t0, t1, t2, t3

# estimate(0, 70, 70, 40) -> (50, 40)          50 ahead, round trip 40
def estimate(t0, t1, t2, t3):
    return ((t1 - t0) + (t2 - t3)) / 2, (t3 - t0) - (t2 - t1)

# several tries -> the offset from the shortest round trip
def best_offset(samples):
    return min((estimate(*s) for s in samples), key=lambda od: od[1])[0]

# the trace in the lesson -> {"step": 2, "kind": "no_motion"}, a good run -> None
def first_mismatch(intents, lines, tol=1e-3, eps=1e-6):
    recs = {r["step"]: r for r in map(json.loads, lines)}
    for it in intents:
        r = recs.get(it["step"])
        if r is None:                          # no line for this step
            return {"step": it["step"], "kind": "not_executed"}
        moved = np.linalg.norm(np.subtract(r["post"], r["pre"])) > eps
        if not moved and np.linalg.norm(np.subtract(it["target"], r["pre"])) > tol:
            return {"step": it["step"], "kind": "no_motion"}
        if np.linalg.norm(np.subtract(r["post"], it["target"])) > tol:
            return {"step": it["step"], "kind": "wrong_motion"}
    return None
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/04-time-sync-and-traces -q
python3 phases/05-robot-software/04-time-sync-and-traces/code/main.py
```

## 실제 도구로 보기

`estimate()`는 표준 시계 동기화 공식(NTP)을 따릅니다.

출처: RFC 5905 (https://datatracker.ietf.org/doc/html/rfc5905)와 ROS 2 설계 글 "Clock and Time" (https://design.ros2.org/articles/clock_and_time.html), 둘 다 2026년 11월 9일 확인.

## 결과물

`outputs/skill-trace-first-mismatch.md`는 trace에서 처음 실패한 단계를 찾는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. `t0` = 0, `t1` = 20, `t2` = 20, `t3` = 30 ms입니다. 상대 시계는 얼마나 앞서 있을까요?
2. 질문이 가는 데 26 ms, 답이 오는 데 14 ms가 걸립니다. 시계 차이를 얼마나 틀리게 추정할까요?
3. `code/main.py`의 마지막 줄에서 `0.03`을 `0.009`로, 다음에는 `0.011`로 바꾸세요. 순서가 틀린 값은 몇 개일까요?

<details><summary>정답</summary>

1. (20 - 10) / 2 = 5 ms입니다.
2. (26 - 14) / 2 = 6 ms입니다.
3. 0개였다가 100개 가운데 98개가 됩니다. 두 센서는 0.01초 간격이라서 그보다 작은 차이로는 순서가 바뀌지 않습니다.

사이트 미션: 0.123이고 참값과 똑같습니다(Python은 0.12299999999999998로 출력합니다). 0.03과 0.01일 때는 0.133이었습니다.

</details>
