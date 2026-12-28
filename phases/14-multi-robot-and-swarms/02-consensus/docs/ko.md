# 합의 (Consensus)

> 이웃과만 이야기하는 로봇들이 숫자 하나에 합의하는 법과 합의가 느려지는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

장난감 자동차 여덟 대가 저마다 다른 방향을 보고 있고 각 자동차는 이웃만 볼 수 있어요. 매 tick마다 자동차는 보이는 이웃의 방향 쪽으로 조금씩 돌아요. 무리의 평균 방향은 변하지 않아요.

이웃의 사슬로 이어진 자동차들은 그 평균 방향에 모여요. 서로 이어지지 않은 무리는 각자 자기 평균에 모여요. 한 번에 너무 크게 돌면 지나쳐요.

## 핵심 용어

- **Consensus**: 로봇들이 이웃과만 통신해서 값 하나에 합의하는 것입니다.
- **Neighbour table (`L`)**: 어느 로봇끼리 통신할 수 있는지 적어 둔 표입니다. 정식 이름은 graph Laplacian입니다.
- **Agreement speed (`lambda2`)**: 이웃 표에서 읽어 낸 수 하나로, 로봇들이 얼마나 빨리 합의하는지를 정합니다.
- **Step size (`eps`)**: tick마다 이웃 쪽으로 움직이는 크기입니다.

## 문제

로봇 여덟 대가 같은 것을 각자 다른 오차로 재는데 각자 가까운 몇 대의 소리만 들을 수 있습니다. 모두가 그룹 평균에 이르러야 합니다.

## 개념

한 자동차의 방향이 7입니다. 두 이웃의 방향은 2와 0입니다. step size는 0.05입니다.

```text
차이      (2 - 7) + (0 - 7) = -12
한 걸음   0.05 x -12        = -0.6
새 방향   7 - 0.6           = 6.4
```

모든 자동차가 동시에 이렇게 합니다. 평균은 왜 그대로일까요? step size가 0.25인 두 대를 보세요.

```text
tick     A      B      평균
0        7      3      5
1        6      4      5
2        5.5    4.5    5
```

A가 내놓은 만큼 B가 얻습니다. 둘은 5에서 만납니다.

연결이 많으면 소식이 빨리 퍼집니다. 고리(ring)로 선 여덟 대는 합의에 281 tick이 걸리고 모두가 모두를 보면 19 tick입니다. 갈라진 두 무리는 끝까지 합의하지 못합니다.

![로봇 하나가 매 tick 이웃의 평균 쪽으로 한 걸음 가는 그림](../assets/diagram-consensus-update.png)

*번호를 따라가세요. 파랑은 이웃 보기(See neighbours)이고 보라는 차이(Differences)와 작은 한 걸음(Small step)입니다. 초록은 새 방향(New value)입니다.*

![mode 감쇠](../assets/diagram-consensus-modes.png)

*왼쪽 빨강은 줄여야 할 차이(Gap to the average)입니다. 한 tick 뒤에 남는 차이가 노란 고리(Ring)는 97%, 초록 모두 연결(Complete)은 60%입니다. 오른쪽 빨강인 두 무리(Two groups)는 줄지 않습니다.*

![세 연결망](../assets/fig-consensus-states.png)

*색깔 선 하나가 자동차 한 대이고 점선은 처음 평균(initial average)입니다. 고리(Ring)는 느리고 모두 연결(Complete)은 빠르고 두 무리(Two groups)는 답이 둘입니다.*

![감쇠 속도](../assets/fig-rate-vs-lambda2.png)

*색은 네 가지 연결망(ring, complete, path, star)입니다. 모두 한 선 위에 놓이므로 `lambda2`가 속도를 정합니다.*

[![자동차 클립](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록은 위 계산의 자동차이고 파랑은 두 이웃입니다. 호박색 화살표는 방향이고 짙은 화살표는 초록 자동차의 처음 방향입니다.*

<details><summary>The math (optional)</summary>

한 tick은 `x <- (I - eps L) x`입니다. 가장 느린 불일치는 tick마다 `1 - eps * lambda2`배로 줄어듭니다. 고리(`lambda2` 0.586)는 0.97이고 모두 연결(8)은 0.6입니다. `eps`와 가장 큰 고윳값 `lambda_max`의 곱이 2를 넘으면 방향이 끝없이 커집니다.

</details>

## 만들기

```python
# ring(4) -> each robot is linked to the one before and the one after
def ring(n) -> np.ndarray:
    A = np.zeros((n, n))
    for i in range(n):
        A[i, (i + 1) % n] = A[(i + 1) % n, i] = 1
    return A

# first row for ring(4): [2, -1, 0, -1], two neighbours counted, each marked -1
def laplacian(A) -> np.ndarray:
    return np.diag(A.sum(axis=1)) - A

# ring of 8 -> 0.586, everyone linked -> 8, two separate groups -> 0
def lambda2(L) -> float:
    return float(np.linalg.eigvalsh(L)[1])

# two linked cars [7, 3] with eps 0.25 -> [6, 4], then [5.5, 4.5]
def run(x0, A, eps, steps) -> np.ndarray:
    M = np.eye(len(A)) - eps * laplacian(A)
    out = [np.asarray(x0, float)]
    for _ in range(steps):
        out.append(M @ out[-1])     # every robot steps at once
    return np.array(out)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/14-multi-robot-and-swarms/02-consensus -q
python3 phases/14-multi-robot-and-swarms/02-consensus/code/main.py
```

## 실제 도구로 보기

파이썬 수학 라이브러리인 NumPy의 `numpy.linalg.eigvalsh`로 `lambda2`를 대조해 보세요.

출처는 Wikipedia의 Algebraic connectivity 문서입니다(2026년 11월 9일 확인). 연결망이 이어져 있을 때만 `lambda2`가 0보다 큽니다.

## 결과물

`outputs/skill-consensus.md`는 그래프와 step 크기를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 한 자동차의 방향이 4이고 이웃은 -1과 1입니다. step size가 0.05일 때 한 tick 뒤의 방향은 얼마일까요?
2. 7과 3인 두 자동차가 step size 1을 씁니다. 어떻게 될까요?
3. `code/main.py`에서 `A, 0.05)`를 `A, 0.1)`로 바꾸세요. 이제 몇 tick이 걸릴까요?

<details><summary>정답</summary>

1. 4 + 0.05 x (-5 - 3) = 3.6입니다.
2. 서로 바뀝니다. 3과 7이 되고 다시 7과 3이 되고 끝없이 되풀이합니다.
3. 고리는 281이 아니라 139이고 모두 연결은 19가 아니라 6입니다.

사이트 미션: 모두 연결된 쪽입니다. 0.3 x 8 = 2.4가 2를 넘습니다. 고리는 0.3 x 4 = 1.2라서 44 tick에 합의합니다.

</details>
