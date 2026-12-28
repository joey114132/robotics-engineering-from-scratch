# 수치 Inverse Kinematics

> joint 한계와 재시작을 다루며 작은 수정의 반복으로 joint 각도를 찾는 법을 알게 됩니다.

**유형:** 만들기   **선수 지식:** 02/03 Jacobian과 속도, 02/04 Singularity   **시간:** 약 15분

## 쉽게 말하면

link가 세 개인 작은 로봇 팔이 작은 수정을 반복해서 공에 닿으려 해요. 관절을 조금 꺾어 보고 손이 어디로 갔는지 본 다음 고쳐요. 크게 꺾으면 공을 지나칠 수 있고 끝까지 꺾인 관절은 더 꺾이지 않아요.

numerical inverse kinematics는 이런 작은 수정을 되풀이하는데 수정마다 Jacobian으로 손이 어떻게 움직일지 예측해요. 시작 자세에 따라 찾는 답이 달라져서 여러 자세에서 다시 시작해요.

## 핵심 용어

- **Numerical IK**: 수치 역기구학입니다. 공식 대신 작은 수정을 반복해서 관절 각도를 찾는 방법입니다.
- **Seed**: 한 번의 실행이 시작하는 자세입니다.
- **Joint limit**: 관절 한계입니다. 관절이 돌 수 있는 범위이고 거기서 관절이 멈춥니다.
- **Clamp**: 값을 허용 범위 안으로 잘라 내는 것입니다.
- **Converged**: 수렴했다는 뜻입니다. 오차가 허용값 아래로 내려온 상태이고 여기서는 100만 분의 1 m입니다.
- **Jacobian**: 야코비안입니다. 관절을 조금 움직였을 때 손끝이 어떻게 움직일지 예측하는 숫자 표입니다.

## 문제

로봇 팔이 바뀔 때마다 새 공식을 유도하지 않고 손을 목표에 놓고 싶습니다. 각도는 관절 한계를 지켜야 하고 한 시작점에서는 막힐 수도 있습니다.

## 개념

관절 하나부터 봅니다. 길이 1 m인 팔이 수평으로 누워 있고 손끝을 0.2 m 높이로 올리려 합니다. 손끝의 높이는 sin(각도)입니다. 수평 근처에서는 1 radian 돌 때 손끝이 약 1 m 올라갑니다.

```text
움직일 각도
  = 빗나간 거리 / (1 radian에 오르는 높이)

각도 0:        높이 0
빗나감 0.2,    움직임 0.2 / 1 = 0.2

각도 0.2:      높이 0.1987
빗나감 0.0013, 움직임 0.0013 / 0.98 = 0.0014

각도 0.2014:   높이 0.2000, 끝
```

관절이 셋이면 이 나눗셈을 Jacobian이 맡습니다. 걸음마다 안전장치 두 개가 작동합니다. 그래서 늘 팔이 실제로 취할 수 있는 자세에서 빗나감을 잽니다.

```text
걸음 상한 0.3:  움직임 (0.9, -0.3)
                → (0.3, -0.1)
관절 한계 2.5:  2.4 + 0.3 = 2.7
                → 2.5
```

![반복 한 걸음](../assets/diagram-ik-loop.png)

*번호를 따라가세요. 빨강은 빗나감(Error)입니다. 보라는 작은 움직임(small dq)입니다. 노랑은 관절 한계로 자르기(Clamp)입니다. 파랑은 지금 손이 있는 곳(Forward kinematics)입니다. 초록은 끝(done)이고 아직 멀면 되풀이합니다(repeat).*

[![같은 공에 닿는 두 시작 자세](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록 팔 두 대가 서로 다른 자세에서 출발해 다른 모양으로 끝납니다. 호박색 공은 두 팔에서 같은 자리에 있습니다.*

![무작위 시작 자세가 여러 개의 해로 수렴하는 모습](../assets/diagram-ik-restarts.png)

*회색은 무작위 시작 자세 20개입니다. 보라는 각각에서 solver를 돌리는 것입니다. 파랑은 17개가 닿았다(17 converge)는 뜻이고 3개는 관절 한계에서 막혔습니다(stuck at a limit). 초록은 지금 자세에 가장 가까운 답을 고르는 것(Pick the one closest to now)입니다.*

![흐릿한 팔과 수렴](../assets/fig-numerical-ik.png)

*왼쪽은 시작점 여덟 개의 답이고 팔꿈치가 한쪽으로 굽은 팔(파랑)과 반대쪽으로 굽은 팔(주황)입니다. 오른쪽은 빗나감(tip error)입니다. 닿는 목표(reachable, 파랑)에서는 줄고 닿지 않는 목표(unreachable, 주황)에서는 평평하게 남습니다.*

<details><summary>The math (optional)</summary>

움직임은 레슨 19의 damped 풀이 `dq = J^T (J J^T + lam^2 I)^-1 e`이고 `e`는 빗나감입니다. damping 덕분에 팔이 펴지거나 접혔을 때도 움직임이 무한히 커지지 않습니다.

</details>

## 만들기

`solve_ik()`는 각도와 수렴 여부를 돌려줍니다. 실패하면 지나온 자세 중 가장 나은 것을 주는데 그것이 가장 가까운 자세라는 보장은 없습니다.

```python
def solve_ik(target, L, q0, lo, hi, lam=0.05, iters=300, tol=1e-6, max_step=0.3):   # returns (angles, True or False)
    target, q = np.asarray(target, float), np.clip(q0, lo, hi).astype(float)
    best_q, best_error = q.copy(), np.inf
    for i in range(iters + 1):
        e = target - fk(q, L)                # the miss: hand at (0.4, 0.3), ball at (0.5, 0.3) gives (0.1, 0)
        error = np.linalg.norm(e)            # its length: 0.1
        if error < best_error:
            best_q, best_error = q.copy(), error
        if error < tol:
            return q, True                   # converged
        if i == iters:
            break
        J = jacobian(q, L)
        dq = J.T @ np.linalg.solve(J @ J.T + lam**2 * np.eye(2), e)          # the nudge, damped as in lesson 19
        q = np.clip(q + dq * min(1.0, max_step / np.abs(dq).max()), lo, hi)  # nudge (0.9, -0.3) becomes (0.3, -0.1)
    return best_q, False                     # not reached: the best pose seen

def ik_restarts(target, L, lo, hi, n=20, seed=0):   # one (angles, True or False) for each of n random starts
    rng = np.random.default_rng(seed)
    return [solve_ik(target, L, rng.uniform(lo, hi), lo, hi) for _ in range(n)]
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/05-numerical-inverse-kinematics -q
python3 phases/02-manipulator-kinematics/05-numerical-inverse-kinematics/code/main.py
```

## 실제 도구로 보기

`scipy.optimize.least_squares`에 관절 한계를 bounds로 주고 비교해 보세요.

## 결과물

`outputs/skill-ik-solver-check.md`는 IK solver의 한계 처리와 재시작과 실패 표시를 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 수평으로 누운 같은 관절 하나짜리 팔에서 손끝을 0.1 m로 올립니다. 첫 움직임은 얼마이고 빗나감은 얼마나 남을까요? (sin 0.1 = 0.0998)
2. solver가 (0.6, -0.2)만큼 움직이려 하는데 상한이 0.3입니다. 실제로는 얼마를 움직일까요?
3. link는 0.4 m, 0.3 m, 0.2 m입니다. `code/main.py`에서 `[0.5, 0.3]`을 1 m 떨어진 `[0.8, 0.6]`으로 바꾸세요. 시작점 20개 중 몇 개가 수렴할까요?

<details><summary>정답</summary>

1. 0.1 / 1 = 0.1 radian입니다. 남은 빗나감은 0.1 - 0.0998 = 0.0002 m입니다.
2. 절반인 (0.3, -0.1)입니다. 두 관절을 함께 줄이므로 방향은 그대로입니다.
3. 하나도 없습니다. 팔은 0.4 + 0.3 + 0.2 = 0.9 m까지만 닿습니다. 나중에 목표를 되돌리세요.

사이트 미션: 17개에서 5개로 줄어듭니다. 팔을 바짝 접어야 해서 관절 한계에 막히는 시작점이 많습니다.

</details>
