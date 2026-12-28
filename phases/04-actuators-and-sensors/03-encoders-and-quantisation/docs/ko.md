# Encoder와 양자화 (Encoders and Quantisation)

> 느리게 도는 관절의 속도 값이 왜 들쭉날쭉한지, 그리고 그것을 부드럽게 하면 왜 늦어지는지 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

홈이 뚫린 원판이 고정된 센서 앞을 천천히 지나가요. 센서는 홈 모서리가 하나 더 지나갔다는 것만 알려 줘요. 이것이 count 하나예요. 속도는 count 수를 그 count를 센 시간으로 나눈 값이에요.

자주 확인하면 대부분 아무것도 안 보이다가 갑자기 모서리 하나가 보여서 속도가 튀어요. 오래 기다리면 안정되지만 각 값이 더 오래된 순간을 말해요.

## 핵심 용어

- **Encoder**: 축이 얼마나 돌았는지 정수 단계로 알려 주는 센서입니다.
- **Count**: encoder가 알려 주는 한 단계입니다. 여기서는 홈 모서리 하나가 센서를 지나간 것입니다.
- **CPR**: 한 바퀴당 count 수입니다. 한 바퀴가 몇 단계인지 알려 줍니다.
- **Quantisation**: 부드러운 값을 정수 단계로 반올림하는 일입니다. 작은 변화는 보이지 않게 됩니다.
- **Window**: 속도를 구하려고 빼는 두 count가 몇 번 읽기만큼 떨어져 있는지입니다.
- **Damping term**: 속도가 클수록 세지는 브레이크라서 빠른 관절을 더 세게 제동합니다.

## 문제

관절이 느리고 매끄럽게 도는데도 속도 값이 0과 큰 값 사이를 뛰고 damping 항이 그때마다 관절을 걷어찹니다. 필터를 넣으면 걷어차는 일은 멈춥니다. 하지만 속도 값이 늦게 도착해서 관절이 진동합니다.

## 개념

관절이 0.1 rad/s로 일정하게 돕니다. encoder는 한 바퀴에 count가 4096개이고 0.001초마다 읽습니다.

```text
count 하나 = 6.28 / 4096 = 0.00153 rad

새 count 없음:  0       / 0.001 = 0 rad/s
새 count 하나:  0.00153 / 0.001 = 1.53 rad/s

count가 오는 간격  0.00153 / 0.1 = 0.015초
```

14번쯤은 0이라고 나오다가 다음에 1.53이 나옵니다. 0.1이라고 나오는 값은 하나도 없습니다.

![각도에서 속도까지](../assets/diagram-encoder-pipeline.png)

*노랑은 매끄럽게 도는 원판(Disc turns smoothly)입니다. 보라는 count를 세고 빼는 계산(Count change / dt)입니다. 빨강은 0과 큰 값 사이를 뛰는 속도(Velocity jumps)이고 파랑은 매끄럽지만 늦은 필터(smooth, but late)입니다.*

window를 늘리면 나아집니다. 20번 읽기만큼, 곧 0.02초 떨어진 count끼리 뺍니다.

```text
count 1개:  0.00153 / 0.02 = 0.077 rad/s
count 2개:  0.00307 / 0.02 = 0.153 rad/s

답의 나이:  0.02 / 2 = 0.01초
```

이제 둘 다 0.1에 가깝습니다. 하지만 window의 한가운데, 곧 10 ms 전의 속도입니다.

![창 길이의 교환](../assets/diagram-window-tradeoff.png)

*긴 window(Longer n)는 노랑이고 잔잔하지만 늦습니다(calm but n*dt/2 late). 짧은 window(Shorter n)는 빨강이고 새 값이지만 느린 속도에서 튑니다(Fresh, but jumpy).*

[![속도계 두 개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*축이 점점 빨라집니다. 호박색 표시가 참 속도입니다. 파란 속도계는 바로 앞 count와 비교하고 초록 속도계는 20번 앞의 count와 비교해서 뒤처집니다. 아주 촘촘한 encoder라서 파란 바늘도 튀지 않습니다.*

![노이즈와 지연](../assets/fig-encoder-velocity.png)

*왼쪽은 1초에 1000번 읽은 속도(1 kHz loop, 주황)와 100번 읽은 속도(100 Hz loop, 파랑)입니다. 점선은 참 속도(true speed)입니다. 오른쪽은 window가 길수록 노이즈(noise, 파랑)는 줄고 지연(delay, 주황)은 늘어나는 모습입니다.*

<details><summary>The math (optional)</summary>

한 번 읽어서 나올 수 있는 가장 작은 속도는 `2*pi / (CPR * dt)`입니다. 읽기 `n`번짜리 window는 이 값을 `n`으로 나누고 변하는 속도를 `n*dt/2`만큼 늦춥니다. 속도가 1초에 2 rad/s씩 빨라지면 10 ms 늦은 값은 `2 * 0.01 = 0.02` rad/s 낮게 나옵니다.

</details>

## 만들기

```python
TWO_PI = 2 * np.pi                       # one full turn, 6.28 rad

# counts([0, 0.001, 0.002], 4096) -> [0, 0, 1]    0.002 rad has passed one edge (0.00153)
def counts(theta, cpr):
    return np.floor(np.asarray(theta, float) / TWO_PI * cpr).astype(np.int64)

# min_velocity_step(4096, 0.001) -> 1.53          one count in one reading, in rad/s
def min_velocity_step(cpr, dt):
    return TWO_PI / cpr / dt

# counts 20 readings apart: one count more -> 0.077, two more -> 0.153
def window_velocity(c, cpr, dt, n):
    return (c[n:] - c[:-n]) * TWO_PI / cpr / (n * dt)

# window_lag(20, 0.001) -> 0.01                   the answer is 10 ms old
def window_lag(n, dt):
    return n * dt / 2
```

`main.py`는 window와 평균 속도와 노이즈(std)와 지연(lag, 단위는 초)을 차례로 출력합니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/04-actuators-and-sensors/03-encoders-and-quantisation -q
python3 phases/04-actuators-and-sensors/03-encoders-and-quantisation/code/main.py
```

## 실제 도구로 보기

drive는 window 안의 edge를 세거나 edge 사이 간격을 재서 속도를 추정합니다.

출처 (2026년 11월 9일 접속):

- [maxon, encoder selection part three](https://www.maxongroup.com/en-us/knowledge-and-support/blog/encoder-selection-part-three-speed-control-25728)

## 결과물

`outputs/skill-encoder-velocity-check.md`는 속도가 튀는 크기를 계산하고 관절에 맞는 window를 고르는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 한 바퀴에 count가 8192개인 encoder를 0.001초마다 읽습니다. count 하나는 속도로 얼마일까요?
2. count가 4096개이고 window가 읽기 40번이면 count 하나는 속도로 얼마이고 답은 몇 초 전의 값일까요?
3. `code/main.py`에서 `4096`을 `8192`로 바꾸세요. 노이즈가 바뀔까요? 지연은 어떨까요?

<details><summary>정답</summary>

1. 6.28 / 8192 / 0.001 = 0.77 rad/s이고 1.53의 절반입니다.
2. 0.00153 / 0.04 = 0.038 rad/s이고 0.02초 전의 값입니다.
3. 노이즈가 줄어듭니다. window가 1이면 0.378에서 0.258로, 20이면 0.035에서 0.019로 바뀝니다. 지연은 그대로입니다.

사이트 미션: std는 0.0077로 줄고 lag는 0.05초로 늘어납니다. 잔잔하지만 window가 20일 때보다 다섯 배 늦습니다.

</details>
