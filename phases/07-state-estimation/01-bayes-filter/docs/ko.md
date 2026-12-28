# 베이즈 필터 (Bayes Filter)

> 바퀴가 미끄러지고 센서가 모호해도 로봇이 자기 위치를 추적하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

로봇이 고리 모양 복도를 돌아요. 바퀴가 미끄러져서 어디 있는지 점점 덜 확실해져요.

각 지점 위에 막대를 세워 보세요. 로봇이 있을 가능성이 클수록 막대가 높아요. "문" 신호가 들어오면 문이 있는 지점의 막대가 올라가요.

## 핵심 용어

- **Belief**: 로봇이 각 장소가 얼마나 그럴듯하다고 믿는지입니다. 장소마다 확률 하나씩입니다.
- **Predict**: 움직임만큼 belief를 밀고 퍼뜨려서 불확실성을 더하는 단계입니다.
- **Update**: 각 장소가 센서 값을 얼마나 잘 설명하는지에 따라 belief의 가중치를 다시 매기는 단계입니다.
- **Prior / posterior**: 센서 값을 보기 전의 belief와 본 뒤의 belief입니다.
- **Likelihood**: 한 장소가 센서 값을 얼마나 잘 설명하는지입니다.
- **Entropy**: 불확실성의 점수입니다. 모든 장소가 똑같이 그럴듯하면 큽니다.

## 문제

로봇이 바퀴 횟수를 세어 복도에서 자기 자리를 찾습니다. 백 걸음 뒤에는 미끄러진 횟수가 추측일 뿐이어서 엉뚱한 문으로 들어가고 "문" 신호 하나는 여러 장소와 들어맞습니다.

## 개념

작은 복도에 칸이 5개 있고 그중 두 칸에 문이 있습니다. 로봇은 어디에 있는지 전혀 몰라서 칸마다 0.2를 줍니다. 센서가 "문"이라고 말하고 10번에 9번 맞습니다.

```text
문 칸:  0.2 x 0.9 = 0.18
벽 칸:  0.2 x 0.1 = 0.02
합:     2 x 0.18 + 3 x 0.02 = 0.42

문 칸:  0.18 / 0.42 = 0.43
벽 칸:  0.02 / 0.42 = 0.05
```

이것이 update입니다. 곱한 다음 합으로 나눠서 막대의 합을 다시 1로 만듭니다.

이제 로봇이 한 칸 굴러갑니다. 바퀴가 미끄러지므로 칸 3에 있던 막대 1이 퍼집니다.

```text
칸 3: 0.05    칸 4: 0.9    칸 5: 0.05
```

이것이 predict입니다. predict는 흐리게 하고 다음 신호가 다시 또렷하게 합니다.

![Bayes filter 한 단계](../assets/diagram-bayes-cycle.png)

*파랑은 지금의 belief(Belief now)입니다. 노랑은 들어오는 것이고 움직임(Move)과 문이나 벽 신호(Door or wall reading)입니다. 보라는 두 단계(Predict, Update)입니다.*

[![자기 칸을 찾는 로버](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록 막대는 belief이고 호박색 벽은 문입니다. 로버가 문을 읽으면 램프가 호박색으로 켜집니다. 마지막에는 로버가 있는 칸에 높은 막대 하나가 섭니다.*

![필터와 dead reckoning](../assets/diagram-bayes-split.png)

*빨강은 움직임만 쓰는 것(Predict only)이고 불확실성이 커집니다(Doubt grows). 초록은 신호도 쓰는 것(Predict + update)이고 belief가 참값 가까이에 있습니다(Belief stays near truth).*

![belief가 한 칸으로 모이는 모습](../assets/fig-belief-sharpening.png)

*왼쪽에서 파랑이 짙을수록 그럴듯한 칸이고 주황 점은 실제 칸(true cell), 삼각형은 문(door)입니다. 오른쪽은 불확실성(entropy)이 가장 큰 값(점선)에서 줄어드는 모습입니다.*

![센서 없는 불확실성](../assets/fig-dead-reckoning.png)

*왼쪽은 움직임만 쓸 때(motion only, 주황)와 신호도 쓸 때(motion + sensor, 파랑)의 불확실성입니다. 오른쪽은 움직일 때마다 퍼짐(variance)이 0.1씩 늘어나는 모습입니다.*

<details><summary>The math (optional)</summary>

update는 베이즈 규칙 `posterior = prior * likelihood / sum`입니다. predict 한 번은 분산을 `0.05 + 0.05 = 0.1`만큼 늘립니다. 불확실성은 `-p ln p`를 모두 더한 entropy입니다. 막대 20개가 같으면 `ln 20`, 약 3이고 막대가 하나뿐이면 0입니다.

</details>

## 만들기

```python
# all belief in cell 3, move 1 -> 0.05 in cell 3, 0.9 in cell 4, 0.05 in cell 5
def predict(bel, move, kernel=KERNEL):
    return sum(p * np.roll(bel, move + k) for k, p in zip((-1, 0, 1), kernel))

# belief 0.2 in all 5 cells, doors in cells 1 and 2, reading 1 (door) -> 0.43, 0.43, 0.05, 0.05, 0.05
def update(bel, z, doors=DOORS, p_hit=P_HIT):
    post = bel * np.where(doors == z, p_hit, 1 - p_hit)
    return post / post.sum()

# one bar of 1 -> 0 (sure), 20 equal bars -> 3.0 (no idea)
def entropy(bel):
    p = bel[bel > 0]
    return float(-(p * np.log(p)).sum())

# a whole drive: move, then read, again and again
def run(doors, zs, moves, use_update=True, bel0=None):
    bel = np.full(len(doors), 1 / len(doors)) if bel0 is None else bel0
    out = [bel]
    for mv, z in zip(moves, zs):
        bel = predict(bel, mv)
        if use_update:
            bel = update(bel, z, doors)
        out.append(bel)
    return np.array(out)
```

코드의 복도는 칸이 20개이고 문이 8개인 고리입니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/07-state-estimation/01-bayes-filter -q
python3 phases/07-state-estimation/01-bayes-filter/code/main.py
```

## 실제 도구로 보기

Nav2(ROS 2의 navigation 패키지)의 AMCL은 같은 belief를 여러 샘플 점으로 저장합니다(particle filter).

출처: Nav2 AMCL README, https://github.com/ros-navigation/navigation2/blob/main/nav2_amcl/README.md (2026년 11월 9일 확인).

## 결과물

`outputs/skill-bayes-filter-check.md`는 로봇의 위치를 찾는 프로그램(localizer)을 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 5칸 복도의 로봇이 가만히 서서 "문"을 한 번 더 읽습니다. 이제 문 칸 하나의 확률은 얼마일까요?
2. 로봇이 아는 칸에서 출발해 신호 없이 30번 움직입니다. 분산은 얼마일까요?
3. `code/main.py`에서 `P_HIT = 0.9`를 `P_HIT = 0.5`로 바꿔서 센서를 동전 던지기로 만드세요. entropy는 어떻게 될까요?

<details><summary>정답</summary>

1. 0.43 x 0.9 = 0.387이고 0.05 x 0.1 = 0.005입니다. 합은 2 x 0.387 + 3 x 0.005 = 0.789이므로 0.387 / 0.789 = 0.49입니다.
2. 30 x 0.1 = 3(칸²)입니다.
3. 2.996 그대로입니다. 모든 막대에 똑같이 0.5를 곱하므로 신호가 아무것도 알려 주지 않습니다.

사이트 미션: 추측은 칸 0이고 실제 칸 12가 아닙니다. entropy는 3.0에서 1.66으로 줄어듭니다(25스텝 뒤에는 1.05).

</details>
