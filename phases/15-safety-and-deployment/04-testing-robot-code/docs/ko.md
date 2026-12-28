# 로봇 코드 테스트 (Testing Robot Code)

> 실제 시간을 기다리지 않고 실제 로봇도 위험에 빠뜨리지 않으면서 로봇 코드를 시험하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

타이머 앱을 시험할 때는 알람이 울릴 때까지 기다리지 않고 가짜 시계를 앞으로 옮겨요. 로봇 테스트도 가짜 시계로 똑같이 해요.

## 핵심 용어

- **Fake clock**: 테스트가 손으로 앞으로 돌리는 시계입니다.
- **Mock joint**: 한계를 넘거나 숫자가 아닌(NaN) 힘(torque)을 거부하는 가짜 팔입니다.
- **Unit test**: 가짜 시계를 돌리고 단순한 규칙 하나를 확인하는 테스트입니다.
- **Replay test**: 녹화를 다시 넣어 출력을 믿을 수 있는 녹화와 비교하는 테스트입니다.
- **Property test**: 규칙 하나에 무작위 입력을 많이 던지는 테스트입니다.
- **Golden trace**: 정상 실행에서 얻은 믿을 수 있는 녹화본입니다.

## 문제

로봇 controller(팔을 조종하는 프로그램)를 고쳤는데 여전히 되는지 알고 싶습니다. 실제 팔에서 돌리면 시간이 들고 망가질 위험이 있습니다.

## 개념

버그 하나가 controller의 부호를 뒤집었습니다. 테스트 세 가지가 살펴봅니다.

unit test는 목표를 1.0 rad로 옮기고 가짜 시계를 0.3초 앞으로 돌린 뒤 묻습니다. 팔이 목표에서 0.7 안에 있을까요?

```text
             각도    벗어난 만큼   결과
정상          0.81    0.19         PASS
부호 틀림    -0.90    1.90         FAIL
```

replay test는 녹화를 넣습니다. 첫 줄은 각도 0, 목표 1.0, 힘 10입니다.

```text
정상         40 x 1.0 = 40, 잘라서  10   같음
부호 틀림                          -10   FAIL
```

property test는 NaN 같은 엉터리 값을 던지고 힘이 안전한지만 묻습니다. 두 controller가 모두 통과하므로 부호는 보지 못합니다. 그래서 셋이 다 필요합니다.

![테스트 종류](../assets/diagram-test-kinds.png)

*보라는 테스트 세 가지이고 빨강은 저마다 잡는(catches) 버그입니다.*

![가짜 시계](../assets/diagram-fake-clock.png)

*파랑은 테스트(Test)이고 초록은 테스트가 돌리는 가짜 시계(FakeClock)입니다. 보라는 controller, 노랑은 가짜 팔(MockJoint)입니다. 회색은 로봇에서만 쓰는 진짜 시계(Real clock)입니다.*

![반대로 미는 버그](../assets/fig-sign-bug.png)

*파랑은 정상(polarity +1)이고 주황은 부호가 틀린 것(bug)입니다. 왼쪽은 0.3초(검은 선)에 부호가 틀린 팔이 멀리 벗어난 모습입니다. 오른쪽은 힘이 녹화(recorded trace)를 뒤집은 모양입니다.*

[![같은 녹화로 두 controller를 돌릴 때 부호가 뒤집힌 쪽이 반대로 미는 모습](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*두 팔은 같은 녹화 움직임을 되풀이합니다. 파랑(부호 틀림)의 빨간 화살표(미는 힘)는 늘 초록의 반대입니다. 호박색은 목표입니다.*

![property 토크](../assets/fig-property-torque.png)

*파랑은 무작위 입력 3000개에 대한 힘입니다. 한계(limit, 주황)를 넘는 것이 없습니다. 0에 있는 막대는 갱신이 오래 끊겨서 밀지 않은 경우입니다.*

<details><summary>The math (optional)</summary>

힘은 `clip(kp * (q_ref - q) - kd * dq, -10, 10)`이고 `kp`는 40입니다. 부호가 뒤집히면 녹화된 모든 토크 `tau`가 `-tau`가 되므로 replay test는 첫 표본에서 실패합니다.

</details>

## 만들기

```python
# now() -> 0.0, after advance(0.3) -> 0.3, with no waiting
class FakeClock:
    def __init__(self):
        self.t = 0.0

    def now(self):
        return self.t

    def advance(self, dt):
        self.t += dt

# first update, angle 0, target 1 -> 10.0 (wrong sign: -10.0). Angle NaN -> 0.0
def update(self, q_meas, q_ref):
    now, last_t, last_q = self.clock.now(), self.last_t, self.last_q
    self.stale = not (np.isfinite(q_meas) and np.isfinite(q_ref)) or (last_t is not None and now - last_t > self.timeout)
    if np.isfinite(q_meas):
        self.last_t, self.last_q = now, q_meas
    if self.stale:                                          # broken input or a long gap: no push
        return 0.0
    dq = (q_meas - last_q) / (now - last_t) if last_t is not None and now > last_t else 0.0   # speed
    tau = self.kp * (q_ref - q_meas) - self.kd * dq
    return self.polarity * float(np.clip(tau, -self.tau_max, self.tau_max))   # polarity -1 is the bug
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/15-safety-and-deployment/04-testing-robot-code -q
python3 phases/15-safety-and-deployment/04-testing-robot-code/code/main.py
```

## 실제 도구로 보기

ROS 2 노드에서도 시계를 같은 방식으로 넘겨 줍니다. 정상 실행의 실제 녹화를 새 코드에 재생합니다.

## 결과물

`outputs/skill-robot-test-plan.md`는 controller를 unit, replay, property 테스트로 바꾸는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 미는 힘은 오차의 40배입니다. 팔이 0.9 rad에 가만히 있고 목표는 1.0입니다. 두 controller는 각각 얼마로 밀까요?
2. 테스트가 10 ms 간격으로 300번 update합니다. 로봇 시간으로 얼마이고 우리는 얼마나 기다릴까요?
3. `code/main.py`에서 `q_ref=1.0, T=0.3)`을 `q_ref=1.0, T=0.05)`로 바꾸세요. 정상 controller는 어떻게 될까요?

<details><summary>정답</summary>

1. 40 x 0.1 = 4이고 부호가 틀리면 -4입니다.
2. 로봇 시간으로 3초입니다. 시계가 가짜라서 거의 기다리지 않습니다.
3. unit test가 FAIL입니다. 0.05초 뒤에는 정상 팔도 거의 움직이지 않았습니다. 테스트가 너무 일찍 본 것입니다.

사이트 미션: replay test만 실패합니다. 팔은 여전히 자리를 잡지만 힘이 녹화와 다릅니다.

</details>
