# 작업 배정 (Task Allocation)

> 로봇 팀에 일을 나눠 줘서 전체 이동 거리를 가장 작게 만드는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

장난감 자동차 다섯 대가 바닥에 놓인 서로 다른 패드(표시된 주차 자리)로 한 대씩 가야 해요. 자동차마다 차례로 가장 가까운 빈 패드를 고르면 마지막 자동차에는 바닥 반대편의 패드만 남을 수 있어요.

task allocation은 모든 자동차와 패드 사이의 거리를 비교해요. Hungarian 방법은 전체 거리가 가장 작은 조합을 찾으려고 먼저 정한 짝도 바꿀 수 있어요.

## 핵심 용어

- **Task allocation**: 어느 로봇이 어느 일을 할지 정하는 일입니다.
- **Greedy**: 앞을 내다보지 않고 지금 가장 좋아 보이는 것을 고르는 방식입니다.
- **Assignment**: 로봇과 일을 하나씩 짝짓는 것입니다. 일보다 로봇이 많으면 거리가 0인 가짜 일을 더합니다.
- **Cost matrix `C`**: 로봇마다 일까지 얼마나 먼지 적은 표입니다.
- **Hungarian method**: 전체 거리가 가장 낮은 배정을 차근차근 찾는 방법입니다. 테스트는 모든 짝짓기를 해 본 결과나 SciPy와 대조합니다.

## 문제

창고에 로봇 열 대와 물건을 집는 지점 열 곳이 있습니다. 로봇마다 차례로 가장 가까운 빈 지점을 잡으면 마지막 로봇은 바닥 전체를 가로질러야 할 수 있습니다.

## 개념

자동차 다섯 대와 패드 다섯 개가 있습니다. 1번과 2번 자동차는 어느 쪽이든 패드 2와 4로 갑니다. 나머지 세 대가 결과를 가릅니다.

```text
미터      패드 1  패드 3  패드 5
3번 차    0.65    0.69    1.53
4번 차    0.52    1.43    1.14
5번 차    2.36    2.22    0.77
```

greedy는 차례대로 고릅니다. 3번이 패드 1을 가져갑니다. 4번도 패드 1이 가장 가깝지만 이미 찼으므로 패드 5로 갑니다. 5번에게는 패드 3만 남습니다.

```text
greedy   0.65 + 1.14 + 2.22 = 4.01 m
최적     0.69 + 0.52 + 0.77 = 1.98 m
```

3번이 4 cm를 양보하면 나머지가 약 2 m를 아낍니다. Hungarian method는 앞서 지은 짝을 되돌릴 수 있습니다. 1번과 2번까지 더하면 합계는 5.3 m와 3.3 m입니다.

![greedy 함정](../assets/diagram-greedy-trap.png)

*번호를 따라가세요. 파랑은 가장 가까운 빈 패드 고르기(nearest free pad)이고 노랑은 4번이 패드 5를 잡는 것(Car 4 takes pad 5)입니다. 빨강은 5번이 치르는 대가(a far pad)입니다.*

![최적 배정의 아이디어](../assets/diagram-optimal-idea.png)

*번호를 따라가세요. 파랑은 거리 표(Distance table)입니다. 보라는 가격을 조정하고(prices) 짝을 바꾸는 것(Flip matches)입니다. 초록은 가장 작은 합계(minimum)입니다.*

![배정 지도](../assets/fig-assignment-map.png)

*로봇(robot, 점) 열 대와 일(task, 네모) 열 개가 있는 다른 바닥입니다. 주황은 greedy이고 파랑은 최적 배정(Optimal)입니다.*

![비용 차이](../assets/fig-cost-gap.png)

*파란 점 하나가 무작위 바닥 하나입니다. 주황은 평균(mean)입니다. 1.2이면 greedy가 최적보다 20% 더 멀리 갑니다.*

[![자동차 다섯 대](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색은 패드입니다. 파랑은 greedy이고 5번이 바닥을 가로지릅니다. 초록은 최적 배정이고 모두 짧게 갑니다.*

<details><summary>The math (optional)</summary>

`hungarian()`은 로봇마다 가격 `u`를, 일마다 가격 `v`를 매깁니다. 거리가 `u + v`와 같은 짝만 맺을 수 있습니다. 모두 짝이 생길 때까지 가격을 옮깁니다. 약 `n**3`단계가 걸립니다. 모든 짝을 다 해 보면 `n!`번입니다.

</details>

## 만들기

```python
# a robot at (0, 0) and a job at (3, 4) -> distance 5
def cost_matrix(robots, tasks) -> np.ndarray:
    return np.linalg.norm(np.asarray(robots)[:, None] - np.asarray(tasks)[None], axis=2)

# distances [[1, 2], [2, 9]], pairs [1, 0] -> 2 + 2 = 4
def total(C, assign) -> float:
    return float(sum(C[i, j] for i, j in enumerate(assign)))

# distances [[1, 2], [2, 9]] -> [0, 1]: robot 0 takes job 0, robot 1 is left with job 1
def greedy(C) -> list:
    free, out = set(range(len(C))), []
    for row in C:
        j = min(free, key=lambda k: row[k])   # nearest job still free
        free.remove(j)
        out.append(j)                         # never changed again
    return out

# hungarian(C) on the same distances -> [1, 0]. Its key line compares a distance with two prices:
cur = C[i0 - 1, j - 1] - u[i0] - v[j]         # 0 means this pair is ready to match
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/14-multi-robot-and-swarms/01-task-allocation -q
python3 phases/14-multi-robot-and-swarms/01-task-allocation/code/main.py
```

## 실제 도구로 보기

파이썬 수학 라이브러리인 SciPy에 `scipy.optimize.linear_sum_assignment`가 있어서 같은 문제를 풉니다.

출처: SciPy 문서의 `linear_sum_assignment`(2026년 11월 9일 확인).

## 결과물

`outputs/skill-task-allocation.md`는 배정 방법을 고르는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. A 자동차는 패드 1까지 1 m, 패드 2까지 2 m입니다. B 자동차는 2 m와 9 m입니다. A가 먼저 고르는 greedy의 합계와 최적 합계는 얼마일까요?
2. 자동차 4대가 패드 4개를 나누어 갖는 방법은 몇 가지일까요?
3. `code/main.py`에서 `default_rng(0)`을 `default_rng(1)`로 바꾸세요. 새 무작위 바닥이 나옵니다. greedy는 얼마나 더 멀리 갈까요?

<details><summary>정답</summary>

1. greedy는 1 + 9 = 10 m이고 최적은 2 + 2 = 4 m입니다.
2. 4 x 3 x 2 x 1 = 24가지입니다.
3. 1.61과 1.51이므로 약 6% 더 갑니다. 처음 바닥에서는 1%였습니다. 격차는 바닥에 따라 다릅니다.

사이트 미션: 커집니다. 2.25와 2.23에서 8.19와 6.14가 됩니다.

</details>
