# LQR: 감이 아니라 비용으로 구하는 gain

> 추측하는 대신 오차와 노력을 각각 얼마나 싫어하는지 정해 주어서 로봇의 미는 힘과 브레이크 세기(gain)를 구하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 03/04 PID와 튜닝   **시간:** 약 15분

## 쉽게 말하면

장난감 자동차를 정지선까지 민다고 해 보세요. 세게 밀면 빨리 가지만 힘이 많이 들어요. 살살 밀면 힘은 아끼지만 오래 걸려요.

LQR은 자동차의 모델(움직임을 설명하는 몇 개의 식)로 오차와 노력을 함께 따져요. Q는 오차에 벌점을 얼마나 줄지 정하고 R은 노력에 벌점을 얼마나 줄지 정해요. R을 키우면 큰 힘이 비싸져서 반응이 완만해져요.

## 핵심 용어

- **State**: 위치와 속도처럼 앞으로의 움직임을 예측하는 데 필요한 값입니다.
- **Cost weights**: 오차와 노력에 벌점을 얼마나 줄지 정하는 숫자들입니다.
- **Feedback gain**: state를 미는 힘으로 바꾸는 숫자들입니다(미는 힘은 gain과 state를 곱한 값의 음수입니다).
- **LQR**: 모델과 cost weights로부터 feedback gain을 계산하는 방법입니다.
- **Riccati recursion**: 모델과 가중치를 feedback gain으로 바꾸는 반복 계산입니다.
- **Double integrator**: 가속도로 모는 자동차입니다. 위치는 속도로, 속도는 미는 힘으로 변합니다.

## 문제

로봇의 미는 힘과 브레이크의 gain을 감으로 맞춥니다. 결과가 느리거나 거칠어서 왜 그런지도 설명할 수 없습니다. 관절이 많아지면 짐작해야 할 gain도 훨씬 많아집니다.

## 개념

아주 작은 예부터 봅니다. 차가 1 m 떨어져 있고 0.5만큼 밀면 0.5 m 움직입니다. 미는 힘마다 점수를 매깁니다. 낮을수록 좋습니다.

```text
점수 = 오차 x 오차 + R x 힘 x 힘

힘    오차   R = 1        R = 10
0     1      1            1
0.1   0.9    0.82         0.91
0.5   0.5    0.25+0.25    2.75
             = 0.5 최고
1     0      1            10
```

R이 1이면 0.5로 미는 것이 가장 좋습니다. R이 10이면 미는 것이 비싸서 약 0.1이 가장 좋습니다.

![R이 trade-off를 정합니다](../assets/diagram-lqr-tradeoff.png)

*빨강은 노력이 쌀 때(effort is cheap)이고 처음에 세게 밉니다. 파랑은 노력이 비쌀 때(effort is costly)이고 살살 밉니다.*

실제 차는 계속 움직이므로 LQR은 그 뒤의 모든 단계도 셉니다. 답이 변하지 않을 때까지 두 줄을 반복합니다. 작은 차에서 `P`는 1에서 시작합니다.

```text
gain = P / (R + P)
새 P = 1 + P x (1 - gain)

gain                  새 P
1 / 2 = 0.5           1 + 1 x 0.5   = 1.5
1.5 / 2.5 = 0.6       1 + 1.5 x 0.4 = 1.6
1.6 / 2.6 = 0.615     ... 0.618에서 멈춤
```

![두 가중치에서 gain까지](../assets/diagram-lqr-flow.png)

*번호를 따라가세요. 파랑은 직접 정하는 가중치 Q와 R입니다. 노랑은 차의 모델(Car model)입니다. 보라는 반복 계산(Riccati loop)입니다. 초록은 gain K와 그것으로 정한 힘(Push)입니다.*

일찍 멈추면 gain이 너무 약합니다.

[![반복이 늘어난 뒤의 gain](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*먼 쪽 파란 차는 1번 반복해서 기어갑니다. 가운데 파란 차는 10번 반복해서 선을 넘습니다. 초록 차는 끝까지 반복해서 선에 자리를 잡습니다.*

진짜 차는 위치와 속도가 있으므로 gain도 두 개입니다.

```text
힘 = -(0.96 x 위치 + 1.42 x 속도)
1 m 떨어져 멈춰 있을 때: -(0.96 + 0) = -0.96
```

![R 네 가지](../assets/fig-lqr-r-sweep.png)

*주황은 R이 0.01이고 가장 빠르며 첫 힘이 8.7입니다. 파랑은 0.1이고 회색은 1입니다. 초록은 R이 10이고 가장 느리며 첫 힘이 0.3입니다. 왼쪽은 위치 오차(position error)이고 오른쪽은 미는 힘(acceleration command)입니다.*

<details><summary>The math (optional)</summary>

`x+ = A x + B u`에서 `x'Qx + u'Ru`를 모두 더한 값을 가장 작게 만듭니다. `K = (R + B'PB)^-1 B'PA`와 `P = Q + A'P(A - BK)`를 번갈아 반복합니다. 그러면 `u = -Kx`이고 `x0`에서 출발한 전체 비용은 `x0' P x0`입니다.

</details>

## 만들기

```python
def dare(A, B, Q, R, tol=1e-12, max_iter=100000):   # all four 1: K goes 0.5, 0.6, 0.615 ... 0.618
    P = Q.copy()
    for _ in range(max_iter):
        K = np.linalg.solve(R + B.T @ P @ B, B.T @ P @ A)   # 1 / (1 + 1) = 0.5
        P_new = Q + A.T @ P @ (A - B @ K)                   # 1 + 1 x (1 - 0.5) = 1.5
        done = np.abs(P_new - P).max() < tol
        P = P_new
        if done:
            break
    return np.linalg.solve(R + B.T @ P @ B, B.T @ P @ A), P

def rollout(A, B, K, x0, n, Q, R, umax=np.inf):   # drives the car n steps and adds up the cost
    x, xs, us, cost = np.array(x0, float), [], [], 0.0
    for _ in range(n):
        u = np.clip(-K @ x, -umax, umax)
        xs.append(x), us.append(u)
        cost += float(x @ Q @ x + u @ R @ u)
        x = A @ x + B @ u
    return np.array(xs), np.array(us), cost
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/06-lqr -q
python3 phases/03-dynamics-and-control/06-lqr/code/main.py
```

## 실제 도구로 보기

SciPy의 `solve_discrete_are`는 `P`를 바로 구합니다. LQR은 모터의 한계를 모르므로 가장 큰 힘을 확인하세요.

## 결과물

`outputs/skill-lqr-gain-review.md`는 Q와 R의 선택을 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 작은 차가 2 m 떨어져 있고 R은 1입니다. 힘 0, 1, 2의 점수를 매기세요. 어느 것이 가장 좋을까요?
2. 진짜 차가 2 m 떨어져 있고 이미 선 쪽으로 속도 -1로 움직이고 있습니다. 어떤 힘을 받을까요?
3. 아래 명령은 가장 큰 힘을 출력합니다. `[[1.0]]`을 `[[0.01]]`로 바꿔 보세요.

```bash
(cd phases/03-dynamics-and-control/06-lqr/code && python3 -c "from main import *; A,B=double_integrator(0.05); Q=np.diag([1,0.1]); R=np.array([[1.0]]); K,P=dare(A,B,Q,R); print(round(float(abs(rollout(A,B,K,[1,0],120,Q,R)[1]).max()),2))")
```

<details><summary>정답</summary>

1. 차례로 4, 1 + 1 = 2, 4입니다. 힘 1이 가장 좋습니다.
2. -(0.96 x 2 - 1.42 x 1) = -0.5입니다.
3. 0.96에서 8.72가 됩니다. 노력이 싸지면 약 아홉 배 세게 밉니다.

사이트 미션: 8.72, 0.96, 0.1입니다. 노력이 가장 쌀 때 첫 숫자가 가장 큽니다.

</details>
