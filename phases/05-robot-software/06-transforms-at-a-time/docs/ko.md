# 시각이 붙은 Transform

> 도는 로봇의 레이저 스캔이 곧은 벽을 휘게 만드는 이유와 timestamp로 고치는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 05/04 시간 동기화와 Trace   **시간:** 약 15분

## 쉽게 말하면

로버가 돌면서 레이저로 곧은 벽을 훑어요. 점과 점 사이에 로버가 조금 돌았으니 각 점에는 그 점을 잰 시각의 로버 pose가 필요해요.

pose buffer는 지난 pose를 저장하고 그 사이를 채워 줘요. 모든 점에 가장 최신 pose를 쓰면 벽이 휘어요.

## 핵심 용어

- **Frame**: 로버나 레이저 같은 물체에 붙인 좌표계입니다.
- **Pose**: 한 순간에 물체가 있는 위치와 방향입니다.
- **Transform**: 한 frame이 어디에 있고 어느 쪽을 향하는지를 다른 frame에서 잰 값입니다.
- **Time stamp**: 측정이 이루어진 순간입니다.
- **Interpolate**: 알고 있는 두 샘플 사이의 값을 추정하는 일입니다.
- **Extrapolate**: 마지막 움직임이 계속된다고 보고 가장 최신 샘플 너머의 값을 짐작하는 일입니다.

## 문제

로버가 도는 동안 레이저가 곧은 벽을 스캔합니다. 모든 점에 가장 최신 pose를 쓰면 벽이 휩니다.

## 개념

로버가 1초에 1 rad씩 돕니다. 2 m 떨어진 벽의 한 점을 가장 최신 pose보다 0.1초 먼저 쟀습니다. 이 점에 최신 pose를 쓰면 어떻게 될까요?

```text
그 뒤로 돈 각도:  0.1초 x 1 rad/s = 0.1 rad
점이 어긋난 거리: 0.1 rad x 2 m   = 0.2 m
```

더 오래된 점은 더 많이 어긋나서 벽이 휩니다.

![스캔 점을 놓는 pose](../assets/diagram-scan-stamps.png)

*빨강은 모든 점에 최신 pose를 쓰는 것(Place with the newest pose)이고 벽이 휘어 보입니다(Wall looks bent). 초록은 점마다 그 시각의 pose를 쓰는 것(pose at its stamp)이고 벽이 곧습니다(Wall stays straight).*

buffer는 pose 몇 개를 저장하고 그 사이를 계산합니다. 0초에 0 m, 방향 0 rad이고 1초에 1.2 m, 방향 1 rad인 두 pose가 있습니다.

```text
0.5초를 물었을 때
간 비율 = (0.5 - 0) / (1 - 0) = 0.5
위치 = 0.5 x 1.2 = 0.6 m
방향 = 0.5 x 1   = 0.5 rad

1.5초를 물었을 때: 0.5초 더 새로움, 거부
```

틀린 벽보다 오류가 낫습니다. 말없이 추측한 값은 진짜 데이터처럼 보이기 때문입니다.

![한 번의 조회에 대한 세 가지 답](../assets/diagram-lookup-rules.png)

*초록은 두 pose 사이(Between two samples)이고 섞어서 답합니다. 노랑은 최신을 조금 넘은 때(Just past the newest)이고 허락한 한도 안에서만 추측합니다(Extrapolate if under the limit). 빨강은 너무 오래되었거나 너무 새로운 때(Too old or too new)이고 오류(Raise an error)입니다.*

[![보간한 답과 거부](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*회색은 저장된 pose 둘이고 호박색은 0.5초를 물었을 때의 답입니다. 파랑은 실제 로버입니다. 빨간 십자는 1.5초를 물어서 거부당한 것입니다.*

![번진 스캔과 stamp를 쓴 스캔](../assets/fig-scan-smear.png)

*파랑은 점마다 그 시각의 pose를 쓴 것(stamped pose)이고 주황은 최신 pose를 쓴 것(newest pose)입니다. 왼쪽은 위에서 본 벽입니다. 오른쪽은 도는 속도(turn rate)에 따른 가장 큰 오차(worst point error)입니다.*

<details><summary>The math (optional)</summary>

위치는 직선을 따라 섞습니다(lerp). 방향은 레슨 01/03의 slerp로 섞고 가장 짧은 호를 따라 일정한 빠르기로 돕니다. quaternion의 숫자 넷을 그냥 섞으면 그렇게 되지 않습니다. 최신 pose를 넘으면 비율이 1보다 커져서 마지막 움직임이 그대로 이어집니다. 늦게 도착한 pose는 시각 순서에 맞는 자리에 끼워 넣습니다.

</details>

## 만들기

```python
# slerp(facing 0 rad, facing 1 rad, 0.5) -> facing 0.5 rad
def slerp(q0, q1, t):
    d = float(q0 @ q1)
    if d < 0:                                       # take the short way round
        q1, d = -q1, -d
    om = np.arccos(min(d, 1.0))
    if om < 1e-9:
        return q0
    return (np.sin((1 - t) * om) * q0 + np.sin(t * om) * q1) / np.sin(om)

# in class PoseBuffer, with 0 m at 0 s and 1.2 m at 1 s:
# lookup(0.5) -> 0.6 m, facing 0.5 rad     lookup(1.5) -> LookupError
def lookup(self, t):
    if not self.t:
        raise LookupError("empty buffer")
    if t < self.t[0]:
        raise LookupError(f"t={t:.3f} is {self.t[0] - t:.3f} s older than the oldest sample")
    if t > self.t[-1] + self.max_extrapolation + 1e-12:
        raise LookupError(f"t={t:.3f} is {t - self.t[-1]:.3f} s newer than the newest sample")
    if len(self.t) == 1:
        return self.p[0].copy(), self.q[0].copy()
    i = min(bisect.bisect_right(self.t, t) - 1, len(self.t) - 2)   # the pose just before t
    a = (t - self.t[i]) / (self.t[i + 1] - self.t[i])              # share of the way to the next
    return (1 - a) * self.p[i] + a * self.p[i + 1], slerp(self.q[i], self.q[i + 1], a).copy()

# scan points -> points in the world, each placed with the pose at its own time
def to_world(buf, stamps, points, use_stamps=True):
    out = []
    for t, pt in zip(stamps, points):
        p, q = buf.lookup(t if use_stamps else buf.t[-1])
        out.append(quat_to_R(q) @ pt + p)
    return np.array(out)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/06-transforms-at-a-time -q
python3 phases/05-robot-software/06-transforms-at-a-time/code/main.py
```

## 실제 도구로 보기

ROS 2의 변환 라이브러리 tf2도 같은 이유로 오류를 일으킵니다.

## 결과물

`outputs/skill-timed-transform-check.md`는 센서 데이터가 자기 stamp 시각의 pose를 쓰는지 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 위와 같은 두 pose입니다. 0.25초에 로버는 어디에 있고 방향은 몇 rad일까요?
2. 로버가 0.5 rad/s로 돕니다. 4 m 떨어진 점은 최신 pose보다 0.2초 오래되었습니다. 점은 몇 m 어긋날까요?
3. `code/main.py`의 로봇은 휘어서 갑니다. `(0.0, 1.0)`을 `(0.0, 0.6, 1.0)`으로 바꾸세요. 가운데 답(midpoint)이 참값에 가까워질까요?

<details><summary>정답</summary>

1. 0.25 x 1.2 = 0.3 m이고 방향은 0.25 rad입니다.
2. 0.2 x 0.5 = 0.1 rad이고 0.1 x 4 = 0.4 m입니다.
3. 네. y가 0.5에서 0.3으로 바뀌고 참값은 0.25입니다. pose가 촘촘하면 채울 틈이 줄어듭니다.

사이트 미션: 작습니다. 추측은 1.2이고 참값은 1.44입니다. 로봇은 휘어서 가는데 추측은 곧게 이어지기 때문입니다.

</details>
