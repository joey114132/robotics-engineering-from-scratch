# 학습된 policy를 위한 안전 wrapper (Safety Wrapper)

> 학습된 모델과 모터 사이에 단순하고 검증할 수 있는 안전 장치를 두는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 13/02 행동 복제의 함정   **시간:** 약 15분

## 쉽게 말하면

장난감 자동차는 학습된 policy(예시로 훈련한 모델)가 내는 속도 명령을 받는데 이 policy는 가끔 엉뚱한 명령을 내놓아요. safety wrapper는 모터 앞에서 명령을 작게 하고 천천히 바뀌게 해요.

카메라 영상이 오래됐으면 wrapper는 마지막 명령을 되풀이하다가 자동차를 서서히 멈춰 세워요.

## 핵심 용어

- **Safety wrapper**: policy와 모터 사이에 놓여 모든 명령을 제한하는 고정된 층입니다.
- **Tick**: 제어 한 단계, 곧 보고 정하고 명령하는 한 바퀴입니다.
- **Clip**: 값을 범위 안으로 잘라 넣는 것입니다.
- **Rate limit**: tick 한 번에 명령이 바뀔 수 있는 크기의 상한입니다.
- **Fallback**: 화면이 너무 오래됐거나 출력이 NaN일 때 쓰는 안전한 명령입니다. 여기서는 정지입니다.
- **Fuzzing**: 코드가 깨지는지 보려고 무작위 입력을 마구 던지는 시험입니다.

## 문제

학습된 모델이 장난감 자동차를 몹니다. 가끔 NaN(숫자가 아님)이나 터무니없는 속도를 내놓기도 하고 카메라가 얼어붙어 낡은 화면을 보고 움직이기도 합니다. 그 명령이 최대 속도로 모터에 닿습니다.

## 개념

20번째 tick에서 목표로 잘 가던 policy가 반대 방향으로 8.0을 외칩니다. wrapper는 계산을 두 번 합니다.

```text
마지막 명령                   -0.48
policy의 외침                  8.0
-1과 1 사이로 자르기           1.0
마지막에서 0.2까지만          -0.28
```

외침은 0.05초짜리 tick 8번 동안 이어집니다. wrapper가 없으면 자동차가 8.0 x 8 x 0.05 = 3.2 m 뒤로 날아갑니다. 있으면 그 8 tick 동안 0.16 m만 밀립니다.

wrapper는 평범한 코드입니다. 같은 입력에는 언제나 같은 출력이 나오므로 마음껏 시험할 수 있습니다.

![wrapper 파이프라인](../assets/diagram-wrapper-pipeline.png)

*번호를 따라가세요. 노랑은 카메라 화면(Camera frame)이고 보라는 wrapper의 검사(Fresh enough?, Clip and cap)입니다. 빨강은 학습된 policy(Learned policy)이고 초록은 안전한 명령(Motor command)입니다.*

![프레임이 낡을수록 실행, 마지막 명령 유지, 정지로 내려가는 사다리](../assets/diagram-wrapper-ladder.png)

*초록은 새 화면(fresh)이고 policy를 씁니다. 노랑은 조금 늦은 화면(late)이고 마지막 명령을 되풀이합니다(Hold). 빨강은 너무 늦은 화면(over 10 ticks)이고 천천히 멈춥니다(Ramp down).*

![wrapper가 있을 때와 없을 때 반전된 명령 묶음의 영향](../assets/fig-wrapper-containment.png)

*주황은 wrapper가 없을 때이고 파랑은 있을 때입니다. 위는 명령(command)이고 회색 띠가 한계입니다. 아래는 위치(position)입니다. 오른쪽은 규칙마다 끼어든 횟수(interventions)입니다.*

[![화살표가 달린 자동차들](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색 화살표는 모터가 받는 명령입니다. 파랑 자동차는 외침을 그대로 받아 빨간 구역까지 밀려납니다. 초록 자동차에는 wrapper가 있습니다.*

<details><summary>The math (optional)</summary>

한계가 `lo`와 `hi`이고 변화 상한이 `s`일 때 출력은 `clip(clip(raw, lo, hi), last - s, last + s)`입니다. 마지막 출력이 한계 안에 있었다면 `raw`가 무엇이든 새 출력도 한계 안에 있습니다.

</details>

## 만들기

```python
# last command -0.48, policy says 8.0 -> returns -0.28 and logs "clip"
def act(self, t, obs, stamp, policy):
    raw, kind = None, None
    if obs is not None and t - stamp <= self.max_age:           # fresh picture: ask the policy
        self.last_good = t
        raw = policy(obs)
        if not np.isfinite(raw):                                # NaN or infinity
            target, kind = self.fallback, "nonfinite"
        else:
            target = float(np.clip(raw, self.lo, self.hi))      # 8.0 -> 1.0
            kind = "clip" if target != raw else None
    elif t - self.last_good > self.deadline:                    # no picture for more than 10 ticks
        target, kind = self.fallback, "fallback"
    else:
        target, kind = self.last_out, "hold"                    # a short gap: repeat the last command
    out = float(np.clip(target, self.last_out - self.max_step, self.last_out + self.max_step))   # 1.0 -> -0.28
    if out != target and kind is None:
        kind = "rate"
    if kind:
        self.log.append(dict(t=t, kind=kind, raw=raw, out=out))
    self.last_out = out
    return out
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/04-learned-policy-safety-wrapper -q
python3 phases/13-learning-for-robots/04-learned-policy-safety-wrapper/code/main.py
```

## 실제 도구로 보기

실제 제어기에는 이미 limiter가 들어 있습니다. ROS 2(로봇 소프트웨어 프레임워크)의 `joint_limits`가 그 예입니다.

출처: ROS Index, `joint_limits`(index.ros.org/p/joint_limits). 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-policy-safety-wrapper.md`는 policy와 모터 사이의 층을 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 명령은 -1에서 1 사이이고 한 번에 0.2까지만 바뀝니다. 마지막 명령이 0.5였고 policy가 -3을 말합니다. 모터에는 무엇이 갈까요?
2. fallback은 tick마다 명령을 0.2씩 줄입니다. 1.0에서 시작하면 몇 tick 뒤에 0이 될까요?
3. `code/main.py`에서 `deadline=10)`을 `deadline=5)`로 바꾸세요. 카메라는 15 tick 동안 꺼져 있습니다. `hold`와 `fallback` 횟수는 어떻게 바뀔까요?

<details><summary>정답</summary>

1. 자르면 -1이지만 0.2만 바뀔 수 있으므로 0.3입니다.
2. 1.0 / 0.2 = 5 tick입니다.
3. 10과 5에서 5와 10으로 바뀝니다. 낡은 명령을 더 일찍 버립니다.

사이트 미션: 늘어납니다. 9에서 11이 됩니다. `clip`도 20에서 28로 늘어납니다. 한계가 빡빡할수록 더 자주 끼어듭니다.

</details>
