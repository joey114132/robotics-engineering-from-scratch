# 고장 유형 (Failure Modes)

> 로봇 관절이 조용히 고장 나는 방식과 각각을 일찍 알아채는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

작업대 위 로봇 팔이 목표를 향해 움직이는 중에 센서가 얼어붙었다고 해 보세요. 얼어붙은 값은 계속 팔이 빠르다고 말해요. 그래서 controller(모터를 움직이는 프로그램)는 계속 브레이크를 걸고 그 브레이크가 팔을 hard stop 쪽으로 도로 밀어붙여요.
controller는 고장 나지 않았어요. 잘못된 값을 그대로 따랐을 뿐이에요.

## 핵심 용어

- **Fault injection**: 어떻게 되는지 보려고 센서나 명령이나 타이밍을 일부러 망가뜨리는 일입니다.
- **PD controller**: 관절을 스프링처럼 목표 쪽으로 당기고 속도에 맞춰 브레이크를 거는 프로그램입니다.
- **Hard stop**: 관절의 움직임 끝을 막는 블록입니다.
- **Torque**: 모터가 관절을 돌리려고 주는 비트는 힘입니다.
- **Saturation**: 명령이 모터의 최대치에서 잘려 모터가 요구만큼 세게 밀지 못하는 현상입니다.
- **Monitor**: controller가 볼 수 있는 신호로 경보를 내는 값싼 검사입니다.

## 문제

일주일 내내 잘 움직이던 로봇 팔이 갑자기 hard stop에 부딪히는데 로그에는 에러가 없습니다.

## 개념

controller는 규칙 하나로 힘을 정합니다. 목표까지 남은 거리의 40배에서 속도의 4배를 뺍니다. 목표는 1 rad입니다. 0.3초에 센서가 각도 0.795, 속도 3.71에서 얼어붙습니다.

```text
당기는 힘   40 x (1 - 0.795) =  8.2
브레이크     4 x 3.71        = 14.8
미는 힘      8.2 - 14.8      = -6.6 Nm
```

팔은 곧 느려지지만 센서 값은 그대로입니다. 그래서 힘이 -6.6에 머물고 팔을 뒤로 밀어 hard stop에 부딪히게 합니다.

로봇 팔은 사람과 자기 자신을 다치게 할 수 있습니다. 그러니 무엇을 막을지 정하기 전에 어떻게 고장 나는지 알아야 합니다. 이 팔을 다섯 가지로 망가뜨리고 값싼 검사가 경보를 내는 시각을 잽니다.

```text
결함          망가지는 것            stop에 닿음  경보     끝 오차
부호 틀림     미는 힘이 거꾸로       0.46초       0.21초   3.00 rad
센서 얼음     센서 값이 멈춤         1.30초       0.35초   3.00 rad
값 끊김       센서 값이 잠깐 사라짐  0.51초       0.30초   0.00 rad
지연          센서 값이 늦게 옴      안 닿음      0.30초   0.45 rad
약한 모터     미는 힘이 작게 잘림    안 닿음      2.00초   0.19 rad
```

![결함 위치](../assets/diagram-fault-points.png)

*빨강은 결함이 들어오는 곳입니다. 부호 틀림(Wrong sign), 모터 한계(Saturation), 잘못된 값(Bad reading)이 있습니다. 보라는 controller, 회색은 모터(Motor)와 센서(Sensor), 노랑은 관절(Joint)입니다.*

[![부호가 틀린 팔이 목표 반대쪽으로 달려가는 모습](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색은 목표입니다. 파란 팔은 부호가 틀려서 검은 stop으로 달려갑니다. 그 전에 빨간 램프가 켜집니다. 초록 팔은 정상입니다.*

![결함별 응답](../assets/fig-fault-responses.png)

*주황은 결함이 있는 팔입니다. 첫 칸(none)은 결함이 없는 팔이라 파랑입니다. 점선은 정상 팔(healthy)입니다. 파란 세로선은 경보(alarm)이고 검은 선은 stop입니다.*

![피해와 경고](../assets/fig-fault-ranking.png)

*주황은 끝에 남은 오차(error left)입니다. 파랑은 첫 경보(first alarm)이고 회색은 팔이 stop에 닿는 때(joint reaches limit)입니다. 파랑이 늘 먼저입니다.*

![어떤 값싼 검사가 어떤 센서 고장을 잡는지](../assets/diagram-fault-checks.png)

*보라는 값싼 검사 네 가지이고 빨강은 그 검사가 잡는(catches) 결함입니다.*

<details><summary>The math (optional)</summary>

관절은 `J qdd = tau - b qd`를 따릅니다. 토크는 10 Nm에서 잘리고 stop은 2와 -2 rad에 있습니다. 부호가 틀리면 스프링이 목표에서 멀어지는 쪽으로 밀어서 오차가 스스로 커집니다.

</details>

## 만들기

```python
# in simulate(): a stuck sensor repeats its last angle and speed for ever
if fault == "stuck" and on:
    held = held or (q, qd)
    qm, qdm = held                  # frozen at (0.795, 3.71) -> push -6.6 Nm

# a run that ends 3 rad off at the stop -> peak 2.0, final_err 3.0, hit True
def metrics(run, q_ref=P["q_ref"], q_lim=P["q_lim"]):
    hit = np.nonzero(np.abs(run[:, 1]) >= q_lim)[0]
    return dict(peak=float(np.abs(run[:, 1]).max()), final_err=float(abs(run[-1, 1] - q_ref)),
                hit=bool(len(hit)), t_limit=float(run[hit[0], 0]) if len(hit) else None)

# simulate("stuck") -> 0.35 s, simulate("none") -> None (no alarm)
def alarm_time(run, q_ref=P["q_ref"], dt=1e-3):
    t, tau, r = run[:, 0], run[:, 3], run[:, 4]                     # time, push, sensor reading
    e, w, g = np.abs(q_ref - r), int(0.05 / dt), int(0.1 / dt)
    for i in range(g, len(t)):
        frozen = np.ptp(r[i - w:i + 1]) == 0 and abs(tau[i]) > 0.5  # reading flat while pushing
        jump = abs(r[i] - r[i - 1]) > 0.3                           # reading leaps in one tick
        growing = e[i] - e[i - g] > 0.3                             # much worse than 100 ms ago
        late = t[i] >= 2.0 and e[i] > 0.1                           # not there after 2 s
        if frozen or jump or growing or late:
            return float(t[i])
    return None
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/15-safety-and-deployment/01-failure-modes -q
python3 phases/15-safety-and-deployment/01-failure-modes/code/main.py
```

## 실제 도구로 보기

같은 주입을 MuJoCo 관절이나 ROS 2 노드에서도 할 수 있습니다.

## 결과물

`outputs/skill-fault-injection-review.md`는 결함 다섯 가지와 monitor마다 던질 질문을 적은 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 미는 힘은 40 x 남은 각도 - 4 x 속도이고 모터의 한계는 10 Nm입니다. 남은 각도가 0.5, 속도가 2에서 얼어붙으면 미는 힘은 얼마일까요?
2. 부호가 틀렸을 때 경보는 0.21초, stop은 0.46초입니다. 얼마나 미리 알 수 있을까요?
3. `code/main.py`에서 `ranked()`를 `ranked(t_fault=2.0)`으로 바꾸세요. 팔이 자리를 잡은 뒤에 센서가 얼어붙습니다. `stuck`은 어떻게 될까요?

<details><summary>정답</summary>

1. 40 x 0.5 - 4 x 2 = 12 Nm이고 모터의 한계인 10에서 잘립니다.
2. 0.25초입니다.
3. 4위로 내려가고 0.009 rad만 벗어납니다. 얼어붙은 값이 이미 맞는 값이었습니다.

사이트 미션: 4위에서 3위로 올라갑니다. 0.3초 늦으면 팔이 stop에 닿고 2.577 rad 벗어난 채 끝납니다.

</details>
