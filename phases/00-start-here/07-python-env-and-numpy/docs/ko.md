# Python 환경과 numpy

> 단위나 배열 모양이 틀리면 왜 조용히 틀린 답이 나오는지, 그리고 어떻게 잡는지 알게 됩니다.

**유형:** 만들기   **선수 지식:** 00/06 시간 스텝   **시간:** 약 15분

## 쉽게 말하면

로봇 팔의 sensor가 팔꿈치 각도를 구십이라고 알려 줘요. degree로 읽으면 사분의 일 바퀴예요. radian으로 읽으면 열네 바퀴가 넘어요.

numpy는 숫자 격자를 다루는 Python 도구예요. sin과 cos는 각도를 radian으로 읽고 단위를 묻지 않아요. 그래서 단위나 배열 shape이 틀려도 계산은 그대로 돌아가요. 들어오는 숫자를 그 자리에서 검사해야만 잡을 수 있어요.

## 핵심 용어

- **Radian**: 각도 단위입니다. 한 바퀴는 약 6.28 radian입니다.
- **Array shape**: 배열의 모양입니다. 숫자 격자에 행과 열이 몇 개인지를 말합니다. x, y, z가 있는 점 다섯 개는 5행 3열입니다.
- **Rotation matrix**: 회전 행렬입니다. 레슨 5에서 점을 돌릴 때 쓴 작은 숫자 표입니다.
- **Transpose (`.T`)**: 전치입니다. 표의 행과 열을 맞바꾸는 일이고 첫 행이 첫 열이 됩니다.
- **Guard**: 들어오는 숫자를 검사해서 나쁜 값을 분명한 오류로 멈추게 하는 장치입니다.
- **venv**: 가상 환경입니다. 프로젝트 하나에 쓰는 Python 도구를 담는 전용 폴더입니다.

## 문제

로봇 팔의 센서가 팔꿈치가 90도에 있다고 알려 줍니다. 그런데 코드는 그 숫자를 radian으로 읽습니다. 손은 엉뚱한 곳에 가고 프로그램은 아무 오류도 내지 않습니다.

## 개념

로봇은 받은 숫자를 그대로 따라 움직이므로 단위가 틀리면 실제 팔이 엉뚱한 곳으로 갑니다.

```text
센서가 알려 준 값: 90 (도)
코드가 읽은 값: 90 radian

한 바퀴 = 6.283 radian
90 / 6.283 = 열네 바퀴 하고 조금 더
90 - 14 x 6.283 = 2.04 radian이 남음
2.04 / 3.14 x 180 = 117도

팔이 향해야 할 방향: 90도
코드가 계산한 방향: 117도, 27도 틀림
```

![degrees 버그](../assets/diagram-degrees-bug.png)

*노란 상자는 센서(Encoder)입니다. 왼쪽은 guard가 없는(no guard) 길이고 틀린 숫자(빨강)가 오류 없이(silent) 나옵니다. 오른쪽 초록 상자는 guard가 계산 전에(before any math) 먼저 멈추는 길입니다.*

![단위 오류](../assets/fig-degrees-vs-radians.png)

*0.4 m 링크입니다. 왼쪽 그래프는 링크 끝이 가로로 간 거리(link tip x)입니다. 단위가 맞으면 파란 선이고 틀리면 주황 선입니다. 오른쪽은 두 선의 차이(error)이고 가장 클 때 80 cm에 가깝습니다.*

guard의 규칙은 하나입니다. 한 바퀴인 6.28보다 큰 숫자는 아마 degree입니다. 자유롭게 여러 바퀴를 도는 joint라면 한계를 더 높게 잡습니다.

```text
[90, 45]    가장 큰 값 90    멈춤
[1.5, 0.8]  가장 큰 값 1.5   통과
```

배열에도 함정이 있습니다. numpy에서는 점 하나를 행 하나로 저장하므로 표를 먼저 transpose해야 합니다. 그다음 점의 숫자를 표의 열마다 곱해서 더합니다.

```text
4분의 1바퀴 R     행과 열을 바꾼 R.T
0  -1              0  1
1   0             -1  0

(1, 0) @ R
1 x 0 + 0 x 1  = 0
1 x -1 + 0 x 0 = -1    (0, -1) 반대로 돎
(1, 0) @ R.T
1 x 0 + 0 x -1 = 0
1 x 1 + 0 x 0  = 1     (0, 1)  맞음
```

![점은 행입니다](../assets/diagram-shape-flow.png)

*같은 함정을 3D 점(Point)으로 나타냈습니다. 초록 상자는 맞게 돈(turned +90) 결과이고 빨간 상자는 반대로 돈(turned -90) 결과입니다. 두 줄 모두 오류 없이 실행됩니다(run without an error).*

[![팔 두 대가 돕니다](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*초록 팔은 호박색 공이 달린 기둥에 닿습니다. 파란 팔은 transpose를 빼먹어서 기둥에서 멀어집니다.*

<details><summary>The math (optional)</summary>

점 하나를 돌리는 식은 `R @ p`입니다. 점을 행으로 저장했을 때 같은 회전은 `points @ R.T`입니다.

shape (3,)과 (3, 1)을 함께 계산하면 오류 없이 (3, 3)이 됩니다. numpy가 길이 1인 축을 상대 배열에 맞춰 늘리기 때문입니다(broadcasting).

</details>

## 만들기

처음이라면 아래 설치 명령을 한 번만 실행하세요. 그 뒤 pytest를 실행하는 상자에서는 `cd` 줄을 건너뜁니다.

```bash
# Install Python 3.10 or newer (python.org) and Git (git-scm.com) first.
git clone https://github.com/joey114132/robotics-engineering-from-scratch
cd robotics-engineering-from-scratch
python3 -m venv .venv          # a private folder for add-ons
. .venv/bin/activate           # turn it on again in every new terminal
pip install -r requirements.txt
# Windows: python -m venv .venv, then .venv\Scripts\activate, and type python for python3.
```

guard 두 개입니다. `np`는 numpy입니다.

```python
def check_shape(x, shape, name="array") -> np.ndarray:   # check_shape([1, 2], (3,)) stops: expected shape (3), got 2
    a = np.asarray(x, dtype=float)
    if a.ndim != len(shape) or any(s is not None and s != n for s, n in zip(shape, a.shape)):
        want = ", ".join("N" if s is None else str(s) for s in shape)
        raise ValueError(f"{name}: expected shape ({want}), got {', '.join(map(str, a.shape))}")
    return a

def looks_like_degrees(q, limit: float = 2 * np.pi) -> bool:   # [90, 45] gives True, [1.5, 0.8] gives False
    return bool(np.max(np.abs(np.asarray(q, dtype=float))) > limit)
```

`code/main.py`의 `joint_angles`는 guard 두 개를 모두 씁니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/00-start-here/07-python-env-and-numpy -q
python3 phases/00-start-here/07-python-env-and-numpy/code/main.py
```

## 실제 도구로 보기

변수 이름에 `angle_rad`처럼 단위를 붙이세요.

출처: https://docs.python.org/3/library/venv.html (venv만), https://numpy.org/doc/stable/user/basics.broadcasting.html (broadcasting만).

## 결과물

`outputs/skill-numpy-robot-guards.md`는 로봇 스크립트에 빠진 guard를 찾아 줍니다. 영어로 되어 있습니다.

## 연습 문제

1. 각도 [30, 5, 2]는 degree입니다. guard가 멈출까요? 역시 degree인 [6, 5, 2]는 어떨까요?
2. (0, 1) @ R.T를 손으로 계산하세요.
3. `code/main.py`에서 `return p @ R.T`를 `return p @ R`로 바꾸세요. 마지막으로 출력되는 줄이 어떻게 달라질까요?

<details><summary>정답</summary>

1. 첫 번째는 30이 6.28보다 커서 멈춥니다. 두 번째는 6이 6.28보다 작아서 놓칩니다. guard는 어림 규칙일 뿐이므로 데이터가 들어오는 곳에서 단위를 바꿔야 합니다.
2. 0 x 0 + 1 x -1 = -1이고 0 x 1 + 1 x 0 = 0이므로 (-1, 0)입니다.
3. 1이 -1로 바뀝니다. 점이 반대로 돌았는데 오류는 없습니다. `.T`를 되돌려 놓으세요. `6.12e-17`은 거의 0이라는 뜻입니다.

사이트 미션: [90, 45]는 "q looks like degrees"(degree처럼 보인다)라는 오류로 멈춥니다. [1.5, 0.8]은 1.5가 6.28보다 작아서 `[1.5 0.8]`이 그대로 나옵니다.

</details>
