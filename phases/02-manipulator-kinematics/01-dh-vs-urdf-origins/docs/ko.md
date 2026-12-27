# DH 표와 URDF origin

> 책에서 베낀 로봇 팔 표가 왜 아무 경고 없이 틀린 위치를 줄 수 있는지 알게 됩니다.

**유형:** 만들기   **선수 지식:** 01/02 순기구학   **시간:** 약 15분

## 쉽게 말하면

DH 표는 작은 로봇 팔에서 link마다 앞 link에 어떻게 놓여 있는지 적은 표예요. 이 표를 읽는 규칙을 convention이라고 하는데 두 가지가 있어요. 이동한 다음 돌리는 방식과 돌린 다음 이동하는 방식이에요.

팔꿈치를 편 상태에서는 두 방식이 손을 같은 자리에 둬요. 팔꿈치를 굽히면 두 손이 갈라지는데 에러 메시지는 나오지 않아요.

## 핵심 용어

- **DH table**: Denavit-Hartenberg 표입니다. joint마다 숫자 네 개(길이 둘과 각도 둘)로 된 행이 하나씩 있어서 팔을 설명합니다.
- **Convention**: 표를 읽는 약속입니다. 같은 숫자도 convention에 따라 다르게 읽힙니다.
- **Twist (`alpha`)**: 다음 joint가 도는 선이 이 joint가 도는 선에 비해 얼마나 기울었는지입니다.
- **Forward kinematics (FK)**: joint 각도로부터 손이 어디에 있는지 계산하는 것입니다.
- **Joint offset (URDF origin)**: 로봇 설명 파일에서 joint가 앞 부품에서 얼마나 떨어져 있고 얼마나 돌아가 있는지입니다.
- **Zero pose**: 모든 joint 각도가 0인 팔의 자세입니다.

## 문제

교재에 나온 로봇 팔의 DH 표(link를 설명하는 숫자 표)를 그대로 옮겼습니다. zero pose가 맞아 보여서 넘어갔습니다. 나중에 다른 대부분의 pose에서 팔이 목표를 빗나가는데 에러 메시지는 없습니다.

## 개념

코드가 생각하는 손의 위치는 이 표가 정합니다. Craig의 convention(이동한 다음 회전)은 `i`행에 joint `i` 앞 link의 `a(i-1)`과 `alpha(i-1)`을 둡니다. standard convention(회전한 다음 이동)은 `a(i)`와 `alpha(i)`를 둡니다. 팔꿈치를 편 상태에서는 둘이 손을 같은 자리에 두므로 실수가 숨습니다.

link 두 개짜리 팔(0.4 m 다음에 0.3 m tool)을 Craig 행으로 적으면 이렇습니다.

```text
row   a (m)  alpha  d  theta
1     0      0      0  q1
2     0.4    0      0  q2
```

![한 팔의 세 가지 표기](../assets/diagram-three-ways.png)

*표를 한 방식으로 읽은 것, 다른 방식으로 읽은 것, 로봇 파일(URDF)입니다. 셋은 서로 맞아야 합니다.*

![조용히 틀리는 경로](../assets/diagram-silent-wrong.png)

*숫자 네 개를 검사하는 곳이 없어서 잘못 읽어도 정상으로 보입니다.*

![틀린 convention과 맞는 convention](../assets/fig-wrong-convention.png)

*왼쪽은 표 하나와 읽는 방법 둘입니다. 오른쪽은 팔꿈치를 굽히면 오차가 나타나는 모습입니다.*

[![어깨를 돌린 뒤 팔꿈치를 굽힘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*파랑은 표를 잘못 읽어서 초록에서 벗어납니다.*

<details><summary>The math (optional)</summary>

한 행에는 숫자 네 개가 있습니다. link 길이 `a`, 비틀림 `alpha`, 이동 `d`, 관절 각도 `theta`입니다.
Craig의 convention은 3장 3.4절에 있습니다. 위의 팔에서 어깨를 0.5 rad 돌리면 두 손은 같은 자리에 있습니다. 팔꿈치를 0.8 rad 굽히면 0.31 m 벌어집니다.

</details>

## 만들기

두 convention은 Craig와 standard라고 부릅니다. 각각 같은 움직임 네 개를 다른 순서로 곱합니다.

```python
def dh_craig(a, alpha, d, th):    return rx(alpha) @ tr(a,0,0) @ rz(th) @ tr(0,0,d)
def dh_standard(a, alpha, d, th): return rz(th) @ tr(0,0,d) @ tr(a,0,0) @ rx(alpha)
```

`craig_to_standard()`는 Craig 표를 standard 표로 바꿉니다. `craig_to_urdf()`는 로봇 파일의 offset으로 바꿉니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/01-dh-vs-urdf-origins -q
python3 phases/02-manipulator-kinematics/01-dh-vs-urdf-origins/code/main.py
```

## 실제 도구로 보기

URDF loader나 MuJoCo 모델은 offset을 읽으므로 datasheet의 DH 표를 먼저 변환하고 손의 위치를 무작위 pose 다섯 곳에서 비교하세요.

## 결과물

`outputs/skill-dh-convention-check.md`는 직접 유도하지 않은 DH 표를 받았을 때 쓰는 점검표입니다.

## 연습 문제

1. `code/main.py`에서 `q`의 팔꿈치(두 번째) 각도를 바꾸고 `craig`와 `wrong`이 갈라지는 것을 보세요.
2. 틀린 방식이 우연히 맞는 pose를 찾으세요.
3. 실제 팔이 `q = (0.5, 0.8)`일 때 손은 (0.43, 0.48)에 있습니다. 어느 읽기 방식(이동 먼저 또는 회전 먼저)이 맞나요?
