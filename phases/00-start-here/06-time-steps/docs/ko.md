# 시간 스텝

> 컴퓨터가 아주 작은 스텝을 되풀이해 물체를 움직이는 법과 스텝이 작을수록 실제 운동을 더 잘 따라가는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 00/05 점 돌리기   **시간:** 약 15분

## 쉽게 말하면

공이 떨어지는 모습을 슬로모션으로 한 장면씩 보세요. 장면마다 공은 조금 더 떨어졌고 조금 더 빨라졌어요.

컴퓨터도 물체를 똑같이 움직여요. 시간을 작은 조각만큼 앞으로 넘기고 속도와 위치를 고친 뒤 되풀이해요. 조각이 작을수록 그림이 실제와 더 가깝게 남아요.

## 핵심 용어

- **Time step (`dt`)**: 시간 스텝입니다. 컴퓨터가 한 번에 앞으로 넘기는 작은 시간 조각입니다.
- **Speed**: 속도입니다. 1초 동안 얼마나 움직이는지를 말합니다.
- **Acceleration**: 가속도입니다. 1초 동안 속도가 얼마나 바뀌는지를 말합니다. 떨어지는 공은 중력 때문에 1초마다 초속 9.81 m씩 빨라집니다.
- **Simulation**: 시뮬레이션입니다. 작은 스텝을 되풀이해서 움직임을 예측하는 프로그램입니다.
- **Error**: 오차입니다. 컴퓨터의 답이 실제 답과 얼마나 다른지를 말합니다.

## 문제

공을 떨어뜨리고 1초 뒤 낙하 거리를 알고 싶습니다. 컴퓨터는 매끄러운 낙하를 볼 수 없습니다. 순간에서 순간으로 건너뛸 수만 있습니다.

## 개념

로봇은 먼저 simulation으로 시험합니다. 그래서 스텝을 잘못 고르면 시험이 통째로 틀릴 수 있습니다.

![시간 스텝 하나](../assets/diagram-one-step.png)

*파란 상자는 스텝을 시작할 때의 속도와 위치(Old speed and position)입니다. 보라 상자에서는 속도가 먼저 바뀌고(Speed changes) 그 새 속도로 위치가 움직입니다(Position moves). push는 미는 정도이고 여기서는 가속도입니다. 초록 상자가 결과(New speed and position)입니다.*

공을 떨어뜨리고 0.5초짜리 스텝을 두 번 해 봅시다.

```text
스텝 1
속도: 0 + 9.81 x 0.5     = 초속 4.905 m
거리: 0 + 4.905 x 0.5    = 2.45 m

스텝 2
속도: 4.905 + 9.81 x 0.5 = 초속 9.81 m
거리: 2.45 + 9.81 x 0.5  = 7.36 m

실제 낙하: 4.905 m
7.36 - 4.905 = 약 2.45 m 더 떨어짐
```

스텝마다 끝날 때의 속도, 곧 가장 빠른 순간의 속도를 스텝 내내 씁니다. 그래서 공이 너무 멀리 떨어집니다. 스텝이 짧으면 틀린 속도를 쓰는 시간도 짧습니다.

```text
스텝      횟수   답        오차
0.5초       2    7.36 m    2.45 m
0.1초      10    5.40 m    0.49 m
0.01초    100    4.95 m    0.05 m
```

![큰 스텝과 작은 스텝](../assets/diagram-big-small.png)

*노란 상자는 실제 운동(Real motion)입니다. 빨간 상자의 큰 스텝(Big steps)은 실제에서 멀어집니다(Drifts away). 초록 상자의 작은 스텝(Small steps)은 가까이 머물지만(Stays close) 계산이 더 듭니다(cost more work).*

![낙하 오차](../assets/fig-step-error.png)

*왼쪽 그래프는 시간에 따른 낙하 거리입니다. 큰 스텝(주황)은 실제 낙하(회색, real fall)보다 훨씬 더 많이 떨어진 값에서 끝나고 작은 스텝(파랑)은 가까이 있습니다. 오른쪽은 스텝 크기(step size)에 따른 오차(error)입니다. 스텝이 절반이면 오차도 절반입니다.*

속도가 일정하면 스텝 크기는 상관없습니다.

```text
초속 2 m로 1초 동안
0.5초 스텝 2번:   2 x 1   = 2 m
0.1초 스텝 10번:  10 x 0.2 = 2 m
```

[![장난감 자동차 둘](../assets/clip.jpg)](../assets/clip.mp4)

*두 자동차는 똑같이 속도를 올립니다. 호박색 선이 실제로 도착할 자리입니다. 파란 자동차는 큰 스텝이라 선을 넘고 초록 자동차는 작은 스텝이라 선 근처에서 끝납니다.*

<details><summary>The math (optional)</summary>

스텝마다 `speed = speed + acceleration * dt`를 한 다음 `position = position + speed * dt`를 합니다.
멈춰 있다가 출발하면 실제 거리는 `0.5 * acceleration * t^2`입니다. 1초 뒤 오차는 `dt`의 약 4.9배입니다.

</details>

## 만들기

Python이 처음이라면 지금은 코드를 건너뛰어도 됩니다. 코드를 몰라도 퀴즈를 풀 수 있습니다.

```python
G = 9.81   # gravity: a falling ball gains 9.81 m/s every second

def move(position, speed, dt, steps):   # move(0, 2, 0.5, 2) gives 2.0: two steps of 0.5 s at 2 m/s
    for _ in range(steps):
        position = position + speed * dt
    return position

def positions(accel, seconds, dt):   # positions(9.81, 1.0, 0.5) gives [0.0, 2.4525, 7.3575]
    d, v, out = 0.0, 0.0, [0.0]
    for _ in range(round(seconds / dt)):
        v += accel * dt   # first the speed
        d += v * dt       # then the distance, with the new speed
        out.append(d)
    return out

def exact_distance(accel, seconds):   # exact_distance(9.81, 1.0) gives 4.905
    return 0.5 * accel * seconds**2
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/06-time-steps -q
python3 phases/00-start-here/06-time-steps/code/main.py
```

## 실제 도구로 보기

무료 물리 simulator인 MuJoCo에도 같은 설정이 있고 이름은 `timestep`입니다.

출처: https://mujoco.readthedocs.io/en/stable/XMLreference.html (`timestep` 옵션만).

## 결과물

`outputs/skill-time-step-check.md`는 스텝 크기를 고를 때 보는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 자동차가 초속 3 m로 일정하게 2초 동안 달립니다. 0.5초 스텝으로 계산하면 어디에 있을까요? 0.1초 스텝이면 어디일까요?
2. 0.5초 스텝은 2.45 m를 더 떨어집니다. 0.25초 스텝은 약 몇 m를 더 떨어질까요?
3. 오차는 스텝의 약 4.9배입니다. 오차를 0.1 m보다 작게 하려면 스텝을 얼마로 해야 할까요?

<details><summary>정답</summary>

1. 둘 다 6 m입니다. 1.5 m씩 네 번이거나 0.3 m씩 스무 번입니다. 코드에서는 `move`가 구합니다.
2. 절반쯤인 1.23 m입니다. 컴퓨터는 6.13 m라고 답합니다.
3. 0.1 / 4.9는 약 0.0204이므로 0.02초면 됩니다. 이때 오차는 0.098 m입니다. 확인하려면 `code/main.py`의 `(0.5, 0.1, 0.01)`을 `(0.5, 0.1, 0.02)`로 바꾸세요. 0.02 스텝에서 5.003이 나옵니다. 나중에 되돌리세요.

사이트 미션: 4.91 m입니다. 0.005 m만 더 떨어집니다.

</details>
