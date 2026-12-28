# DH 표와 URDF origin

> 책에서 베낀 로봇 팔 표가 왜 아무 경고 없이 틀린 위치를 줄 수 있는지 알게 됩니다.

**유형:** 만들기   **선수 지식:** 01/02 순기구학   **시간:** 약 15분

## 쉽게 말하면

DH 표는 작은 로봇 팔에서 link마다 앞 link에 어떻게 놓여 있는지 적은 표예요. 이 표를 읽는 규칙을 convention이라고 하는데 두 가지가 있어요. 옮긴 다음 돌리는 방식과 돌린 다음 옮기는 방식이에요.

팔꿈치를 편 상태에서는 두 방식이 손을 같은 자리에 둬요. 팔꿈치를 굽히면 두 손이 갈라지는데 에러 메시지는 나오지 않아요.

## 핵심 용어

- **DH table**: DH 표(Denavit-Hartenberg 표)입니다. 관절마다 숫자 네 개(길이 둘과 각도 둘)로 된 행이 하나씩 있어서 팔의 모양을 설명합니다.
- **Convention**: 표를 읽는 약속입니다. 같은 숫자도 약속에 따라 다르게 읽힙니다.
- **Twist (`alpha`)**: 비틀림입니다. 다음 관절이 도는 선이 이 관절이 도는 선에 비해 얼마나 기울었는지를 말합니다.
- **Forward kinematics (FK)**: 순기구학입니다. 관절 각도로부터 손이 어디에 있는지 구하는 계산입니다.
- **Joint offset (URDF origin)**: 로봇 설명 파일에서 관절이 앞 부품에서 얼마나 떨어져 있고 얼마나 돌아가 있는지를 적은 값입니다.
- **Zero pose**: 모든 관절 각도가 0인 팔의 자세입니다.

## 문제

교재에 나온 로봇 팔의 DH 표를 그대로 옮겼습니다. zero pose가 맞아 보여서 넘어갔습니다. 나중에 다른 자세에서는 대부분 팔이 목표를 빗나가는데 에러 메시지는 없습니다.

## 개념

코드가 생각하는 손의 위치는 이 표가 정합니다. 아래는 길이 0.4 m인 link 끝에 0.3 m 도구가 달린 팔의 표입니다.

```text
행   a (옮기기)  alpha  d  theta (돌리기)
1    0           0      0  어깨
2    0.4         0      0  팔꿈치

Craig 방식:    i행에 a(i-1), alpha(i-1)
               (관절 i 앞에 있는 link)
standard 방식: i행에 a(i), alpha(i)
               (관절 i 뒤에 있는 link)
이 표는 Craig 방식으로 적었습니다
```

어깨는 0도로 두고 팔꿈치를 90도 굽혀 똑바로 위를 향하게 합니다. 2행을 따라간 다음 도구를 더합니다.

```text
옮긴 다음 돌리기 (Craig)
x쪽으로 0.4 옮김       (0.4, 0)
위를 보게 돌림         (0.4, 0)
도구 0.3만큼 위로      (0.4, 0.3)  맞음

돌린 다음 옮기기 (standard)
위를 보게 돌림         (0, 0)
위로 0.4 옮김          (0, 0.4)
도구 0.3만큼 위로      (0, 0.7)    틀림
```

[![어깨를 돌린 뒤 팔꿈치를 굽힘](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록 팔은 표를 맞게 읽고 파란 팔은 틀리게 읽습니다. 호박색 공이 맞는 자리입니다. 어깨만 돌 때는 둘 다 맞고 팔꿈치를 굽히면 파란 손만 벗어납니다.*

![조용히 틀리는 경로](../assets/diagram-silent-wrong.png)

*파랑은 Craig 방식으로 적은 표(Table written for Craig)입니다. 보라는 다른 방식으로 읽는 코드(Routine written for standard)입니다. 노랑은 에러 없이 자세가 나온다는 뜻(no error)입니다. 초록은 zero pose에서 손이 맞는 것이고 빨강은 팔꿈치를 0.8 rad 굽혔을 때 0.31 m 벗어난 것입니다.*

![틀린 convention과 맞는 convention](../assets/fig-wrong-convention.png)

*왼쪽에서 파랑은 맞게 읽은 팔(right)이고 주황 점선은 틀리게 읽은 팔(wrong)입니다. 오른쪽은 손끝 오차(tip position error)이고 zero pose에서 0이었다가 관절을 굽힐수록 커집니다.*

한 방식으로 적은 표는 다른 방식의 표로 바꿀 수 있습니다. URDF 파일에는 이런 약속이 필요 없습니다. 관절마다 부모에서 잰 위치(xyz)와 돌아간 각도(rpy)를 적고 관절이 도는 축을 적기 때문입니다.

![한 팔의 세 가지 표기](../assets/diagram-three-ways.png)

*파랑은 팔 하나입니다. 보라는 그 팔을 적는 세 가지 방법입니다. DH 표 두 가지와 URDF의 origin입니다. 초록은 셋이 모두 같은 손 위치(Same hand position)를 내야 한다는 뜻입니다.*

<details><summary>The math (optional)</summary>

Craig 방식은 Craig 교재 3장 3.4절에 있습니다. `d`는 관절이 도는 축을 따라 옮기는 거리입니다.

</details>

## 만들기

두 함수는 같은 움직임 네 개를 다른 순서로 합니다.

```python
def dh_craig(a, alpha, d, th):   # slide a, then turn th. dh_craig(0.4, 0, 0, np.pi / 2) ends at (0.4, 0)
    return rx(alpha) @ tr(a, 0, 0) @ rz(th) @ tr(0, 0, d)

def dh_standard(a, alpha, d, th):   # turn th, then slide a. The same numbers end at (0, 0.4)
    return rz(th) @ tr(0, 0, d) @ tr(a, 0, 0) @ rx(alpha)

def fk_dh(rows, q, convention, base=None, tool=None):   # walks the table row by row and returns the hand's pose
    step = {"craig": dh_craig, "standard": dh_standard}[convention]   # you choose; nothing checks the choice
    T = np.eye(4) if base is None else base
    for (a, al, d, th), qi in zip(rows, q):
        T = T @ step(a, al, d, th + qi)
    return T if tool is None else T @ tool
```

같은 파일의 `craig_to_standard()`와 `craig_to_urdf()`는 Craig 표를 다른 표기로 바꿉니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/02-manipulator-kinematics/01-dh-vs-urdf-origins -q
python3 phases/02-manipulator-kinematics/01-dh-vs-urdf-origins/code/main.py
```

## 실제 도구로 보기

datasheet의 DH 표를 믿기 전에 무작위 자세 다섯 곳에서 손의 위치를 URDF 파일과 비교하세요.

## 결과물

`outputs/skill-dh-convention-check.md`는 직접 유도하지 않은 DH 표를 받았을 때 쓰는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 어깨가 90도이고 팔꿈치가 0도입니다. 두 방식은 손을 각각 어디에 둘까요?
2. 실제 팔의 어깨가 0도이고 팔꿈치가 -90도(똑바로 아래)입니다. 손은 (0.4, -0.3)에 있습니다. 어느 방식이 맞을까요?
3. `code/main.py`에서 `q = [0.5, 0.8]`을 `q = [0.0, np.pi]`로 바꾸세요. 팔꿈치가 완전히 접힙니다. 두 손은 어디에 있을까요?

<details><summary>정답</summary>

1. 둘 다 (0, 0.7)입니다. 어깨만 돌려서는 실수가 드러나지 않습니다.
2. 옮긴 다음 돌리는 방식입니다. (0.4, 0)까지 간 다음 아래로 0.3을 갑니다. 다른 방식은 (0, -0.7)이라고 답합니다.
3. `craig`는 0.4 - 0.3이라 (0.1, 0)이고 `wrong`은 -0.4 - 0.3이라 (-0.7, 0)입니다. 3.7e-17 같은 숫자는 0으로 읽으세요. 나중에 줄을 되돌리세요.

사이트 미션: 다르지 않습니다. 두 각도가 모두 0이면 세 줄이 모두 [0.7 0. ]입니다.

</details>
