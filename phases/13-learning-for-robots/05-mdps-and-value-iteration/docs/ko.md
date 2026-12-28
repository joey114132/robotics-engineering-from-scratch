# MDP와 Value Iteration

> 미끄러운 작은 세계의 모든 칸에서 로봇이 최선의 움직임을 계산하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

로버가 미끄러운 바닥을 달리는데 다섯 번에 한 번쯤은 옆으로 미끄러져요. 구덩이 옆의 지름길이 돌아가는 길보다 나쁠 수 있어요.

MDP는 행동마다 가능한 결과와 그 확률을 적어 둔 거예요. value iteration은 행동의 점수를 지금 받는 reward에 다음 칸이 얼마나 좋은지를 더해서 정해요. 이걸 칸마다 가장 좋은 행동이 정해질 때까지 반복해요.

## 핵심 용어

- **MDP**: 칸, 행동, 각 결과의 확률, reward를 적어 둔 목록입니다. 이름은 그냥 이름표입니다.
- **Value `V(s)`**: 이후에 최선의 행동을 고른다고 할 때 그 칸에서 기대되는 reward입니다.
- **Update**: 한 칸의 value를 행동들과 그 결과로 다시 계산하는 일입니다. backup이라고도 합니다.
- **Sweep**: 모든 칸을 한 번씩 update하는 것입니다.
- **Discount (gamma)**: 나중 reward를 조금 덜 쳐 주는 1보다 작은 수입니다.
- **Greedy policy**: 각 칸에서 점수가 가장 높은 행동을 고르는 policy입니다.

## 문제

미끄러운 바닥의 로버는 가끔 옆으로 미끄러져 구덩이에 빠집니다. 칸마다 최선의 움직임을 알고 싶습니다. 학습된 policy와 비교할 기준으로 쓰려는 것입니다.

## 개념

먼저 미끄럽지 않은 바닥입니다. 타일 A와 B가 있고 그다음이 목표입니다. 목표에 들어가면 1을 받습니다. 타일의 value는 지금의 reward에 다음 타일 value의 0.9배를 더한 값입니다.

```text
              A                    B
시작          0                    0
sweep 1       0 + 0.9 x 0 = 0      1
sweep 2       0 + 0.9 x 1 = 0.9    1
sweep 3       0.9                  1   끝
```

좋은 소식이 sweep마다 한 타일씩 뒤로 전해집니다. 0.9가 gamma입니다.

이제 다섯 번 중 한 번은 옆으로 미끄러집니다. `main.py`는 구덩이 `X`가 늘어선 곳 옆에서 가장 좋은 움직임을 출력합니다.

```text
안 미끄러움   미끄러짐 0.2
vvvvv         >>>>v
>>>>G         ^^^>G
XXXX^         XXXX^
```

미끄러우면 타일 세 개가 더 길고 안전한 길을 고릅니다.

![update 한 번](../assets/diagram-bellman-backup.png)

*번호를 따라가세요. 노랑은 지금의 reward(reward now)이고 보라는 gamma 곱하기 다음 value(gamma times the next value)입니다. 파랑은 가장 좋은 움직임의 점수(best move's score)이고 초록은 새 value(new value)입니다.*

![sweep 고리](../assets/diagram-value-iteration-loop.png)

*번호를 따라가세요. 회색은 모두 0인 시작(Start)이고 보라는 모든 타일의 update(Sweep)입니다. 노랑은 아직 바뀌는지 묻는 것(Did any value move much?)이고 초록은 가장 좋은 움직임을 읽는 것(pick the best move)입니다.*

![value 퍼짐](../assets/fig-value-ripple.png)

*위에서 노란 타일일수록 value가 높고 검은 타일은 벽입니다. 아래에서 오차(max error, 파랑)는 보장된 한계(bound, 점선)보다 늘 작습니다.*

[![로버와 점수](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*빨간 타일은 구덩이입니다. 파란 화살표는 좋은 움직임이고 빨간 화살표는 나쁜 움직임입니다. 가장 좋은 것이 초록으로 바뀝니다.*

<details><summary>The math (optional)</summary>

`V(s) = max_a ( r(s, a) + gamma * sum_s' P(s' | s, a) * V(s') )`입니다. 지금의 reward에 각 결과의 value를 확률만큼 무게를 주어 더하고 gamma를 곱합니다. sweep 한 번이 끝나면 가장 큰 오차는 많아야 전의 `gamma`배입니다. 구덩이 옆에서 왼쪽으로 가는 움직임의 첫 점수는 0.8 x -1 = -0.8입니다.

</details>

## 만들기

```python
# two free tiles and a goal, first sweep: moving right scores 0 on A and 1 on B
def backup(model, V, gamma):
    return model.r + gamma * model.P @ V          # one score per move and tile

# gridworld(["..G"]), gamma 0.9 -> values [0.9, 1, 0] after 3 sweeps
def value_iteration(model, gamma, tol=1e-6):
    V = np.zeros(model.n)
    hist = [V]
    while True:
        V_new = backup(model, V, gamma).max(0)    # best move on every tile
        hist.append(V_new)
        done = np.abs(V_new - V).max() < tol      # nothing changed any more?
        V = V_new
        if done:
            return V, hist, len(hist) - 1

# the best move per tile: 0 up, 1 down, 2 left, 3 right -> 3 on both free tiles
def greedy(model, V, gamma):
    return backup(model, V, gamma).argmax(0)
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/13-learning-for-robots/05-mdps-and-value-iteration -q
python3 phases/13-learning-for-robots/05-mdps-and-value-iteration/code/main.py
```

## 실제 도구로 보기

이 방법은 모든 확률 목록이 필요해서 세계가 어떻게 움직이는지 모르면 쓸 수 없습니다.

출처: Sutton과 Barto, *Reinforcement Learning: An Introduction* 4.4절을 2026년 11월 10일에 열어 봤습니다.

## 결과물

`outputs/skill-value-iteration-oracle.md`는 작은 과제의 정확한 기준 policy를 만드는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. gamma는 0.9이고 A의 마지막 value는 0.9입니다. A 앞에 빈 타일을 하나 더 놓습니다. 그 타일의 마지막 value는 얼마일까요?
2. 어떤 움직임이 확률 0.8로 목표(1)에 들어가고 확률 0.2로 구덩이(-1)에 빠집니다. 점수는 얼마일까요?
3. `code/main.py`에서 `(0.0, 0.2)`를 `(0.05, 0.1, 0.15, 0.3)`으로 바꾸세요. 가운데 줄의 화살표는 각각 미끄러짐이 얼마일 때 오른쪽을 그만 가리킬까요?

<details><summary>정답</summary>

1. 0.9 x 0.9 = 0.81입니다.
2. 0.8 - 0.2 = 0.6입니다.
3. 첫 번째는 0.05, 두 번째는 0.1, 세 번째는 0.15, 네 번째는 0.3입니다.

사이트 미션: 내려갑니다. 0.298에서 0.134가 됩니다. 자주 미끄러지면 길이 길어지고 더 자주 빠집니다.

</details>
