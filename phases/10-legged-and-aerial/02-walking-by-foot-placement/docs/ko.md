# 발 위치로 걷기

> 걷는 로봇이 발을 어디에 놓을지만 골라서 속도를 조절하는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 10/01 도립진자와 ZMP   **시간:** 약 15분

## 쉽게 말하면

걸을 때는 발을 어디에 놓느냐로 속도를 조절해요. 발을 몸보다 한참 앞에 놓으면 몸이 발 뒤에 남아요. 땅을 딛은 다리가 몸을 뒤로 밀어서 느려져요. 발을 너무 가까이 놓으면 몸이 발 위를 지나쳐 가요. 다리가 몸을 앞으로 밀어서 빨라져요.

## 핵심 용어

- **Foot placement**: 속도를 조절하려고 다음 발이 닿을 자리를 고르는 일입니다.
- **Stance**: 한 발이 땅에 닿아 있는 시간입니다.
- **Touchdown**: 공중에 있던 발이 땅에 닿는 순간입니다.
- **Deadbeat**: 한 걸음 만에 목표 속도에 이르고 그대로 유지하는 규칙입니다.
- **Time constant (`Tc`)**: 몸이 얼마나 빨리 기우는지입니다. 10/01과 같은 값입니다.

## 문제

걷는 로봇에 일정한 속도로 걸으라고 하면서 그럴듯한 고정 보폭을 준다고 상상해 보세요. 걸음마다 빨라져 몸이 발보다 한참 앞으로 나갑니다. 걸음이 조금 짧았기 때문입니다.

## 개념

이 로봇은 한 발로 0.4초씩 섭니다. 10/01의 넘어지는 규칙을 이 키에 맞추면 간단한 계산이 됩니다.

```text
끝날 때 속도 = 2.0 x 지금 속도
             - 5.7 x (발이 몸보다 앞선 거리)
```

지금 0.6 m/s로 걷습니다. 발을 세 자리에 놓고 두 걸음씩 가 봅니다.

```text
발이 앞선 거리  한 걸음 뒤          두 걸음 뒤
0.105 m         1.2 - 0.60 = 0.60   0.60
0.08 m          1.2 - 0.456 = 0.744 1.03
0.13 m          1.2 - 0.74 = 0.46   0.18
```

너무 가까우면 걸음마다 더 빨라집니다. 너무 멀면 느려지다가 뒤로 갑니다. 그래서 로봇은 걸음마다 자기 상태를 재고 다음 발 자리를 새로 계산합니다.

![foot placement 한 step을 읽기, 풀기, 딛기, 넘어가기 순서로 보여 주는 루프](../assets/diagram-foot-placement-loop.png)

*번호를 따라가세요. 파랑은 위치와 속도를 읽는 것(read x and v)이고 보라는 발 자리를 구하는 것(Solve for the foot)입니다. 노랑은 그 자리에 딛는 것(Swing foot lands)이고 초록은 몸이 발 위를 넘어가는 것(Body rolls over)입니다.*

[![보행자 둘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록은 알맞은 걸음이고 파랑은 1.5배 긴 걸음입니다. 호박색은 발이 닿는 자리입니다.*

![step이 너무 짧으면 속도가 치솟고 너무 길면 속도가 흔들리는 모습](../assets/diagram-step-length-outcomes.png)

*빨강은 너무 짧은 걸음(too short)이고 속도가 치솟습니다. 초록은 알맞은 걸음(deadbeat)입니다. 노랑은 너무 긴 걸음(too long)이고 속도가 흔들리다가 뒤로 갑니다(reverses).*

![걸음에 따른 속도](../assets/fig-com-over-steps.png)

*파랑은 알맞은 걸음(deadbeat step)이고 주황은 40% 짧은 걸음(steps 40% too short)입니다. 네모는 발이고 점선은 목표 속도(target)입니다.*

<details><summary>The math (optional)</summary>

몸이 발보다 `u`만큼 앞에 있으면 `T` 뒤의 속도는 `(u / Tc) sinh(T / Tc) + v cosh(T / Tc)`입니다. 여기서 `cosh`는 2.0이고 `sinh / Tc`는 5.7입니다. 이 값을 목표 속도로 놓고 `u`를 풀면 발 자리는 `x - u`입니다.

</details>

## 만들기

```python
# body at 0, speed 0.6, target 0.6 -> foot 0.105 m ahead
def next_foot(x, v, v_target, T, h):
    tc = time_constant(h)
    u = (v_target - v * np.cosh(T / tc)) * tc / np.sinh(T / tc)     # how far the body is ahead of the foot
    return x - u

# x0=-0.05, v0=0.3, target 0.6: speeds 0.31, 0.60, 0.60, 0.60 (the first foot was already down)
def walk(n_steps, T, h, v_target, step_scale=1.0, x0=0.0, v0=0.0, p0=0.0, samples=20):
    foot, x, v = p0, x0, v0
    feet, t_all, x_all, v_end, x_end = [p0], [], [], [], []
    for k in range(n_steps):
        for t in np.linspace(0, T, samples, endpoint=False):        # points for the picture
            t_all.append(k * T + t)
            x_all.append(lipm_state(x, v, foot, t, h)[0])
        x, v = lipm_state(x, v, foot, T, h)                         # the body at the end of the step
        v_end.append(v)
        x_end.append(x)
        foot = foot + step_scale * (next_foot(x, v, v_target, T, h) - foot)
        feet.append(foot)
    return dict(t=np.array(t_all), x=np.array(x_all), feet=np.array(feet), v_end=np.array(v_end), x_end=np.array(x_end))
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/10-legged-and-aerial/02-walking-by-foot-placement -q
python3 phases/10-legged-and-aerial/02-walking-by-foot-placement/code/main.py
```

## 실제 도구로 보기

마지막 테스트가 첫 걸음을 완성된 SciPy solver와 비교합니다.

## 결과물

`outputs/skill-foot-placement-check.md`는 발 자리를 정하는 규칙이 한 걸음 만에 목표에 닿는지, 다리가 닿는 거리를 넘지 않는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 끝날 때 속도 = 2.0 x 지금 속도 - 5.7 x (발이 앞선 거리)입니다. 로봇이 0.3 m/s로 가고 있고 0.6 m/s를 원합니다. 발을 어디에 놓을까요?
2. 같은 규칙입니다. 0.5 m/s로 가고 있고 그대로 유지하려고 합니다. 발은 얼마나 앞에 놓을까요?
3. `code/main.py`에서 `0.9, 0.6,`을 `0.9, 0.9,`로 바꾸세요. 목표가 0.9 m/s가 됩니다. 첫 줄에서 일정해진 걸음의 길이는 얼마일까요?

<details><summary>정답</summary>

1. 2.0 x 0.3이 이미 0.6이므로 몸 바로 아래입니다.
2. 1.0 - 0.5 = 0.5이고 0.5 / 5.7 = 0.088 m입니다.
3. 0.21 m가 아니라 0.32 m입니다. 속도가 1.5배이면 걸음도 1.5배입니다.

사이트 미션: 아닙니다. 속도는 조금 빠른 0.67 m/s에서 멈춥니다. 로봇이 걸음마다 다시 재기 때문입니다.

</details>
