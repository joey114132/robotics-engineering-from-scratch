# 시뮬레이션 모바일 내비게이션

> 시뮬레이션 로버를 목표까지 몰아 보고 위치 추정이 점점 어긋나면 로버가 벽으로 가는 이유를 봅니다.

**유형:** 만들기   **선수 지식:** 08/01 차동 구동, 08/04 Pure Pursuit, 09/03 충돌 검사   **시간:** 약 30분

## 쉽게 말하면

로버는 자기가 어디에 있다고 믿는지를 보고 경로를 따라가요. 그 믿음은 바퀴가 돈 만큼을 더해서 만들고 이것을 odometry라고 해요. 바퀴 값을 조금 틀리게 읽으면 한 걸음마다 오차가 쌓여서 실제 로버는 경로를 벗어나 벽 쪽으로 가요.
위치를 아는 기둥 두 개로 믿음을 고칠 수 있어요.

## 핵심 용어

- **Odometry**: 바퀴가 돈 만큼을 더해서 위치를 추정하는 방법입니다.
- **Belief (`est`)**: 로버가 자기가 있다고 믿는 위치로, 실제 위치에서 벗어날 수 있습니다.
- **A-star**: A 뒤에 별표를 붙여 쓰기도 합니다. 격자에서 가장 짧은 경로를 찾는 탐색입니다.
- **Pure pursuit**: 경로 위 조금 앞의 점을 향해 조향하는 방법입니다.
- **Landmark**: 위치가 미리 알려져 있어서 로버가 보고 자기 위치를 고칠 수 있는 기둥입니다.
- **Pose**: 위치와 바라보는 방향입니다.

## 문제

로버가 깨끗한 경로를 따라 달렸는데 끝에서는 벽에 붙어 있습니다. 그런데도 화면은 로버가 경로 위에 있다고 말합니다.

## 개념

바퀴가 회전을 1초마다 0.03 rad씩 더 읽습니다. 로버는 1초에 0.6 m를 갑니다. 옆으로 얼마나 벗어날까요?

```text
시간   거리    방향 오차   절반    옆으로
1초    0.6 m   0.03 rad    0.015   0.01 m
5초    3 m     0.15 rad    0.075   0.23 m
10초   6 m     0.30 rad    0.15    0.90 m
```

옆으로 벗어난 거리는 간 거리 곱하기 방향 오차의 절반입니다. 오차가 0에서 시작해 커지기 때문입니다. 시간이 10배이면 100배 벗어납니다.

그래서 위치를 아는 기둥 두 개로 1초마다 믿음을 고칩니다. 매번 0에서 다시 시작하므로 조금만 벗어납니다.

계획이 먼저입니다. 벽을 로버 크기만큼 두껍게 하고 격자에서 경로를 찾아 짧게 줄입니다. 벽 모서리를 스치는 대각선 이동은 몸체가 긁히므로 쓰지 않습니다.

![A* 경로, 지름길, pure pursuit, 위치 추정으로 이어진 navigation 사슬](../assets/diagram-nav-system.png)

*번호를 따라가세요. 파랑은 지도(Room grid)이고 보라는 계획과 조향(route, Shortcuts, Pure pursuit)입니다. 노랑은 로버(Rover drives)입니다. 회색은 로버가 믿는 자기 위치(Guess)이고 로버는 이것을 보고 조향합니다.*

![같은 바퀴 오차에 landmark 보정이 없을 때와 있을 때](../assets/diagram-nav-broken.png)

*바퀴 오차는 양쪽이 같습니다. 빨강은 보정이 없고(no fix) 초록은 1초마다 보정합니다(fix every second).*

[![로버 둘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*옅은 로버는 믿음이고 늘 선 위에 있습니다. 실제 파란 로버는 휘어 나갑니다. 초록 로버는 1초마다 고칩니다.*

![계획한 경로와 로버가 실제로 간 경로](../assets/fig-nav-result.png)

*회색은 격자 경로(path), 파랑은 줄인 경로(after shortcuts), 주황은 실제로 간 길(driven path)입니다. 오른쪽은 계획에서 벗어난 거리(distance)입니다.*

![보정이 없으면 커지고 있으면 리셋되는 믿음의 drift](../assets/fig-nav-drift.png)

*지도에서 주황은 실제 길(true path)이고 점선은 믿음(belief)입니다. 오른쪽은 둘의 차이이고 주황은 보정이 없을 때(No fix), 파랑은 있을 때입니다.*

<details><summary>The math (optional)</summary>

회전 오차가 `w`이고 속도가 `v`이면 방향은 `w t`만큼 틀리고 옆으로는 약 `v w t^2 / 2`만큼 벗어납니다. `A*`는 지금까지의 거리에 남은 직선 거리를 더하고 합이 가장 작은 곳부터 살펴봅니다.

</details>

## 만들기

```python
# rover at (0.5, 0.5) facing right -> the posts are at (0, 9) and (9, 0) seen from it
def sense(pose, L, rng, sigma):
    return (L - pose[:2]) @ rot(pose[2]) + rng.normal(0, sigma, L.shape)

# the two posts as seen from (2, 3) facing 0.5 rad -> [2, 3, 0.5]
def pose_fix(L, body):
    th = np.arctan2(*(L[1] - L[0])[::-1]) - np.arctan2(*(body[1] - body[0])[::-1])   # facing: from the line between them
    return np.array([*(L[0] - rot(th) @ body[0]), th])                               # position: from the first post

# in drive(), every 0.05 s: what the wheels report, then the new belief
vm, wm = v * (1 + scale_err) + rng.normal(0, sigma), w + w_bias + rng.normal(0, sigma)
est = est + dt * np.array([vm * np.cos(est[2]), vm * np.sin(est[2]), wm])
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/16-capstones/02-mobile-navigation-sim -q
python3 phases/16-capstones/02-mobile-navigation-sim/code/main.py
```

## 실제 도구로 보기

ROS 2의 내비게이션 패키지인 Nav2에는 `use_astar` 스위치가 있는 NavFn planner가 있습니다.

출처: [Nav2 NavFn](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/planners_plugins/configuring_navfn/), 2026년 11월 9일 확인.

## 결과물

`outputs/skill-nav-drift-triage.md`는 계획 문제와 자세 추정 문제를 가리는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 1초마다 0.6 m 가고 바퀴가 0.03 rad씩 더 돈 것으로 읽습니다. 20초 뒤에 옆으로 얼마나 벗어날까요?
2. 격자 경로의 점은 77개이고 지름길을 쓰면 6개만 남습니다. 왜 그래도 될까요?
3. `code/main.py`에서 `fix_every=1.0`을 `fix_every=10.0`으로 바꾸세요. `bad + fix` 줄을 보세요. 여전히 안전할까요?

<details><summary>정답</summary>

1. 12 m x 0.3 = 3.6 m입니다. 시간이 두 배이면 네 배 벗어납니다.
2. 그 점을 지나치는 직선이 벽에 닿지 않을 때만 점을 뺍니다.
3. 아닙니다. 목표 오차는 0.14 m로 여전히 작지만 가는 길에 벽에 부딪힙니다.

사이트 미션: 여전히 부딪힙니다. 목표 오차는 4.84 m에서 1.70 m로 줄어듭니다.

</details>
