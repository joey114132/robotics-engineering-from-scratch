# 시뮬레이터가 근사하는 것

> 시뮬레이터가 실제 관절에서 빼먹는 것이 무엇인지, 그중 무엇이 가장 큰 손해인지 알아봅니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

벽에 달린 모터에 금속 팔이 매달려 있어요. 실제 경첩은 마찰 때문에 흔들릴 때마다 폭이 줄어요. 마찰이 없는 시뮬레이터는 더 멀리 흔들려요.

모터는 힘을 내는 데 시간이 걸리고 센서는 늦게 알려 줘요.

## 핵심 용어

- **Torque**: 모터가 관절을 돌리려고 주는 비트는 힘입니다.
- **Friction**: 움직임을 조금씩 빼앗는 마찰입니다.
- **Motor lag**: 모터의 힘이 명령을 따라잡기까지 걸리는 지연입니다.
- **Open-loop**: 센서로 확인해서 고치지 않고 명령만 보내는 방식입니다.
- **RMS error**: 복사본이 실제 팔에서 평균적으로 얼마나 벌어졌는지 나타내는 숫자 하나입니다. 빠진 효과의 비용이라고 부릅니다.

## 문제

시뮬레이션에서는 팔이 완벽해 보이는데 같은 명령을 실제 로봇에 보내면 뒤처지고 일찍 멈춥니다. 시뮬레이터가 하드웨어가 하는 어떤 일을 빼먹었습니다.

## 개념

여기서는 "실제 팔"도 프로그램입니다. 아무것도 빼지 않은 프로그램입니다. 실제 팔과 복사본에 같은 명령을 보내고 각도를 비교합니다. 차이를 숫자 하나로 줄입니다.

```text
차이:    0.3   -0.4 rad
제곱:    0.09   0.16
평균:    0.125
제곱근:  0.35 rad       이것이 RMS error
```

이제 복사본에서 효과를 하나씩 뺍니다. 길이가 0.4 m인 팔의 끝은 차이에 0.4 m를 곱한 만큼 벗어납니다.

```text
뺀 것        차이        팔 끝에서
마찰         0.545 rad   22 cm
모터 지연    0.042 rad   1.7 cm
센서 지연    0.029 rad   1.2 cm
```

마찰의 비용이 모터 지연의 13배입니다. 그래서 마찰부터 넣습니다.

![실제와 시뮬](../assets/diagram-real-vs-sim.png)

*빨강은 느린 모터(Motor lag)와 늦은 센서(Sensor delay)입니다. 노랑은 마찰이 있는 팔(Hanging arm)입니다. 회색 점선 쪽은 이것들을 건너뛰는 단순한 복사본(Simple sim)입니다.*

![같은 명령을 실제 팔과 시뮬레이션 팔에 재생하고 차이를 순위로 매기는 과정](../assets/diagram-replay-rank.png)

*번호를 따라가세요. 파랑은 명령 목록 하나(One list of commands)입니다. 노랑은 실제 팔(real arm)이고 회색은 복사본(simulated arm)입니다. 빨강은 둘의 차이(Gap)이고 초록은 차이의 순위를 매기는 것(rank gaps)입니다.*

![마찰을 빼면 두 궤적이 벌어지는 그래프](../assets/fig-divergence.png)

*위쪽의 파랑은 실제 팔(real plant)이고 주황은 셋을 모두 뺀 복사본(simulated plant)입니다. 아래쪽의 주황은 마찰(friction), 초록은 모터 지연(motor lag), 짙은 회색은 센서 지연(sensor delay)을 뺀 것입니다.*

[![세 팔](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑은 실제 팔이고 셋 다 같습니다. 어두운 유령은 왼쪽부터 마찰, 모터 지연, 센서 지연을 뺀 복사본입니다. 왼쪽만 눈에 띄게 벌어집니다.*

<details><summary>The math (optional)</summary>

팔은 `J w' = tm - b w - c tanh(w / eps) - k sin(q)`를 따릅니다. 모터의 힘에서 저항, 마찰, 중력을 뺀 것입니다. 모터는 명령 `u`를 `Tm tm' = u - tm`으로 따라갑니다. 명령은 센서를 보지 않습니다(open-loop). 센서로 고치면 차이가 가려지기 때문입니다.

</details>

## 만들기

```python
# x = angle, speed, motor torque; returns how fast each one changes
def rhs(x, u, p):
    q, w, tm = x
    dw = (tm - p["b"] * w - p["c"] * math.tanh(w / EPS) - p["k"] * math.sin(q)) / p["J"]
    return (w, dw, (u - tm) / p["Tm"] if p["Tm"] > 0 else 0.0)

# sensor delay 0.02 s -> the same angles, 20 samples later
def measured(p, u_fn, T) -> np.ndarray:
    q, n = simulate(p, u_fn, T)[:, 0], round(p["delay"] / DT)
    return np.concatenate([np.full(n, q[0]), q[: len(q) - n]]) if n else q

# friction 0.545, motor lag 0.042, sensor delay 0.029, all three 0.543
def effect_costs(real, u_fn, T) -> dict:
    ref = measured(real, u_fn, T)
    off = {"friction": dict(b=0.0, c=0.0), "motor lag": dict(Tm=0.0), "sensor delay": dict(delay=0.0)}
    off["all three"] = {k: v for d in list(off.values()) for k, v in d.items()}
    return {n: float(np.sqrt(np.mean((measured({**real, **o}, u_fn, T) - ref) ** 2))) for n, o in off.items()}
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/12-simulation-and-sim-to-real/01-what-a-simulator-approximates -q
python3 phases/12-simulation-and-sim-to-real/01-what-a-simulator-approximates/code/main.py
```

## 실제 도구로 보기

MuJoCo는 이 효과들을 하나씩 켤 수 있습니다. 일정한 마찰(dry friction), 느린 actuator(모터의 구동 부분), 늦게 들어오는 명령입니다.

출처는 MuJoCo XML reference의 `joint/frictionloss`, `actuator/dyntype`, `actuator/delay`입니다. 2026년 11월 9일에 열어 확인했습니다.

https://mujoco.readthedocs.io/en/stable/XMLreference.html

## 결과물

`outputs/skill-sim-gap-ranking.md`는 빠진 효과 가운데 무엇을 먼저 넣을지 순위를 매기는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 차이 세 개가 0.1, -0.1, 0.5 rad입니다. RMS error는 얼마일까요?
2. 모터 지연을 빼면 각도가 0.042 rad 벗어납니다. 팔의 길이가 1 m이면 팔 끝은 얼마나 벗어날까요?
3. `code/main.py`에서 `delay=0.02`를 `delay=0.1`로 바꾸세요. 센서가 훨씬 늦어집니다. 마찰의 비용이 여전히 가장 클까요?

<details><summary>정답</summary>

1. (0.01 + 0.01 + 0.25) / 3 = 0.09이고 제곱근은 0.3 rad입니다. 큰 차이 하나가 거의 다 정합니다.
2. 0.042 x 1 = 0.042 m이고 4.2 cm입니다.
3. 네, 0.533 rad입니다. 하지만 센서 지연의 비용이 0.029에서 0.142로 커져서 모터 지연보다 큽니다.

사이트 미션: 네. 마찰은 여전히 0.467 rad이고 나머지는 0.045와 0.030입니다.

</details>
