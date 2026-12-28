# 모델 예측 제어 (Model Predictive Control)

> 컨트롤러가 모터의 한계를 지키면서 앞을 내다보고 계획하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 03/06 LQR   **시간:** 약 15분

## 쉽게 말하면

브레이크가 약한 장난감 자동차를 정지선에 세운다고 해 보세요. 선에 와서야 브레이크를 잡으면 선을 지나쳐 버려요. 그래서 일찍 잡아야 해요.

model predictive control은 그 브레이크 한계를 넣고 앞으로 몇 번 밀지를 계획해요. 첫 번째 힘만 쓰고 자동차를 다시 측정한 뒤 다시 계획해요.

## 핵심 용어

- **Model predictive control (MPC)**: 한계를 지키며 짧은 미래를 계획하고 첫 명령만 쓴 뒤 다시 계획하는 방법입니다.
- **Horizon (`N`)**: 계획 하나가 몇 step 앞을 내다보는지입니다.
- **Cost**: 계획이 얼마나 나쁜지 매기는 점수입니다.
- **Terminal cost**: 계획이 끝나는 자리에 매기는 값입니다. 덕분에 짧은 계획도 그 뒤의 일을 고려합니다.
- **Quadratic**: 그릇 모양의 비용입니다. 최솟값을 찾기 쉽습니다.
- **Box constraint**: 미는 힘이 모두 허용된 가장 큰 힘의 ± 범위 안에 들어야 한다는 제약입니다.

## 문제

로봇의 모터는 낼 수 있는 힘에 한계가 있습니다. 컨트롤러(팔을 움직이는 프로그램)가 그보다 큰 값을 요구하면 명령이 잘려 나갑니다. 컨트롤러는 한계를 몰랐으므로 너무 늦게 제동해서 overshoot가 납니다.

## 개념

차가 선에서 1 m 떨어져 1 m/s로 달립니다. 브레이크는 1초에 속도를 최대 0.5 m/s만 줄일 수 있습니다. 두 계획을 1초씩 비교합니다.

```text
1초 동안 가는 거리 = 속도 - 브레이크의 절반

지금 바로 브레이크
  속도 1:    1   - 0.25 = 0.75 m
  속도 0.5:  0.5 - 0.25 = 0.25 m
  0.75 + 0.25 = 1 m, 선에서 멈춤

1초 기다렸다가 브레이크
  1 + 0.75 + 0.25 = 2 m, 1 m 지나침
```

1초 늦으면 1 m를 지나칩니다. 한계를 모르는 컨트롤러가 이런 실수를 합니다. 더 센 브레이크가 있다고 믿기 때문입니다.

![자르기와 한계를 알고 계획하기](../assets/diagram-mpc-clip.png)

*빨강은 한계를 모르는 gain이고 브레이크가 늦습니다(brakes too late). 파랑은 한계를 넣고 계획하는 MPC이고 초록은 제때 브레이크를 잡는 것(Starts braking in time)입니다.*

MPC는 이런 계획을 많이 견주어 한계 안에서 점수가 가장 좋은 것을 고릅니다.

![receding horizon 루프](../assets/diagram-mpc-loop.png)

*번호를 따라가세요. 노랑은 차를 재는 것(Measure the car)입니다. 보라는 N단계를 계획하는 것(Plan N steps)입니다. 초록은 첫 번째 힘만 쓰는 것(Apply only the first push)입니다. 차가 움직이면 처음부터 다시 합니다.*

![MPC와 잘린 LQR gain](../assets/fig-mpc-vs-clip.png)

*왼쪽은 4 m 떨어진 곳에서 출발한 차입니다. 한계에서 잘린 컨트롤러(LQR clipped, 주황)는 선을 1.28 m 지나치고 MPC(파랑)는 0.31 m만 지나칩니다. 오른쪽은 실제 경로(actual MPC path, 파랑) 위에 계획 하나(plan made, 주황 점)를 그린 것입니다.*

계획은 멈추는 곳이 보일 만큼 멀리 내다봐야 합니다.

[![세 가지 계획 길이](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파란 차는 2단계와 10단계를 계획하고 초록 차는 20단계를 계획합니다. 호박색 막대는 선을 지나친 거리이고 차례로 1.27 m, 0.78 m, 0.31 m입니다.*

<details><summary>The math (optional)</summary>

다음 `N`개 상태를 `X = Phi x0 + Gam U`로 쌓고 모든 힘을 `U`에 담습니다. 그러면 비용은 `U`에 대한 그릇 모양이고 `|u| <= umax`는 상자입니다. 아래로 한 걸음 내려갈 때마다 상자 안으로 잘라 넣습니다. `N = 20`이고 `dt = 0.1`이면 계획은 2초 앞을 봅니다.

</details>

## 만들기

```python
def plan(x0, A, B, Q, R, Pf, N, umax, iters=800):   # returns N pushes, all between -umax and umax
    Phi, Gam = prediction(A, B, N)                  # where the car goes for any list of pushes
    Qb = np.kron(np.eye(N), Q)
    Qb[-2:, -2:] = Pf                               # the price on where the plan ends
    H = Gam.T @ Qb @ Gam + np.kron(np.eye(N), R)
    f = Gam.T @ Qb @ Phi @ x0
    step = 1.0 / np.linalg.eigvalsh(H).max()
    U = Y = np.zeros(N)
    t = 1.0
    for _ in range(iters):
        U_new = np.clip(Y - step * (H @ Y + f), -umax, umax)   # a step downhill, then back inside the limit
        t_new = (1 + np.sqrt(1 + 4 * t * t)) / 2
        Y = U_new + (t - 1) / t_new * (U_new - U)              # keep some of the last step's movement
        U, t = U_new, t_new
    return U

def simulate(x0, steps, A, B, Q, R, N, umax, plan_log=None):
    _, Pf = riccati(A, B, Q, R)
    x, xs, us, cost = np.array(x0, float), [], [], 0.0
    for _ in range(steps):
        U = plan(x, A, B, Q, R, Pf, N, umax)
        if plan_log is not None:
            plan_log.append((x.copy(), U.copy()))
        u = U[0]                                    # only the first push is used
        xs.append(x), us.append(u)
        cost += float(x @ Q @ x + R[0, 0] * u * u)
        x = A @ x + B[:, 0] * u
    return np.array(xs), np.array(us), cost
```

한계에 한 번도 닿지 않으면 MPC는 LQR과 같은 힘을 냅니다. 테스트가 이것을 확인합니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/08-model-predictive-control -q
python3 phases/03-dynamics-and-control/08-model-predictive-control/code/main.py
```

## 실제 도구로 보기

실제 시스템은 OSQP처럼 만들어진 solver를 씁니다. 계획이 길수록 단계마다 풀 것이 많아집니다.

출처: [OSQP documentation](https://osqp.org/docs/), 2026년 11월 10일에 확인했습니다.

## 결과물

`outputs/skill-mpc-setup-check.md`는 horizon과 가중치와 terminal cost와 풀이 시간을 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 브레이크가 0.5인 같은 차가 2 m/s로 달립니다. 멈추는 데 몇 초, 몇 m가 필요할까요?
2. 2 m/s에서 브레이크가 1이면 몇 m가 필요할까요?
3. 아래 명령은 `15`단계를 계획하는 차가 선을 얼마나 지나치는지 출력합니다. `15`를 `5`로 바꿔 보세요.

```bash
(cd phases/03-dynamics-and-control/08-model-predictive-control/code && python3 -c "from main import *; A,B=double_integrator(0.1); xs=simulate([4,0],60,A,B,np.diag([1,0.1]),np.array([[0.1]]),15,1.0)[0]; print(round(float(-xs[:,0].min()),2))")
```

<details><summary>정답</summary>

1. 4초이고 1.75 + 1.25 + 0.75 + 0.25 = 4 m입니다. 속도가 두 배이면 거리는 네 배입니다.
2. 1.5 + 0.5 = 2 m입니다.
3. 0.12 m에서 0.43 m로 늘어납니다. 짧은 계획은 멈출 곳을 너무 늦게 봅니다.

사이트 미션: `N` = 2가 1.27 m로 가장 많이 지나칩니다. 5는 1.12 m이고 20은 0.31 m입니다.

</details>
