# 샘플링 한계 (The Sampling Limit)

> 종이 위에서는 잘 되는 브레이크가 왜 로봇 관절을 윙윙거리게 하는지, 그리고 그것을 미리 알아내는 방법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

작은 로봇 팔이 팔꿈치에서 흔들리고 모터가 브레이크를 건다고 해 보세요. 컨트롤러(팔을 움직이는 프로그램)는 속도를 한 번 읽고 다음에 읽을 때까지 그 속도의 반대쪽으로 같은 힘을 계속 줘요.

힘이 약하면 팔이 서서히 멈춰요. 힘이 세거나 팔이 가볍거나 다음에 읽을 때까지 오래 기다리면 팔이 멈춘 뒤에도 힘이 이어져서 팔을 반대쪽으로 밀어 버려요.

## 핵심 용어

- **Torque**: 모터가 관절을 돌리는 힘입니다.
- **Damper**: 속도에 비례하는 torque로 속도를 거슬러 미는 브레이크입니다.
- **Damping gain (`kd`)**: damper가 얼마나 세게 브레이크를 거는지입니다.
- **Tick (`dt`)**: 제어 한 단계로 00/06의 time step과 같습니다.
- **Inertia (`J`)**: 관절의 속도를 올리거나 줄이기가 얼마나 어려운지입니다.
- **Host**: 컨트롤러 loop를 돌리는 컴퓨터입니다.

## 문제

로봇 관절이 흔들려서 브레이크를 올렸더니 이번에는 관절이 윙윙거립니다. 컨트롤러는 한 단계에 한 번 속도를 읽고 그 힘을 그대로 유지하므로 브레이크는 이미 한 단계 지난 속도를 거슬러 계속 힘을 냅니다.

## 개념

한 단계를 손으로 계산해 봅니다. 관절의 inertia는 0.02이고 브레이크 `kd`는 30입니다. 한 단계는 0.001초이고 속도는 1입니다.

```text
힘        = -30 x 1 = -30
속도 변화 = -30 x 0.001 / 0.02 = -1.5
새 속도   = 1 - 1.5 = -0.5
```

브레이크가 속도의 1.5배를 덜어 내서 팔이 이제 거꾸로 움직입니다. 이 1.5가 핵심 숫자 `r`입니다.

![낡은 속도](../assets/diagram-stale-command.png)

*번호를 따라가세요. 파랑은 속도를 읽는 것(Read the joint speed)입니다. 보라는 힘을 계산하는 것(Compute torque)입니다. 노랑은 그 힘을 한 단계 내내 유지하는 것(Hold that torque)입니다. 빨강은 속도가 이미 변했는데(already changed) 힘은 그대로라는 뜻입니다.*

단계마다 속도에 1 - r을 곱합니다.

```text
kd   r     단계마다의 속도
10   0.5   1   0.5   0.25   부드러움
20   1     1   0     0      바로 멈춤
30   1.5   1  -0.5   0.25   윙윙거림
50   2.5   1  -1.5   2.25   폭주
```

![r의 세 구간](../assets/diagram-r-zones.png)

*초록은 부드러운 구간이고 `r`이 1까지입니다. 노랑은 부호가 뒤집히지만(flips) 속도가 줄어드는 구간입니다. 빨강은 속도가 커지는(grows) 구간이고 `r`이 2부터입니다.*

![tick별 속도](../assets/fig-r-response.png)

*왼쪽에서 파랑(0.5)은 서서히 줄고 회색 점선(1)은 바로 멈춥니다. 주황(1.5)과 분홍(1.9)은 부호가 뒤집힙니다. 오른쪽은 `r`에 따라 속도에 곱하는 수(velocity factor)이고 파란 띠 안에서는 속도가 줄어듭니다.*

관절이 가벼울수록 `r`이 커서 먼저 윙윙거립니다.

[![같은 kd를 건 가벼운 팔과 무게를 단 팔](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*브레이크는 같습니다. 파란 팔은 가벼워서 윙윙거립니다. 초록 팔은 호박색 추를 달아 inertia가 세 배라서 미끄러지듯 멈춥니다.*

<details><summary>The math (optional)</summary>

`v+ = v (1 - r)`이고 `r = dt kd / J`입니다. 여기서 `J`는 Jacobian이 아니라 inertia입니다. 한계는 `kd = J / dt`(부드러움)와 `2 J / dt`(안정)이고 이 관절에서는 20과 40입니다.

</details>

## 만들기

```python
def step_damper(v: float, J: float, kd: float, dt: float) -> float:   # step_damper(1, 0.02, 30, 0.001) gives -0.5
    return v * (1.0 - dt * kd / J)   # the same as v - r * v

def simulate_damper(v0: float, J: float, kd: float, dt: float, n: int) -> list[float]:   # 1, -0.5, 0.25, -0.125 ...
    v = [v0]
    for _ in range(n):
        v.append(step_damper(v[-1], J, kd, dt))
    return v

def classify(J: float, kd: float, dt: float) -> str:   # kd 10: "smooth"   kd 30: "chatter"   kd 50: "divergent"
    r = dt * kd / J
    if r <= 1.0 + 1e-9:   # 1e-9: a tiny allowance for rounding
        return "smooth"
    if r < 2.0:
        return "chatter"
    return "divergent"
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/03-dynamics-and-control/01-the-sampling-limit -q
python3 phases/03-dynamics-and-control/01-the-sampling-limit/code/main.py
```

## 실제 도구로 보기

많은 모터 drive는 안쪽에서 훨씬 빠른 loop를 하나 더 돌립니다. 그 loop에서 damping을 계산하면 `dt`가 훨씬 작아서 `r`이 줄어듭니다. 그렇게 할 수 없으면 `kd`를 낮추거나 loop를 더 빠르게 돌리세요.

## 결과물

`outputs/skill-sampling-limit-check.md`는 설정 파일에서 damping이 걸린 모든 관절의 `r`을 계산하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 관절이 세 배 무거워져 inertia가 0.06입니다. `kd`는 30이고 한 단계는 0.001초입니다. `r`은 얼마이고 관절이 윙윙거릴까요?
2. 가벼운 손목의 inertia가 0.001이고 한 단계는 0.001초입니다. 부호를 뒤집지 않는 가장 큰 `kd`는 얼마일까요?
3. `code/main.py`에서 `(10, 30, 50)`을 `(40,)`으로 바꾸세요. 속도는 어떻게 될까요?

<details><summary>정답</summary>

1. 30 x 0.001 / 0.06 = 0.5입니다. 윙윙거리지 않고 1, 0.5, 0.25로 줄어듭니다.
2. `r`이 1일 때이므로 `kd` = 0.001 / 0.001 = 1입니다.
3. `r`이 2라서 1과 -1 사이를 영원히 오갑니다. 줄어들지 않으므로 코드는 divergent(발산)라고 답합니다. 나중에 숫자를 되돌리세요.

사이트 미션: `r` = 25 x 0.001 / 0.02 = 1.25이므로 한 단계 뒤의 속도는 1 - 1.25 = -0.25입니다.

</details>
