# Behaviour Tree와 상태 기계

> 로봇 작업이 자기가 어디까지 했는지 기억해서 실패한 단계를 처음부터가 아니라 그 자리에서 다시 하는 법을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

팔이 상자를 가져와요. 잡기에 실패하면 시작점으로 돌아가지 않고 그 자리에서 다시 시도해야 해요. behaviour tree는 팔에게 그 기억을 줘요.

## 핵심 용어

- **Behaviour tree**: 작업을 단계의 tree로 적어 두고 매 주기 tick하는 방식입니다.
- **Tick**: 작은 한 걸음입니다. tree에게 일을 조금 하고 보고하라고 시키는 것입니다.
- **Status**: 각 단계가 내놓는 답입니다. 성공했거나 실패했거나 아직 진행 중입니다.
- **Sequence**: 아래에 있는 단계들을 순서대로 실행하고 처음 실패에서 멈추는 단계입니다.
- **Fallback**: 아래에 있는 단계들을 순서대로 시도하고 처음 성공에서 멈추는 단계입니다.
- **State machine**: 이름 붙은 상태들과 로봇이 상태를 바꾸게 하는 사건마다 그려 둔 화살표를 담은 표입니다.

## 문제

팔이 상자에 닿고 잡고 옮깁니다. 중첩된 if로 쓰면 잡기에 실패한 뒤 코드가 팔이 이미 상자에 닿았는지 잊어서 다시 그리로 갑니다.

## 개념

상자까지 가는 데 3 tick이 걸립니다. 잡기는 두 번 빗나가고 세 번째에 성공합니다.

```text
tick 1  상자로 가기: running
tick 2  상자로 가기: running
tick 3  상자로 가기: success, 잡기: failure
tick 4  잡기: failure
tick 5  잡기: success, 통으로 가기: running
tick 6  통으로 가기: success, 놓기: success
```

세 번째 잡기는 tick 3 + 1 + 1 = 5에 옵니다. 빗나갈 때마다 처음부터 다시 하는 코드라면 3 + 3 + 3 = 9에야 옵니다.

![tree로 그린 가져오기 작업](../assets/diagram-fetch-tree.png)

*보라는 단계를 순서대로 실행하는 Sequence입니다. 파랑은 상자로 가기(Go to crate), 통으로 가기(Go to bin), 놓기(Release)입니다. 노랑은 잡기를 감싸고 3번까지 다시 하는 Retry이고 초록은 잡기(Grasp)입니다.*

Retry는 빗나간 것을 running으로 바꿉니다. 그래서 위의 Sequence는 실패하지 않고 기다립니다.

![부모가 각 답으로 하는 일](../assets/diagram-status-rules.png)

*초록은 성공했을 때(Child says success)이고 Sequence는 다음 단계로 가고 Fallback은 멈춥니다. 빨강은 실패했을 때(failure)이고 반대입니다. 노랑은 진행 중일 때(running)이고 둘 다 그 단계를 기억하고(remember this child) 기다립니다.*

Fallback은 차선책을 쓰는 단계입니다. 통 A가 가득 찼다고 하겠습니다.

```text
tick 1  A에 자리? failure, B로 가기: running
tick 2  B로 가기: running   A는 다시 묻지 않음
tick 3  B로 가기: success
```

[![가득 찬 통을 건너뛰는 팔](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*잠깐 켜지는 빨간 테두리는 통 A가 가득 찼다는 뜻입니다. 팔은 상자를 통 B로 가져갑니다.*

![어느 단계가 어느 주기에 tick되는가](../assets/fig-fetch-ticks.png)

*노랑은 진행 중(running), 주황은 실패(failure), 초록은 성공(success)입니다. 세로 한 칸이 tick 하나입니다. 상자로 가기(go object)는 tick 3에 끝나고 다시 묻지 않습니다.*

<details><summary>The math (optional)</summary>

state machine은 상태마다 나가는 길을 모두 적으므로 재시도를 실패할 수 있는 상태마다 넣어야 합니다. 실패할 수 있는 상태가 4개이면 4곳을 고칩니다. tree에서는 Retry 하나로 그 단계나 단계 여럿이 든 Sequence를 통째로 감쌉니다.

</details>

## 만들기

```python
class Node:
    def __init__(self, name, children=()):
        self.name, self.children, self.i = name, list(children), 0   # i: where to go on next tick

    def done(self, log, status):
        return log.append((self.name, status)) or status

# children [success, running] -> "running", and the next tick starts at the second child
class Sequence(Node):
    stop, end = FAILURE, SUCCESS

    def tick(self, log):
        for k in range(self.i, len(self.children)):
            s = self.children[k].tick(log)
            if s == RUNNING or s == self.stop:
                self.i = k if s == RUNNING else 0
                return self.done(log, s)
        self.i = 0
        return self.done(log, self.end)

# children [failure, success] -> "success"    the same walk, but a success stops it
class Fallback(Sequence):
    stop, end = SUCCESS, FAILURE

# 3 tries, the child fails, fails, works -> "running", "running", "success"
class Retry(Node):
    def __init__(self, name, tries, child):
        super().__init__(name, [child])
        self.tries, self.used = tries, 0

    def tick(self, log):
        s = self.children[0].tick(log)
        if s == FAILURE:
            self.used += 1
            s = RUNNING if self.used < self.tries else FAILURE
        self.used = self.used if s == RUNNING else 0
        return self.done(log, s)
```

`Leaf`는 스스로 답하는 단계 하나입니다.

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/05-robot-software/05-behaviour-trees-and-state-machines -q
python3 phases/05-robot-software/05-behaviour-trees-and-state-machines/code/main.py
```

## 실제 도구로 보기

BehaviorTree.CPP와 `py_trees`(behaviour tree 라이브러리 둘)는 같은 답을 쓰고 단계끼리 정보를 나누게 해 줍니다.

## 결과물

`outputs/skill-behaviour-tree-review.md`는 작업 tree에서 이어 가기, 재시도, fallback 실수를 찾는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. 잡기는 네 번째에야 성공하는데 Retry는 3번까지만 허락합니다. 작업은 몇 번째 tick에 어떻게 끝날까요?
2. Fallback이 통 A, B, C를 차례로 시도합니다. A와 B는 가득 찼습니다. 셋은 각각 무엇이라고 답하고 Fallback은 무엇이라고 답할까요?
3. `code/main.py`에서 `[FAILURE, FAILURE, SUCCESS]`를 `[SUCCESS]`로 바꾸세요. 작업은 몇 tick이 걸릴까요?

<details><summary>정답</summary>

1. tick 5에 실패로 끝납니다. tick 3, 4, 5에 빗나가고 세 번째에서 Retry가 허락한 횟수를 다 씁니다.
2. failure, failure, success입니다. Fallback은 success라고 답합니다.
3. 4 tick입니다. tick 3에 잡고 tick 4에 통으로 가서 놓습니다.

사이트 미션: tick 4입니다. 두 번째로 빗나가면 두 번의 기회를 다 써서 root가 failure를 돌려줍니다.

</details>
