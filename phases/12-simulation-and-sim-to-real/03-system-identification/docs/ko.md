# 시스템 식별 (System Identification)

> 기록에서 로봇 관절의 숨은 수치를 재는 법과 단조로운 기록이 실패하는 이유를 배웁니다.

**유형:** 만들기   **선수 지식:** 12/01 시뮬레이터가 근사하는 것   **시간:** 약 15분

## 쉽게 말하면

매달린 팔을 일정한 속도로 돌려 보세요. 미는 힘의 일부는 일정한 마찰을 이기고 나머지는 속도가 클수록 커지는 저항을 이겨요. 속도가 하나뿐이면 마찰과 저항을 구분할 수 없어요.

이제 속도를 바꿔 보세요. 저항은 속도를 따라 변하고 마찰은 그렇지 않아서 둘이 갈라져요. 이런 기록에 모델을 맞추는 일을 system identification이라고 해요.

## 핵심 용어

- **Inertia (`J`)**: 팔의 속도를 올리기 어려운 정도입니다.
- **Drag (`b`)**: 속도가 클수록 커지는 저항입니다.
- **Rub (`c`)**: 늘 같은 세기로 움직임을 막는 마찰입니다.
- **Motor lag (`Tm`)**: 명령 뒤에 모터의 힘이 얼마나 늦게 오는지입니다.
- **Least squares**: 모델이 기록에서 최대한 덜 벗어나도록 수치를 고르는 방법입니다.
- **Excitation**: 기록 속 움직임이 얼마나 다양한지입니다.

## 문제

설계 파일의 숫자와 마찰을 짐작한 값으로 시뮬레이션 팔을 만들었습니다. 움직임 하나는 맞지만 실제 팔의 다음 움직임은 빗나갑니다.

## 개념

팔이 0.28 rad/s로 일정하게 돕니다. 모터는 0.056 Nm로 밀어서 이 속도를 지킵니다. 미는 힘은 속도에 따라 커지는 저항과 늘 같은 마찰을 이겨야 합니다. 아주 다른 두 답이 모두 맞습니다.

```text
저항 x 0.28 + 마찰 = 미는 힘
 0.02  x 0.28 + 0.05  = 0.056    진짜
-0.345 x 0.28 + 0.153 = 0.056    이것도 맞음!
```

이제 팔을 3 rad/s로도 돌려 봅니다.

```text
 0.02  x 3 + 0.05  =  0.11
-0.345 x 3 + 0.153 = -0.88    있을 수 없음
```

속도가 하나 더 있으면 답이 갈립니다. 그래서 다양한 움직임을 기록하고 least squares로 기록 전체에 맞는 숫자를 찾습니다.

![느리고 일정한 실행으로는 마찰과 항력을 나눌 수 없는 그림](../assets/diagram-collinear.png)

*노랑과 빨강은 느린 속도 하나(Slow run)이고 합만 알 수 있습니다(Only the sum is known). 초록은 속도가 바뀌는 기록(Rich run)이고 저항과 마찰이 갈라집니다(separate).*

[![두 기록](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑은 일정하게 도는 기록입니다. 초록은 빨라지고 느려지고 되돌아가는 다양한 기록입니다.*

![녹화한 실행에서 모터 parameter를 맞추는 과정](../assets/diagram-id-pipeline.png)

*번호를 따라가세요. 노랑은 기록(Record the arm)이고 보라는 짧은 구간으로 나누어 더하는 것(Integrate over short windows)입니다. 파랑은 least squares이고 초록은 모터 지연을 하나씩 넣어 보고 가장 잘 맞는 것을 고르는 것(keep the best fit)입니다.*

![다양한 움직임은 잘 맞고 느린 실행 하나는 추정이 틀리는 그래프](../assets/fig-id-fit.png)

*왼쪽에서 파란 모델(fitted model)이 회색 기록(data)을 따라갑니다. 가운데의 주황은 느린 기록(one slow run)이고 저항 b가 진짜의 -17배로 나옵니다. 오른쪽에서 움직임이 다양할수록(excitation) 저항 b(주황), 마찰 c(파랑), inertia J(회색)의 오차가 줄어듭니다.*

<details><summary>The math (optional)</summary>

짧은 구간에서 모터의 힘에서 중력, 저항, 마찰을 빼고 더하면 `J` 곱하기 속도 변화와 같습니다. 이 식은 `1/J`, `b/J`, `c/J`에 대해 일차식입니다. 지연 `Tm`만 하나씩 넣어 봅니다. Condition number는 답이 얼마나 흐릿한지 말해 줍니다. 느린 기록은 361이고 다양한 기록은 4입니다.

</details>

## 만들기

```python
# adds the pushes up over short windows: speed change = motor part - drag part - rub part
def design(d, Tm, n=25):
    t, u, q, w = d.T
    dt = t[1] - t[0]
    cum = lambda y: np.concatenate([[0.0], np.cumsum(0.5 * (y[1:] + y[:-1]) * dt)])
    ig, iw, isg = cum(lag(u, dt, Tm) - K * np.sin(q)), cum(w), cum(np.tanh(w / EPS))
    i = np.arange(0, len(t) - n, n)
    return np.stack([ig[i + n] - ig[i], -(iw[i + n] - iw[i]), -(isg[i + n] - isg[i])], 1), w[i + n] - w[i]

# varied recording -> J 0.05, b 0.0206, c 0.0514, Tm 0.03 (true: 0.05, 0.02, 0.05, 0.03)
def fit(d, grid=np.linspace(0, 0.1, 51)):
    fits = []
    for Tm in grid:                                         # try every motor lag
        X, y = design(d, Tm)
        th = np.linalg.lstsq(X, y, rcond=None)[0]           # least squares finds the other three
        fits.append((float(np.sum((y - X @ th) ** 2)), Tm, th, np.linalg.cond(X / np.linalg.norm(X, axis=0))))
    res, Tm, th, cond = min(fits, key=lambda z: z[0])       # keep the best match
    return dict(J=1 / th[0], b=th[1] / th[0], c=th[2] / th[0], Tm=Tm), cond, res
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/12-simulation-and-sim-to-real/03-system-identification -q
python3 phases/12-simulation-and-sim-to-real/03-system-identification/code/main.py
```

## 실제 도구로 보기

SciPy의 `scipy.optimize.least_squares`는 네 수치를 한꺼번에 맞출 수 있습니다.

출처: SciPy 1.11.4의 docstring(2026년 11월 9일 확인).

## 결과물

`outputs/skill-excitation-check.md`는 숫자를 맞추기 전에 기록이 충분히 다양한지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 1 rad/s에서 미는 힘이 0.07이고 2 rad/s에서 0.09입니다. 저항과 마찰은 얼마일까요?
2. 1 rad/s에서 0.07이라는 것만 압니다. 맞는 짝을 두 개 말해 보세요.
3. `code/main.py`에서 `0.01, 1e-4, 1)`을 `0.3, 1e-4, 1)`로 바꾸세요. 속도 센서의 잡음이 훨씬 커집니다. 다양한 기록(`a=1.0`)에서 `J`와 `b` 가운데 무엇이 먼저 틀릴까요?

<details><summary>정답</summary>

1. 1 rad/s 빨라질 때 0.02가 늘어나므로 저항은 0.02입니다. 마찰은 0.07 - 0.02 = 0.05입니다.
2. 예를 들면 0.02와 0.05, 또는 0.07과 0입니다.
3. `b`입니다. 0.02가 아니라 -0.0353이 나옵니다. `J`는 0.05에 가까운 0.0526입니다.

사이트 미션: `a=1.0`이 0.0206을 찾습니다. `a=0.0`은 -0.3449라고 합니다. `cond` 값 4와 361이 이것을 미리 알려 줍니다.

</details>
