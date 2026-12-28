# Euler 각도와 Gimbal Lock

> 도구가 바로 아래로 기울면 roll, pitch, yaw 숫자가 왜 갑자기 튀는지 알게 됩니다.

**유형:** 만들기   **선수 지식:** 01/01 회전과 SE(3), 01/03 축-각과 Quaternion   **시간:** 약 15분

## 쉽게 말하면

카메라가 겹쳐진 고리 세 개(gimbal, 자이로스코프 장난감 같은 것) 안에 있어요. 고리 하나는 카메라를 수직선 둘레로 돌리고 하나는 기울이고 하나는 보는 선을 축으로 굴려요. 바로 아래로 기울이면 고리 두 개가 같은 선을 축으로 화면을 돌리게 되어 방향 하나가 사라져요.

그 자세 근처에서는 같은 화면을 두 가지 다른 고리 설정으로 만들 수 있어요. 각도를 읽는 코드는 그중 하나를 고르기 때문에 yaw와 roll 값이 갑자기 뛰어요.

## 핵심 용어

- **Roll, pitch, yaw**: 앞쪽 축, 옆쪽 축, 수직 축 둘레로 도는 회전입니다.
- **Euler angles**: 오일러 각입니다. 자세를 정해진 순서의 회전 세 개로 적은 것입니다. 예를 들어 roll, pitch, yaw 순서입니다.
- **Gimbal**: 짐벌입니다. 어느 방향으로든 돌 수 있게 해 주는 겹쳐진 고리 세 개입니다.
- **Gimbal lock**: 짐벌 잠김입니다. 고리 두 개가 나란해져서 돌릴 수 있는 방향 하나를 잃은 자세입니다.
- **Euler rates**: 각 고리가 도는 빠르기입니다.

## 문제

로봇에 달린 카메라가 roll, pitch, yaw 세 각도를 보고합니다. 바로 아래로 기울어지는 순간 숫자 둘이 갑자기 튀거나 팔 제어 프로그램이 관절을 말도 안 되게 빠르게 돌리라고 요구합니다.

## 개념

많은 로봇 센서가 이 세 각도로 자세를 알려 주는데 한 자세 근처에서는 숫자가 의미를 잃습니다. 바로 아래를 보는 자세이고 이때 pitch는 90도입니다.

![고리가 방향 하나를 잃습니다](../assets/diagram-gimbal-rings.png)

*파랑, 보라, 초록은 차례로 바깥(outer), 가운데(middle), 안쪽(inner) 고리(ring)입니다. 빨강은 pitch 90도에서 고리가 나란해진(rings align) 모습입니다. 그러면 노란 상자처럼 고리 두 개가 한 선(one line) 둘레로 돕니다.*

이때 roll과 yaw는 같은 선 둘레로 서로 반대로 화면을 돌립니다. 그래서 yaw에서 roll을 뺀 값만 의미가 있습니다.

```text
바로 아래를 볼 때 (radian)
roll   yaw    yaw - roll
0.4    0.9    0.5
0      0.5    0.5    같은 화면
0.1    0.6    0.5    같은 화면
0.4    0.6    0.2    다른 화면

바로 위를 볼 때는 yaw + roll을 씀
```

[![고리 장치 두 개, 한 자세](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*왼쪽은 roll 고리를 돌렸고 오른쪽은 yaw 고리를 반대쪽으로 돌렸습니다. 호박색 날개를 보면 두 카메라의 자세가 같습니다.*

각도를 다시 읽는 코드는 pitch를 -90도와 90도 사이로만 적습니다. 그래서 바로 아래를 지나면 다른 설정으로 바꿔 적어야 합니다.

```text
실제 기울기   읽은 pitch   읽은 roll, yaw
89            89           0, 0
91            89           180, 180
```

![매끄러운 회전, 점프](../assets/diagram-angle-jump.png)

*노랑은 매끄럽게 기울어지는 모습(Tilt)입니다. 파랑에서 읽는 코드가 적는 방식을 바꾸고(Reader flips spelling) 빨강에서 숫자가 180도 튑니다(jump 180). 초록이 해결책입니다. 각도 대신 회전 행렬(R)이나 quaternion을 저장합니다(Store).*

고리는 점점 더 빨리 돌아야 합니다. 잃어버린 방향으로 1초에 1 radian을 돌리려면 가장 빠른 고리는 1 / cos(pitch)만큼 빨라야 합니다.

```text
60도      1 / 0.5    =   2
85도      1 / 0.0872 =  11.5
89.9도    1 / 0.00175 = 약 570
```

![점프와 rate 폭주](../assets/fig-gimbal-lock.png)

*왼쪽 그래프에서 pitch(회색)는 90도에서 되돌아오고 roll(주황)과 yaw(파란 점선)는 함께 튑니다. 오른쪽 그래프에서는 고리 세 개의 빠르기를 합친 값(주황)이 1 / cos(pitch)(회색)처럼 치솟습니다.*

<details><summary>The math (optional)</summary>

고리의 빠르기를 카메라가 도는 빠르기로 바꾸는 표가 있습니다. 이 표의 determinant는 `cos(pitch)`입니다. 90도에서는 0이 되고 이때 방향 하나를 잃습니다.

</details>

## 만들기

```python
def euler_to_R(roll, pitch, yaw):   # three angles in radians to one rotation; roll is applied first
    return _rot(2, yaw) @ _rot(1, pitch) @ _rot(0, roll)

def R_to_euler(R, tol=1e-9):   # back to (roll, pitch, yaw, locked); straight down, roll 0.4 and yaw 0.9 come back as 0 and 0.5
    pitch = np.arcsin(np.clip(-R[2, 0], -1, 1))   # always between -90 and 90 degrees
    if abs(R[2, 0]) > 1 - tol:   # straight up or down: only one angle is left, so roll is set to 0
        return 0.0, pitch, np.arctan2(-R[0, 1], R[1, 1]), True
    return np.arctan2(R[2, 1], R[2, 2]), pitch, np.arctan2(R[1, 0], R[0, 0]), False
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/01-math-foundations/05-euler-angles-and-gimbal-lock -q
python3 phases/01-math-foundations/05-euler-angles-and-gimbal-lock/code/main.py
```

## 실제 도구로 보기

Python 도구인 SciPy에 `as_euler`가 있습니다. lock에서는 경고를 내므로 각도가 아니라 회전을 비교하세요.

## 결과물

`outputs/skill-euler-angle-audit.md`는 제어와 기록 코드에서 Euler 각도를 쓰는 곳을 찾는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 카메라가 바로 아래를 보고 있고 roll은 10도, yaw는 30도입니다. roll이 0도라면 yaw가 몇 도일 때 같은 화면일까요?
2. 각도는 그대로인데 바로 위를 봅니다. roll이 0도라면 yaw는 몇 도일까요?
3. 실제 기울기가 120도이고 roll과 yaw는 0도입니다. 읽는 코드는 무엇을 보고할까요?

<details><summary>정답</summary>

1. 30 - 10 = 20도입니다.
2. 30 + 10 = 40도입니다.
3. pitch는 180 - 120 = 60도이고 roll과 yaw는 둘 다 180도입니다. 같은 화면을 다른 방식으로 적은 것입니다.

사이트 미션: 같습니다. 둘 다 yaw - roll이 0.5라서 0.5가 두 번 나옵니다.

</details>
