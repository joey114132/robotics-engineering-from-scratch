# 조립에서의 compliance (Compliance in Assembly)

> 딱딱한 로봇의 peg가 꼭 맞는 구멍에서 jam되는 이유와 부드러운 손목이면 peg가 미끄러져 들어가는 이유를 알아봅니다.

**유형:** 만들기   **선수 지식:** 11/01 접촉 모델   **시간:** 약 15분

## 쉽게 말하면

로봇 팔이 가느다란 peg를 꼭 맞는 구멍에 밀어 넣어요. peg의 윗부분은 중심에서 조금 벗어난 채 잡혀 있고 깊이 들어갈수록 벽이 peg를 덜 기울게 해요.

딱딱한 손목은 비켜 주지 않아서 peg가 끼고 friction이 커져 결국 미는 힘을 이겨요. 비켜 주는 손목(compliance)은 peg가 미끄러져 들어가게 해 줘요.

## 핵심 용어

- **Compliance**: 위치를 딱딱하게 고집하지 않고 힘을 받으면 비켜 주는 성질입니다.
- **Jam**: 벽의 마찰이 미는 힘을 버텨서 peg가 멈추는 상태입니다.
- **Stiffness (`kx`)**: 손목이 옆으로 1 m 늘어났을 때 드는 옆힘입니다.

- **Chamfer**: peg가 들어가도록 안내하는 비스듬한 구멍 모서리입니다.

## 문제

로봇이 peg를 꼭 맞는 구멍에 밀어 넣는데 위치가 1 mm 이하로 어긋나 있다고 상상해 보세요. peg가 중간에서 멈추고 미는 힘을 두 배로 해도 조금 더 들어갔다가 다시 멈춥니다.

## 개념

구멍의 여유가 1 mm라서 peg는 1 mm를 깊이로 나눈 만큼만 기울 수 있습니다. 깊이 들어갈수록 곧게 서야 합니다.

```text
깊이 20 mm:    1 / 20   = 0.050
깊이 33 mm:    1 / 33   = 0.030
깊이 34.6 mm:  1 / 34.6 = 0.0289
```

뻣뻣한 손목은 peg를 0.030만큼 기울여 잡고 있습니다. 33 mm를 넘으면 구멍 모서리가 peg에 걸려 더 곧게 세웁니다. 그러면 50 mm 위에 있는 peg의 꼭대기가 옆으로 밀립니다.

```text
(0.030 - 0.0289) x 50 mm = 약 0.06 mm

뻣뻣한 손목: 100000 N/m x 0.00006 m = 6 N
부드러운 손목: 1000 N/m x 0.00006 m = 0.06 N
```

이제 뻣뻣한 손목은 미는 힘 5 N보다 세게 벽을 누릅니다. 마찰이 peg를 붙잡습니다. 모서리에 걸린 뒤 1.4 mm만 더 들어가고 끼었습니다. 마찰이 없으면 끼지 않습니다.

![뻣뻣한 wrist가 peg를 끼이게 하는 과정](../assets/diagram-jam-chain.png)

*번호를 따라가세요. 노랑은 1 mm 어긋난 것(1 mm off)이고 보라는 손목이 고집하는 것(Stiff wrist holds)입니다. 빨강은 기울 여유가 줄고(allows less lean) 모서리에 걸려(Edge catches) 끼는 것(JAM)입니다.*

![부드러운 wrist가 비켜 주어 peg가 들어가는 모습](../assets/diagram-comply.png)

*빨강은 뻣뻣한 손목(Stiff wrist)이고 벽을 8.2 N까지 누릅니다. 초록은 부드러운 손목(Soft wrist)이고 1.2 N까지만 눌러서 들어갑니다(goes in).*

[![손목 두 개](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑은 뻣뻣한 손목이고 중간에 끼었습니다. 초록은 부드러운 손목이고 끝까지 들어갑니다. 빨간 화살표는 손목이 옆으로 미는 힘입니다.*

![jam 지도](../assets/fig-jam-map.png)

*주황은 끼는 곳(jams)이고 파랑은 들어가는 곳(inserts)입니다. 오른쪽으로 갈수록 뻣뻣하고(stiffness) 위로 갈수록 많이 어긋납니다(offset). 둘 다 큰 구석이 나쁩니다.*

![edge가 peg에 걸리면 뻣뻣한 wrist의 벽 힘이 커지는 그래프](../assets/fig-contact-forces.png)

*주황은 뻣뻣한 손목, 회색은 중간, 파랑은 부드러운 손목입니다. 엑스 표시는 끼인 곳(jam)입니다.*

<details><summary>The math (optional)</summary>

옆힘은 손목이 원하는 자리에서 벗어난 거리에 `kx`를 곱한 값입니다. 두 friction cone 안의 밀기가 손목의 밀기와 비틀기를 상쇄할 수 있으면 끼인 것입니다.

</details>

## 만들기

```python
# True when friction at the two touching points can hold the wrist's push and twist
def jammed(wr, edges):
    for idx in itertools.combinations(range(len(edges)), 3):
        A = edges[list(idx)].T
        if abs(np.linalg.det(A)) > 1e-12 and (np.linalg.solve(A, -wr) >= -1e-9).all():
            return True
    return False

# kx 1e5 -> jam at 0.0346 m,  kx 1e3 -> jam None: it goes in
def insert(p, dz=1e-4):
    th_free, zt, out = free_tilt(p), 2 * p["h"] / np.tan(p["alpha"]), {k: [] for k in ("zt", "N1", "N2", "Fx")}
    done = lambda jam: dict({k: np.array(v) for k, v in out.items()}, jam=jam, th_free=th_free)
    while zt < 0.9 * p["L"]:                                # push the tip down, 0.1 mm at a time
        th, wr, edges, c1, c2 = wedge(zt, p)                # th: the lean the hole allows here
        if th > th_free:                                    # more than the wrist wants: only the tip touches
            wr = wrist(th_free, p)
            N1, N2, jam = -wr[0], 0.0, p["push"] <= p["mu"] * -wr[0]
        else:                                               # the edge caught the peg: two walls push
            N2 = -wr[2] / c2[2]
            N1, jam = -wr[0] - N2 * c2[0], jammed(wr, edges)
        if jam:
            return done(zt)
        for k, v in zip(out, (zt, N1, N2, wr[0])):
            out[k].append(v)
        zt += dz
    return done(None)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/04-compliance-in-assembly -q
python3 phases/11-contact-and-manipulation/04-compliance-in-assembly/code/main.py
```

## 실제 도구로 보기

실제 작업 셀에서는 옆으로 비켜 주는 손목을 쓰거나 팔이 비켜 주게 하는 소프트웨어를 씁니다. 고른 강성을 jam 지도와 비교해 보세요.

출처: Wikipedia "Remote center compliance"(2026년 11월 9일 열람).

## 결과물

`outputs/skill-assembly-compliance-check.md`는 미는 힘을 조정하기 전에 끼일 위험을 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 구멍의 여유가 1 mm입니다. 깊이 40 mm에서 peg는 얼마나 기울 수 있을까요?
2. 10000 N/m 손목이 0.06 mm 벗어나 있습니다. 옆힘은 얼마일까요?
3. `code/main.py`에서 `push=5.0`을 `push=10.0`으로 바꾸세요. 두 배로 밀면 끼임이 풀릴까요?

<details><summary>정답</summary>

1. 1 / 40 = 0.025입니다.
2. 10000 x 0.00006 = 0.6 N이고 뻣뻣한 손목의 10분의 1입니다.
3. 아닙니다. 뻣뻣한 손목은 34.6 mm가 아니라 36.4 mm에서 낍니다. 부드러운 손목은 도움이 되지만 세게 미는 것은 거의 도움이 되지 않습니다.

사이트 미션: `3e4`도 끼이고 더 깊은 39.1 mm에서 멈춥니다. `1e4`는 들어갑니다.

</details>
