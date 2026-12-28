# 파지 품질 (Grasp Quality)

> 로봇 손의 쥐기가 버틸지, 여유가 얼마나 되는지 판단하는 방법을 알아봅니다.

**유형:** 만들기   **선수 지식:** 11/01 접촉 모델   **시간:** 약 15분

## 쉽게 말하면

grasp quality는 손끝이 밀림과 비틀림을 모두 버틸 수 있는지 봐요. 작은 상자의 양옆을 손끝으로 집어 보세요. 한쪽 손가락을 위로 옮기면 아무리 세게 눌러도 안쪽으로 미는 힘이 상자를 비틀어요.

면 사이의 달라붙는 힘인 friction 덕분에 손끝은 옆으로도 힘을 낼 수 있지만 상한이 있어요. 미는 힘이 바깥에서 오는 어떤 밀기나 비틀림도 상쇄하지 못하면 force closure가 없어요.

## 핵심 용어

- **Wrench**: 밀기와 비틀기를 함께 묶은 것입니다. 2차원에서는 세 숫자, 즉 좌우로 미는 힘, 위아래로 미는 힘, 비틀림입니다.
- **Friction cone**: 손끝이 미끄러지지 않고 낼 수 있는 모든 힘입니다.
- **Convex hull**: 점들의 집합을 팽팽하게 감싼 껍질입니다.
- **Force closure**: 접촉이 바깥에서 오는 어떤 밀기나 비틀림도 버틸 수 있는 상태입니다.
- **Epsilon**: 쥐기가 실패에서 얼마나 떨어져 있는지입니다. 0이면 실패합니다.


## 문제

손가락 두 개로 상자를 집었다고 상상해 보세요. 한 손가락을 위로 밀어 올리면 두 손가락이 여전히 쥐고 있는데도 상자가 비틀려 빠집니다.

## 개념

손가락 두 개가 너비 2인 상자를 10 N씩 쥡니다. 오른쪽 손가락이 0.4 높아서 쥐는 힘 자체가 상자를 비틉니다. 마찰(0.3)은 반대로 비틉니다.

```text
쥐는 힘의 비틀림:      10 x 0.4 = 4
마찰, 손가락마다:      0.3 x 10 = 3 N
가운데에서 1 떨어진 손가락 두 개의 비틀림:
                       2 x 3 x 1 = 6
4가 6보다 작음: 버팀
```

0.8 높으면 비틀림이 8이고 6보다 커서 상자가 돕니다. 더 세게 쥐어도 소용없습니다. 20 N이면 16 대 12입니다.

[![올라가는 jaw](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑은 집게이고 빨강은 상자를 비트는 힘입니다. 옅은 호박색 표시는 한계인 0.6이고 이것을 넘으면 상자가 돕니다.*

어떤 쥐기든 프로그램은 손가락이 낼 수 있는 밀기와 비틀기를 모두 모아 껍질로 감쌉니다. 0이 그 안에 있으면 어떤 하중도 상쇄할 수 있습니다.

![손가락 끝 접촉에서 closure 검사까지의 과정](../assets/diagram-closure-pipeline.png)

*번호를 따라가세요. 파랑은 손가락 끝(Fingertip point)이고 노랑은 가장 비스듬한 밀기 두 개(Friction cone edges)입니다. 보라는 여기에 비틀림을 더한 것(wrenches)이고 회색은 감싼 껍질(Convex hull)입니다. 빨강은 0이 안에 있는지(Origin inside the hull?) 묻고 초록은 버티는 것(Closure)입니다.*

![마찰이 없으면 손가락 두 개가 비틂을 버티지 못하는 그림](../assets/diagram-friction-needed.png)

*빨강은 마찰이 없을 때(mu = 0)이고 비틀림을 막지 못합니다(unresisted). 초록은 마찰이 있을 때(mu > 0)이고 밀기와 비틀림을 모두 버팁니다.*

![버티는 파지는 파랑, 못 버티는 파지는 주황으로 모은 그림](../assets/fig-grasp-gallery.png)

*파랑은 버티는 쥐기(closes)이고 주황은 못 버티는 쥐기(no closure)입니다. 부채꼴은 가능한 밀기입니다.*

![jaw 어긋남이 커질수록 파지 품질이 0으로 줄어드는 그래프](../assets/fig-epsilon-vs-offset.png)

*주황, 파랑, 회색은 마찰 0.2, 0.4, 0.6입니다. 가로축은 손가락의 높이 차이(vertical offset)이고 세로축은 여유인 epsilon입니다. 점선에서 여유가 0이 됩니다.*

<details><summary>The math (optional)</summary>

상자 너비가 `w`이면 `offset < mu w`일 때 버팁니다. 여기서는 0.3 x 2 = 0.6입니다. Epsilon은 0에서 convex hull의 가장 가까운 면까지의 거리이고 밀기의 크기를 1로 맞추어 계산합니다.

</details>

## 만들기

```python
# finger at (1, 0.4) pushing left, mu 0.3 -> its two extreme pushes: (-1, 0.3, 0.7) and (-1, -0.3, 0.1)
def contact_wrenches(points, normals, mu, rho=1.0):
    W = []
    for p, n in zip(np.asarray(points, float), np.asarray(normals, float)):
        n = n / np.linalg.norm(n)
        t = np.array([-n[1], n[0]])
        for s in (-1, 1):
            f = n + s * mu * t                                      # push in, plus friction one way or the other
            W.append([f[0], f[1], (p[0] * f[1] - p[1] * f[0]) / rho])  # left-right, up-down, twist
    return np.array(W)

# right finger 0.4 higher -> 0.067, 0.8 higher -> 0
def epsilon(W, tol=1e-9):
    W = np.asarray(W, float)
    if np.linalg.matrix_rank(W - W[0]) < 3:          # flat wrapping: nothing inside
        return 0.0
    h = []
    for i, j, k in itertools.combinations(range(len(W)), 3):
        n = np.cross(W[j] - W[i], W[k] - W[i])       # a plane through three of the points
        if np.linalg.norm(n) < tol:
            continue
        n = n / np.linalg.norm(n)
        d = n @ W[i]
        side = W @ n - d
        if np.all(side <= tol):                      # all points on one side: it is a face of the wrapping
            h.append(d)
        elif np.all(side >= -tol):
            h.append(-d)
    return float(max(min(h), 0.0)) if h else 0.0     # distance from zero to the nearest face
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/11-contact-and-manipulation/03-grasp-quality -q
python3 phases/11-contact-and-manipulation/03-grasp-quality/code/main.py
```

## 실제 도구로 보기

SciPy로 같은 closure 검사를 다른 방법으로 해 보고 결과를 비교하세요.

출처: Lynch와 Park, *Modern Robotics*, 2017년 5월 preprint, 12.2.3절(2026년 11월 9일 열람).

## 결과물

`outputs/skill-grasp-closure-check.md`는 쥐기가 버티는지와 여유가 얼마나 있는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 마찰이 0.5이고 손가락이 0.9 높습니다. 너비 2인 상자가 버틸까요?
2. 너비 4인 상자의 마찰이 0.3입니다. 한 손가락이 얼마까지 높아도 될까요?
3. `code/main.py`에서 `(0.0, 0.4, 0.8)`을 `(0.5, 0.6, 0.7)`로 바꾸세요. 어느 쥐기가 버틸까요?

<details><summary>정답</summary>

1. 네. 한계는 0.5 x 2 = 1.0입니다.
2. 0.3 x 4 = 1.2보다 작아야 합니다. 상자가 넓으면 마찰의 지렛대가 길어집니다.
3. 0.5만 버티고 epsilon은 0.033입니다. 0.6에서는 정확히 0입니다.

사이트 미션: 셋 다 버팁니다. 한계가 1.2가 되었고 여유는 0.39, 0.25, 0.12입니다.

</details>
