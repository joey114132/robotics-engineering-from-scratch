# 안전 wrapper를 두른 학습 정책

> 학습된 모델을 평범한 안전 층으로 감싸고 로봇 팔을 미는 힘에 한계를 둡니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 30분

## 쉽게 말하면

learned policy는 카메라가 본 것으로 팔을 얼마나 밀지 고르는 프로그램이에요. 카메라 화면이 멈추면 팔은 마지막 화면에 따라 움직이다가 안전 한계를 넘어 밀어 버려요.

wrapper는 정책과 모터 사이에 끼우는 평범한 코드예요. 화면이 낡았다는 것을 알아채고 미는 힘을 서서히 없애요. 너무 큰 힘도 잘라 내요.

## 핵심 용어

- **Learned policy**: 로봇이 본 것을 행동으로 바꾸는 학습된 모델입니다.
- **Safety wrapper**: 정책과 모터 사이에서 모든 명령을 제한하는 평범한 코드입니다. 숫자가 아닌 출력(NaN)은 0으로 바꾸고 고친 횟수를 셉니다.
- **Clip**: 값을 범위 안으로 잘라 넣는 것입니다.
- **Rate limit**: step 한 번에 명령이 바뀔 수 있는 크기의 상한입니다.
- **Stale observation**: wrapper가 허용하는 것보다 오래된 카메라 화면입니다.

## 문제

학습된 모델이 팔이 얼마나 세게 밀지 고릅니다. 모든 테스트를 통과하지만 엉뚱한 출력 하나나 유실된 카메라 프레임 하나에 팔이 한계로 달려갑니다. 

## 개념

엉뚱한 출력 하나에 규칙 두 개가 작동합니다.

```text
모델이 요구한 힘                39.9 Nm
3을 넘지 않기                    3.0 Nm
마지막 힘 0.31, 변화 0.5까지     0.81 Nm
```

팔은 거의 느끼지 못합니다. 세 번째 규칙은 얼어붙은 카메라를 위한 것입니다. 화면이 3 step보다 오래되면 0을 요구합니다. 변화 규칙이 힘을 서서히 줄입니다.

```text
3.0  2.5  2.0  1.5  1.0  0.5  0.0
```

모델은 가장 비슷한 시연 다섯 개의 힘을 평균합니다. 다음에 무엇을 말할지는 아무도 모릅니다. wrapper의 규칙은 시험할 수 있습니다.

하지만 이 규칙은 힘을 제한할 뿐 위치를 제한하지는 않습니다. 모델이 3 Nm를 계속 요구하면 팔은 한계를 넘어갑니다.

![정책 시스템](../assets/diagram-policy-system.png)

*번호를 따라가세요. 파랑은 시연(Expert demos), 보라는 모델(Policy), 초록은 wrapper입니다. 노랑은 팔(Arm joint)과 팔을 보는 카메라(Camera picture)입니다.*

![고장 둘](../assets/diagram-policy-broken.png)

*빨강은 고장 두 가지입니다. 튀는 출력(Spike)과 끊긴 카메라(Camera lost)입니다. 초록은 wrapper가 바꾸어 놓은 결과입니다.*

[![팔 둘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*빨간 화살표는 미는 힘이고 빨간 막대는 한계입니다. 파란 팔은 wrapper가 없어서 막대를 넘습니다. 초록 팔에는 wrapper가 있습니다.*

![깨끗한 실행에서 wrapper가 거의 바꾸지 않는 그래프](../assets/fig-policy-result.png)

*고장이 없는 실행입니다. 회색 점선은 전문가(expert), 파랑은 모델(cloned policy)입니다. 주황 점선은 wrapper를 두른 것(cloned + wrapper)이고 거의 같습니다.*

![고장 뒤에도 wrapper가 joint를 한계 아래로 두는 그래프](../assets/fig-policy-faults.png)

*주황은 wrapper가 없을 때(no wrapper), 파랑은 있을 때(with wrapper)입니다. 점선은 한계(joint limit)인 1.3 rad입니다. 회색은 고장이 난 때입니다.*

<details><summary>The math (optional)</summary>

한 step은 0.02초입니다. 마지막 힘이 `u`일 때 출력은 `u + clip(clip(raw, -3, 3) - u, -0.5, 0.5)`입니다. 힘이 0이 되면 마찰이 팔을 세웁니다. 중력을 받는 팔이라면 0 대신 받치는 힘이 필요합니다.

</details>

## 만들기

```python
# the model: average the pushes of the 5 closest demonstrations
def fit(X, Y, k=5):
    def policy(obs):
        d = ((X - obs) ** 2).sum(1)
        return float(Y[np.argpartition(d, k)[:k]].mean())
    return policy

# the wrapper, last push 0.31: (39.9, age 0) -> 0.81. Last push 3.0: (3.0, age 4) -> 2.5
def __call__(self, raw, age):
    if age > self.max_age or not np.isfinite(raw):                # old picture or NaN: ask for zero
        raw, self.n["hold"] = 0.0, self.n["hold"] + 1
    c = float(np.clip(raw, -self.umax, self.umax))                # never harder than 3
    r = self.u + float(np.clip(c - self.u, -self.du, self.du))    # never change by more than 0.5
    self.n["clip"] += c != raw
    self.n["rate"] += r != c
    self.u = r
    return r
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/16-capstones/03-learned-policy-with-safety-wrapper -q
python3 phases/16-capstones/03-learned-policy-with-safety-wrapper/code/main.py
```

## 실제 도구로 보기

ROS 2의 로봇 하드웨어 구동 패키지인 ros2_control도 joint 명령을 제한합니다.

출처: [ros2_control joint limiting](https://control.ros.org/rolling/doc/ros2_control/hardware_interface/doc/joint_limiting.html), 2026년 11월 9일 확인.

## 결과물

`outputs/skill-policy-wrapper-audit.md`는 범위, 변화율, 낡은 관측을 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 힘은 한 step에 0.5까지만 바뀝니다. 마지막 힘이 0.81이고 모델이 3을 요구합니다. 모터에는 얼마가 갈까요?
2. 화면이 너무 오래됐을 때 힘이 2 Nm입니다. 몇 step 뒤에 0이 될까요?
3. `code/main.py`에서 `umax=UMAX`를 `umax=1.0`으로 바꾸세요. 고장이 없는 실행의 `clip` 횟수는 무엇을 말해 줄까요?

<details><summary>정답</summary>

1. 0.81 + 0.5 = 1.31 Nm입니다.
2. 2 / 0.5 = 4 step입니다.
3. 0에서 53으로 뜁니다. 멀쩡한 실행에도 wrapper가 끼어들므로 이 한계는 너무 빡빡합니다.

사이트 미션: `hold`는 0이고 peak q는 1.55로 wrapper가 없을 때의 1.47보다 나쁩니다. 팔이 낡은 화면을 믿고 변화 규칙 때문에 미는 힘을 늦게 멈춥니다.

</details>
