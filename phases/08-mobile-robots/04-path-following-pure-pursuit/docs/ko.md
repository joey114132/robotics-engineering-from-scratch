# Pure Pursuit로 경로 따라가기 (Path Following with Pure Pursuit)

> 로봇이 앞쪽의 한 점을 겨냥해 경로를 따라가는 방법과 숫자 하나가 흔들림과 코너 절단을 맞바꾸는 이유를 알아봅니다.

**유형:** 만들기   **선수 지식:** 08/01 차동 구동과 Odometry   **시간:** 약 15분

## 쉽게 말하면

장난감 자동차가 바닥에 그린 선을 따라가요. 일정한 거리만큼 앞에 있는 선 위의 한 점을 향해 핸들을 돌려요. 그 거리가 lookahead예요.
점이 가까우면 옆으로 조금만 벗어나도 차가 크게 휙 돌아요. 바퀴가 늦게 반응해서 선을 지나쳐 버려요.

점이 멀면 방향을 부드럽게 고쳐요. 하지만 굽은 길 근처에서는 점이 모퉁이 너머에 있어서 차가 코너를 가로질러요.

## 핵심 용어

- **Pure pursuit**: 경로 위에서 일정 거리 앞의 점을 향해 로봇을 조향하는 방법입니다.
- **Lookahead (`Ld`)**: 겨냥하는 점이 로봇에서 적어도 이만큼 떨어져야 한다는 거리입니다. 곧게 잰 거리이며 조절하는 값은 이것 하나입니다.
- **Curvature (`k`)**: 경로가 얼마나 급하게 굽는지입니다. 급하게 돌수록 curvature가 큽니다.
- **Robot frame**: 로봇과 함께 움직이는 좌표계입니다. x는 앞, y는 왼쪽입니다.
- **Gain**: 같은 크기의 오차에 로봇이 얼마나 세게 보정하는지입니다.
- **Lag**: 조향 명령 뒤에 바퀴가 따라오기까지의 지연입니다.

## 문제

배달 로봇이 급한 코너가 있는 경로를 따라간다고 상상해 보세요. 가까운 점을 겨냥하면 직선에서 뱀처럼 흔들리고 먼 점을 겨냥하면 코너를 가로지릅니다.

## 개념

자동차 두 대가 선에서 왼쪽으로 0.6 m 떨어져 선과 나란히 서 있습니다. 저마다 겨냥하는 점까지 원을 그리며 갑니다. 그 원이 얼마나 급한지 계산합니다.

```text
2 x (옆 거리) / (거리)^2

0.6 m 앞을 겨냥:  2 x 0.6 / 0.6^2 = 3.3
                  반지름: 1 / 3.3  = 0.3 m
1.5 m 앞을 겨냥:  2 x 0.6 / 1.5^2 = 0.53
                  반지름: 1 / 0.53 = 1.9 m
```

가까운 점을 겨냥하면 여섯 배 급하게 돕니다.

![pure pursuit 한 step: 앞쪽 점을 보고 원을 따라 조향](../assets/diagram-pp-step.png)

*번호를 따라가세요. 파랑은 겨냥하는 점(Path point Ld ahead)입니다. 보라는 위의 계산(Curvature)이고 초록은 회전 속도(Turn rate)입니다. 노랑은 자동차가 그 원을 따라가는 것입니다.*

[![경로 옆에서 lookahead가 다른 두 자동차가 조향하는 모습](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑은 lookahead가 0.4 m이고 선을 넘나들며 흔들립니다. 초록은 1.5 m이고 완만하게 선에 붙습니다. 호박색 공은 겨냥하는 점입니다.*

바퀴는 명령을 늦게 따라가므로 급한 회전은 선을 지나칩니다.

```text
lookahead  선을 넘은 횟수  모서리에서 벗어남
0.4 m      10              0.17 m
1.5 m      1               0.41 m
4.0 m      0               1.37 m
```

![lookahead가 짧으면 흔들리고 길면 모서리를 자르는 모습](../assets/diagram-pp-tradeoff.png)

*회색은 하나뿐인 설정(Look-ahead distance)입니다. 빨강은 너무 짧거나(Too short) 너무 긴 것(Too long)입니다. 노랑은 그 결과이고 흔들리거나(wobble) 모서리를 자릅니다(cuts the corner).*

![lookahead 세 가지의 전체 경로와 모서리 확대](../assets/fig-lookahead-paths.png)

*파랑은 0.4 m, 초록은 1.5 m, 빨강은 4.0 m이고 점선은 따라갈 경로(path)입니다. 가운데는 모서리를 확대한 것(Zoom on the corner)입니다.*

<details><summary>The math (optional)</summary>

왼쪽으로 `y`, 거리 `d`에 있는 목표를 지나고 로봇의 방향에 접하는 원의 curvature는 `k = 2 y / d^2`입니다. 여기서는 `y = -0.6`이라 `k`가 음수이고 오른쪽으로 돕니다. 회전 속도는 `w = v k`이고 늦게 따라갑니다. 0.4 s마다 차이의 3분의 2가 줄어듭니다.

</details>

## 만들기

```python
# car at (0, 0.6), path along the x axis, ld 1.5 -> the point (1.38, 0)
def lookahead_point(path, pos, ld):
    i = np.linalg.norm(path - pos, axis=1).argmin()                         # nearest path point
    far = np.nonzero(np.linalg.norm(path[i:] - pos, axis=1) >= ld)[0]
    return path[i + far[0]] if len(far) else path[-1]                       # none left: the end

# car at (0, 0.6) facing along x, target (0, 0) -> -3.33, a hard right turn
def curvature(pose, target):
    dx, dy = target - pose[:2]
    y = -np.sin(pose[2]) * dx + np.cos(pose[2]) * dy                        # how far to the left
    return 2 * y / (dx * dx + dy * dy)

# scores +1, -1, -1, +1 -> 2 crossings
def sign_changes(x, dead=0.02):
    s = np.sign(x[np.abs(x) > dead])
    return int((s[1:] != s[:-1]).sum())
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/08-mobile-robots/04-path-following-pure-pursuit -q
python3 phases/08-mobile-robots/04-path-following-pure-pursuit/code/main.py
```

## 실제 도구로 보기

Nav2는 로봇 내비게이션 패키지이고 pure pursuit 제어기가 들어 있습니다. README는 알맞은 거리가 로봇 크기와 속도에 달려 있다고 설명합니다.

출처: Nav2 `nav2_regulated_pure_pursuit_controller` README, github.com/ros-navigation/navigation2, 2026년 11월 9일에 열어 확인했습니다.

## 결과물

`outputs/skill-pure-pursuit-tuning.md`는 흔들린 횟수와 모서리를 자른 거리로 `Ld`를 정하는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 겨냥하는 점이 2 m 떨어져 있고 왼쪽으로 0.5 m 옆입니다. 휘는 정도는 2 x 옆 거리 / 거리^2입니다. 원의 반지름은 얼마일까요?
2. 옆 거리는 그대로이고 겨냥하는 점이 절반 거리로 가까워집니다. 몇 배 급하게 돌까요?
3. `code/main.py`에서 `tau=0.4`를 `tau=0.1`로 바꾸세요. 바퀴가 더 빨리 따라갑니다. 0.4 m 자동차는 선을 몇 번 넘을까요?

<details><summary>정답</summary>

1. 2 x 0.5 / 2^2 = 0.25이므로 1 / 0.25 = 4 m입니다.
2. 거리를 제곱하므로 네 배입니다.
3. 10번이 아니라 한 번입니다. 흔들림은 늦은 바퀴 때문에 생깁니다.

사이트 미션: 0.79 m이고 0.41 m와 1.37 m 사이입니다.

</details>
