# 도메인 무작위화 (Domain Randomisation)

> 조금씩 다른 여러 로봇에서 잘 돌도록 로봇의 controller(모터를 움직이는 프로그램)를 튜닝하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 12/03 System Identification   **시간:** 약 15분

## 쉽게 말하면

같은 조립 라인에서 나온 팔인데도 똑같은 팔은 하나도 없어요. 평균 팔에서 맞춘 gain(controller가 얼마나 세게 밀고 브레이크를 거는지)은 여유가 없어서 일부 팔은 목표를 지나쳐 버려요.

domain randomisation은 조금씩 다른 시뮬레이션 팔 여러 개에 걸쳐 gain을 맞춰요. 범위가 좁으면 실제 차이를 놓쳐요. 넓으면 느린 gain이 나와요.

## 핵심 용어

- **Domain randomisation**: 수치를 무작위로 바꾼 여러 시뮬레이션 로봇에 걸쳐 controller를 튜닝하는 방법입니다.
- **PD controller**: 팔이 목표에서 얼마나 벗어났고 얼마나 빨리 움직이는지로 모터의 힘을 정하는 프로그램입니다.
- **Gains**: controller가 얼마나 세게 밀고 브레이크를 걸지 정하는 두 수입니다.
- **Width (`w`)**: 각 수치를 바꿀 수 있는 폭을 원래 값에 대한 비율로 나타낸 것입니다.
- **Settling**: 목표 가까이에 머무는 것입니다.

## 문제

controller가 시뮬레이션 팔에서는 잘 돌고 실제 팔에서는 실패합니다. 실제 팔이 조금 더 무겁고 뻑뻑하고 느리기 때문입니다. 시뮬레이터를 무작위로 흔들어 대비할 수 있지만 얼마나 넓게 흔들지가 문제입니다.

## 개념

기본 팔, 30% 가벼운 팔, 30% 무거운 팔을 1 rad 목표까지 한 번 움직이게 합니다. 0.8초 안에 멈추고 1.05 rad를 넘지 않으면 합격입니다. 합격한 팔의 비용은 멈추는 데 걸린 시간이고 실패한 팔의 비용은 2초입니다.

```text
팔          gain A         gain B
가벼운 팔   0.50           0.53
기본 팔     0.40           0.58
무거운 팔   2.00 (실패)    0.46
평균        0.97           0.52
```

gain A는 기본 팔 하나에만 맞춘 값입니다. 기본 팔에서는 이기지만 무거운 팔은 1.1 rad까지 지나칩니다. gain B는 여러 팔에 걸쳐 맞춘 값이고 평균에서 이깁니다.

![테스트 루프](../assets/diagram-dr-loop.png)

*번호를 따라가세요. 파랑은 폭 고르기(Pick a width w), 노랑은 서로 다른 팔들(N different arms)입니다. 보라는 모든 팔에 같은 gain을 쓰는 것(Same fixed PD gains)이고 초록은 성적(Success rate, mean cost)입니다.*

![너무 좁거나 알맞거나 너무 넓은 randomisation 범위](../assets/diagram-dr-widths.png)

*빨강은 너무 좁은 범위(narrower)이고 실제 팔에서 실패합니다. 초록은 알맞은 범위(matches)이고 믿을 만하고 빠릅니다. 노랑은 너무 넓은 범위(far wider)이고 믿을 만하지만 느립니다.*

![폭 결과](../assets/fig-dr-width.png)

*왼쪽은 평균 팔에 맞춘 gain(주황), 폭 0.3에 맞춘 gain(파랑), 폭 0.6에 맞춘 gain(초록)의 성공률(success rate)입니다. 오른쪽은 평균 비용(mean cost)이고 실제 차이(점선)인 0.3에서 가장 낮습니다.*

[![같은 팔 12개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록 팔은 폭 0.3에 맞춘 gain을 쓰고 파랑 팔은 폭 0.6에 맞춘 gain을 씁니다. 팔이 멈추면 흰 램프가 켜집니다. 초록이 먼저 켜집니다.*

<details><summary>The math (optional)</summary>

모든 수치에 `1 + w * U`를 곱하고 `U`는 -1과 1 사이의 무작위 수입니다. `tune()`은 `kp`와 `kd`의 짝을 18 x 18개 모두 해 보고 평균 비용이 가장 낮은 것을 고릅니다. 시험용 팔 300개에서 폭 0.3에 맞춘 gain의 평균 비용은 0.53초입니다. 폭 0.6에 맞춘 gain은 0.59초입니다.

</details>

## 만들기

```python
# width 0.3, plain inertia (heaviness) 0.05 -> random values from 0.035 to 0.065
def sample(width, n, rng) -> dict:
    return {k: v * (1 + width * rng.uniform(-1, 1, n)) for k, v in NOM.items()}

# one column of angles per arm -> passed or not, and the settling time
def score(q):
    out = np.abs(q - REF) > BAND                                    # further than 0.05 rad from the target
    settle = (len(q) - np.argmax(out[::-1], 0)) * DT * out.any(0)   # the last moment it was outside
    return (settle <= SETTLE) & (q.max(0) < OVERSHOOT), settle

# evaluate(4.508, 0.705, 0.3, 300, 7) -> about (0.57, 1.10): 57% pass, mean cost 1.10 s
def evaluate(kp, kd, width, n, seed):
    ok, st = score(simulate(sample(width, n, np.random.default_rng(seed)), np.full(n, kp), np.full(n, kd)))
    return float(ok.mean()), float(np.where(ok, st, FAIL).mean())

# tune(0.3, 40, 1) -> about (7.7, 1.35): the pair of gains with the lowest mean cost on 40 random arms
def tune(width, n, seed, kps=KPS, kds=KDS):
    kp, kd = (g.ravel() for g in np.meshgrid(kps, kds, indexing="ij"))
    P = sample(width, n, np.random.default_rng(seed))
    ok, st = score(simulate({k: np.tile(v, len(kp)) for k, v in P.items()}, np.repeat(kp, n), np.repeat(kd, n)))
    cost = np.where(ok, st, FAIL).reshape(len(kp), n).mean(1)
    return float(kp[cost.argmin()]), float(kd[cost.argmin()])
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/12-simulation-and-sim-to-real/04-domain-randomisation -q
python3 phases/12-simulation-and-sim-to-real/04-domain-randomisation/code/main.py
```

## 실제 도구로 보기

MuJoCo에서는 실행마다 팔의 질량, 감쇠, 마찰에 수를 곱해서 바꿀 수 있습니다.

출처: MuJoCo 3.11.0 Python binding(2026년 11월 9일).

## 결과물

`outputs/skill-randomisation-range.md`는 randomisation 범위를 고르고 확인하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 팔의 마찰이 0.05이고 폭이 0.2입니다. 가장 작은 마찰과 가장 큰 마찰은 얼마일까요?
2. 팔이 세 개 있습니다. 둘은 0.5초와 0.6초에 멈추고 하나는 실패해서 2초로 칩니다. 평균 비용은 얼마일까요?
3. `code/main.py`에서 `kd, 0.3, 300, 7)`을 `kd, 0.6, 300, 7)`로 바꾸세요. 시험용 팔들의 차이가 두 배로 커집니다. (출력되는 글자는 그대로 0.3입니다.) 이제 어느 gain이 이길까요?

<details><summary>정답</summary>

1. 0.05 x 0.8 = 0.04와 0.05 x 1.2 = 0.06입니다.
2. (0.5 + 0.6 + 2) / 3 = 1.03초입니다.
3. 폭 0.6에 맞춘 gain입니다. 0.91이고 0.3에 맞춘 것은 0.74, 평균 팔에 맞춘 것은 0.48입니다. 폭은 실제 차이에 맞춥니다.

사이트 미션: 낫습니다. 0.15로 튜닝하면 0.88이고 0.0으로 튜닝하면 0.57뿐입니다. 0.3으로 튜닝하면 0.99입니다.

</details>
