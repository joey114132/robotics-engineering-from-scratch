# Multimodal 시연과 Action Chunk

> 서로 다른 좋은 답 두 개로 배운 로봇이 나쁜 중간 답을 고르는 이유와 하나를 고르게 하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 13/01 모방, 13/02 복제의 함정   **시간:** 약 15분

## 쉽게 말하면

녹화한 예시 주행의 절반은 로버를 기둥의 왼쪽으로 보내고 나머지 절반은 오른쪽으로 보내요. 둘 다 잘 통하지만 평균하면 기둥 정면으로 가요.

chunk는 시연 하나에서 그대로 가져온 앞으로의 몇 걸음이라서 로버가 한쪽을 골라 끝까지 가요. chunk가 겹치는 곳에서는 이전 계획과 새 계획이 섞여요. 새 chunk가 반대쪽으로 향하면 섞인 결과가 기둥 정면으로 가요.

## 핵심 용어

- **Multimodal**: 서로 다른 정답이 여럿 있는 것입니다. 각 정답을 mode라고 부릅니다.
- **Mean policy**: 가까운 시연의 움직임을 평균하는 규칙입니다.
- **Action chunk**: 앞으로의 몇 개 행동을 한꺼번에 고른 짧은 묶음입니다.
- **Sampler**: 평균 대신 시연 하나를 무작위로 고르는 방식입니다.
- **Wobble (jitter)**: 스텝마다 행동이 바뀌는 크기입니다. 크면 흔들려 보입니다.

## 문제

왼쪽 시연과 오른쪽 시연을 평균하면 로버가 기둥으로 달려갑니다.

## 개념

한 시연은 왼쪽으로 0.054, 거울처럼 뒤집은 시연은 오른쪽으로 0.054만큼 움직입니다. 평균은 0이고 기둥으로 곧장 갑니다. 그래서 평균하지 않고 시연 하나를 고릅니다.

걸음마다 다시 고르면 흔들립니다. 그래서 로버는 8걸음짜리 chunk를 따라 하고 새 chunk는 4걸음마다 시작합니다. 두 chunk가 겹치는 동안 새 chunk의 몫이 커집니다. 옛 계획은 왼쪽으로 0.05씩 갑니다.

```text
새 chunk의 몫          0.2   0.4   0.6   0.8
새것이 반대쪽이면      0.03  0.01 -0.01 -0.03
새것이 같은 쪽이면     0.05  0.05  0.05  0.05
```

반대쪽 chunk와 섞으면 모두 더해 0이고 다시 기둥으로 곧장 갑니다. 그래서 새 chunk는 옛 chunk와 맞는 것으로 고릅니다.

![평균할까 하나를 고를까](../assets/diagram-average-or-commit.png)

*빨강은 평균이고 기둥에 부딪힙니다(Hits it). 초록은 한쪽을 고른 것이고 기둥을 비켜 갑니다(Clears it).*

![chunk 겹침](../assets/diagram-chunk-overlap.png)

*번호를 따라가세요. 파랑은 chunk 두 개입니다. 보라는 둘을 섞는 것(weighted average)이고 초록은 둘 다 같은 쪽(same side)이라는 뜻입니다.*

![chunk 부채꼴](../assets/fig-chunk-fan.png)

*왼쪽은 평균(mean policy, 주황)이고 가운데는 표본으로 고른 주행 40번(파랑)입니다. 오른쪽에서 chunk가 길수록 흔들림(jitter, 파랑)은 줄고 기둥을 비켜 간 비율(clear of disc, 주황)은 늘어납니다.*

[![한 걸음씩과 chunk](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑 로버는 걸음마다 다시 골라 흔들립니다. 초록 로버는 chunk를 따라 매끄럽게 갑니다.*

<details><summary>The math (optional)</summary>

시연의 무게는 로버와의 거리 제곱이 클수록 줄어듭니다(기준 `SIGMA`). 이미 계획한 걸음인 `prefix`와 chunk의 차이 제곱이 클수록 또 줄어듭니다(기준 `SIGMA_A`). `SIGMA_A`가 작으면 새 chunk는 옛 계획과 가깝게 맞아야 합니다.

</details>

## 만들기

```python
# at the start with H=8 -> the next 8 moves of one demonstration, left or right
def sample_chunk(P, A, x, H, rng, prefix=None):
    j = ((P[:, :-1] - x) ** 2).sum(2).argmin(1)                       # nearest spot on each demo
    pad = np.concatenate([A, np.zeros((len(A), H, 2))], 1)
    chunks = np.array([pad[d, j[d]:j[d] + H] for d in range(len(P))])
    logw = -((P[np.arange(len(P)), j] - x) ** 2).sum(1) / (2 * SIGMA**2)
    if prefix is not None:                                            # must agree with the old plan
        logw -= ((chunks[:, :len(prefix)] - prefix) ** 2).sum((1, 2)) / (2 * SIGMA_A**2)
    w = np.exp(logw - logw.max())
    return chunks[rng.choice(len(P), p=w / w.sum())]                  # pick one, never average

# H=8, overlap=4 -> a new chunk every 4 steps, the new one's share is 0.2, 0.4, 0.6, 0.8, then 1
def rollout_chunks(P, A, x0, H, overlap, rng, steps=60):
    x, path, stride, new = np.array(x0, float), [np.array(x0, float)], H - overlap, None
    for t in range(steps):
        if t % stride == 0:
            old, new, t1 = new, sample_chunk(P, A, x, H, rng, None if new is None else new[stride:]), t
        k = t - t1
        w = (k + 1) / (overlap + 1) if old is not None and k < overlap else 1.0
        a = w * new[k] + (1 - w) * old[k + stride] if w < 1 else new[k]
        x = x + a
        path.append(x)
    return np.array(path)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/06-multimodal-demos-and-action-chunks -q
python3 phases/13-learning-for-robots/06-multimodal-demos-and-action-chunks/code/main.py
```

## 실제 도구로 보기

실제 로봇은 chunk 전체를 출력하는 신경망(학습 프로그램)을 씁니다. chunk가 길수록 반응이 늦습니다.

출처(초록을 2026년 11월 10일에 열어 봤습니다): Zhao 외, arXiv:2304.13705; Chi 외, arXiv:2303.04137.

## 결과물

`outputs/skill-multimodal-demo-check.md`는 mean policy가 뭉개 버릴 mode를 찾는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 시연 다섯 개는 +0.06, 하나는 -0.06으로 움직입니다. 평균은 얼마일까요? 여전히 0일까요?
2. 새 chunk가 4걸음마다 시작합니다. 40걸음 동안 몇 개가 시작할까요?
3. `code/main.py`에서 `0.3, 0.15, 0.01, 40`을 `0.3, 0.15, 0.2, 40`으로 바꾸세요. chunk끼리 어긋나도 됩니다. chunk 주행 50번 가운데 몇 번이 기둥에 부딪힐까요?

<details><summary>정답</summary>

1. (5 x 0.06 - 0.06) / 6 = 0.04입니다. 0이 아니고 시연이 많은 쪽으로 기웁니다. 반반으로 갈릴 때가 위험합니다.
2. 40 / 4 = 10개입니다.
3. 두 번입니다. clear가 1.00에서 0.96으로 떨어집니다.

사이트 미션: 조금 내려갑니다. 0.0108에서 0.0099가 됩니다. chunk가 길면 계획을 덜 자주 바꿉니다.

</details>
