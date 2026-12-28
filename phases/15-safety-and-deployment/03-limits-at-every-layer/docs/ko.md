# 계층별 한계 (Limits at Every Layer)

> 로봇이 우리가 시킨 것보다 조용히 느리게 움직이는 이유와 시작할 때 이를 잡아내는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

작업대 위 로봇 팔은 명령을 세 계층을 거쳐 받아요. planner는 경로를 그리고 controller는 모터를 밀고 drive는 모터에 붙은 전자장치예요. 계층마다 속도 한계가 있어요.

planner가 drive의 두 배 속도까지 허용하면 계획이 실제 팔보다 앞서가요. drive가 속도를 조용히 깎을 뿐이라 아무도 알려 주지 않아요. 가장 빡빡한 한계가 이겨요.

## 핵심 용어

- **Planner**: 경로를 그리고 요청할 속도를 정하는 계층입니다.
- **Controller**: 경로를 모터 명령으로 바꾸는 계층입니다.
- **Drive**: 모터에 붙은 전자장치이고 자기 hard limit을 지킵니다.
- **Clamp**: 값이 한계 안에 머물도록 잘라 내는 것입니다.
- **Effective limit**: 가장 빡빡한 계층이 정해서 관절이 실제로 느끼는 한계입니다.
- **Nested limits**: 계층마다 다음 계층보다 조금 덜 허용하는 구조이고 planner가 가장 빡빡합니다.

## 문제

계획 소프트웨어의 속도 한계를 3 rad/s로 올렸는데 팔은 여전히 그 절반으로 기어가고 에러도 남지 않습니다. 모터 전자장치의 더 낮은 한계가 속도를 조용히 깎았습니다.

## 개념

목표까지 1.4 rad입니다. planner는 팔이 3 rad/s로 간다고 생각합니다. drive는 1.5만 허용합니다.

```text
계획이 도착하는 때    1.4 / 3    = 0.47초
그때 팔은 많아야      1.5 x 0.47 = 0.7 rad
계획이 앞선 만큼      1.4 - 0.7  = 0.7 rad
```

시뮬레이션에서는 0.82입니다. 팔이 빨라지는 데도 시간이 걸리기 때문입니다. 어느 계층도 에러를 알리지 않습니다.

팔은 언제나 셋 가운데 가장 작은 한계를 느낍니다.

```text
        planner  controller  drive   느끼는 값
각도    2.2      1.8         2.0     1.8
속도    3.0      3.0         1.5     1.5
토크    없음     10          6       6
```

그래서 planner를 가장 빡빡하게, drive를 가장 느슨하게 둡니다. 그러면 계획이 실제와 맞습니다. 로봇이 움직이기 전에 시작 점검이 이웃한 계층을 비교합니다.

![nested 한계](../assets/diagram-limits-nested.png)

*번호를 따라가세요. 건강한 구성(Healthy)입니다. 파랑은 planner, 보라는 controller, 회색은 가장 느슨한 drive입니다. 노랑은 팔(Joint)입니다.*

![조용한 어긋남](../assets/diagram-limits-silent.png)

*빨강은 앞의 둘보다 적게 허용하는 drive(only 1.5)입니다. 초록은 이것을 알아채는 시작 점검(Startup check)입니다.*

[![목표 앞에서 멈춘 팔](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색은 목표인 2.0 rad입니다. 어두운 반투명 팔은 계획입니다. 파란 팔은 1.8에서 막힙니다. 초록 팔은 한계가 서로 맞습니다.*

![한계 구성](../assets/fig-limit-stack.png)

*파랑은 맞는 구성(aligned)이고 막대가 왼쪽에서 오른쪽으로 높아집니다. 주황은 어긋난 구성(mismatched)이고 어딘가에서 낮아집니다.*

![한계와 지연](../assets/fig-limit-lag.png)

*점선은 계획(planner reference)입니다. 파란 팔은 가까이 따라가고(aligned) 주황 팔은 뒤처집니다(mismatched).*

<details><summary>The math (optional)</summary>

느끼는 한계는 `min(planner, controller, drive)`이고 한계가 없는 계층은 건너뜁니다. 모든 값에서 `planner <= controller <= drive`이면 건강합니다. 건강한 한계에서는 0.12 rad만 뒤처집니다.

</details>

## 만들기

```python
# healthy limits -> [], the mismatched ones -> 3 rows
def check_limits(L):
    out = []
    for q in QUANTITIES:                                              # angle, speed, torque
        set_ = [(n, L[n][q]) for n in LAYERS if L[n].get(q) is not None]   # skip layers without a limit
        for (a, x), (b, y) in zip(set_, set_[1:]):                    # compare neighbours
            if x > y:
                out.append((q, a, b, x, y, f"{a}.{q} = {x} is looser than {b}.{q} = {y}: {b} wins silently"))
    return out

# mismatched limits -> stops the start-up with all 3 messages at once
def require_nested(L):
    bad = check_limits(L)
    if bad:
        raise ValueError("limit mismatch:\n" + "\n".join(r[-1] for r in bad))

# mismatched limits, "vel" -> (1.5, "drive")
def effective(L, q):
    return min((L[n][q], n) for n in LAYERS if L[n].get(q) is not None)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/15-safety-and-deployment/03-limits-at-every-layer -q
python3 phases/15-safety-and-deployment/03-limits-at-every-layer/code/main.py
```

## 실제 도구로 보기

실제 시스템은 한계를 로봇 설명 파일(URDF)과 controller 설정과 drive 자체 설정에 나눠 둡니다. 시작할 때 셋을 한 표에 모아 읽습니다.

## 결과물

`outputs/skill-limit-stack-audit.md`는 그 표를 만들고 보고서를 읽는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 속도 한계가 planner 1.0, controller 0.8, drive 2.0입니다. 팔은 얼마를 느끼고 어느 짝이 잘못됐을까요?
2. planner는 2 rad/s로 가고 drive는 1만 허용합니다. 0.5초 뒤에 계획은 적어도 얼마나 앞설까요?
3. `code/main.py`에서 `vel=3.0, tau=None)`을 `vel=3.0, tau=12.0)`으로 바꾸세요. 어떤 줄이 새로 나올까요?

<details><summary>정답</summary>

1. 0.8입니다. planner가 controller보다 느슨합니다.
2. (2 - 1) x 0.5 = 0.5 rad입니다.
3. `planner.tau = 12.0 is looser than controller.tau = 10.0: controller wins silently`입니다. 어긋남은 4개가 됩니다.

사이트 미션: 어긋남은 2개(각도와 토크)가 남고 지연은 0.82에서 0.12 rad로 줄어듭니다.

</details>
