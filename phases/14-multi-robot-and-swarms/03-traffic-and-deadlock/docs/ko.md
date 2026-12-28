# 교통과 교착 (Traffic and Deadlock)

> 교차로에서 로봇들이 서로를 영원히 막아서는 이유와 그 교착을 막는 단순한 규칙을 배웁니다.

**유형:** 만들기   **선수 지식:** 없음   **시간:** 약 15분

## 쉽게 말하면

장난감 자동차 네 대가 교차로에서 만나요. 자동차마다 다음 자동차가 필요한 칸 위에 서서 자기 앞의 칸이 비기를 기다려요. 기다림이 고리로 이어져서 모든 자동차가 영원히 멈춰요. 이것이 deadlock이에요.

## 핵심 용어

- **Deadlock**: 로봇들이 고리로 서로를 기다려서 아무도 움직이지 못하는 상태입니다.
- **Wait-for graph**: 각 로봇에서 그 로봇이 기다리는 로봇으로 화살표를 그은 그림입니다.
- **Hold-and-wait**: 다음 칸을 기다리는 동안 자기 칸을 쥐고 있는 것입니다.
- **Reservation**: 들어가기 전에 경로 전체를 먼저 잡는 것입니다.
- **Throughput**: 시간 한 단계당 끝낸 작업 수입니다.

## 문제

로봇 네 대가 작은 교차로에 들어옵니다. 각 로봇은 다음 칸이 차 있어서 한 칸 위에 멈추는데 그 칸은 바로 다음 로봇이 필요한 칸입니다. 아무도 움직이지 못해 처리량이 0이 됩니다.

## 개념

자동차 네 대가 교차로의 네 칸에 서 있습니다. 누가 누구를 기다릴까요?

```text
차    서 있는 칸   필요한 칸   쥐고 있는 차
0     (0,0)        (1,0)       1번
1     (1,0)        (1,1)       2번
2     (1,1)        (0,1)       3번
3     (0,1)        (0,0)       0번
```

마지막 열을 따라가면 0, 1, 2, 3을 지나 다시 0입니다. 기다림이 고리가 되면 deadlock입니다.

고치는 방법은 경로 전체가 비었을 때만 들어가고 한꺼번에 모두 잡는 것입니다.

```text
tick 1   0번이 3칸을 잡고 들어감
tick 2   3번이 2칸을 잡고 들어감
tick 4   1번이 2칸을 잡고 들어감
tick 6   2번이 2칸을 잡고 들어감
tick 7   네 대 모두 끝남
```

밖에서 기다리는 차는 아무 칸도 쥐지 않습니다. 그래서 아무도 그 차를 기다리지 않고 고리가 생기지 않습니다. 대신 잡아 둔 칸이 다른 차를 막습니다.

![wait-for 고리](../assets/diagram-wait-cycle.png)

*빨간 상자마다 갇힌 자동차와 쥐고 있는 칸(holds)이 있습니다. 화살표는 기다린다(waits for)는 뜻입니다.*

![경로 전체를 예약하거나 밖에서 기다리는 reservation](../assets/diagram-reservation.png)

*파랑은 들어가려는 차(Car wants to enter)이고 보라는 경로 전체가 비었는지 묻는 것(Is every cell on its route free?)입니다. 초록은 비었으므로(yes) 잡고 가는 것(Reserve all cells)이고 노랑은 아니므로(no) 밖에서 기다리는 것(Wait outside)입니다.*

![로봇 수에 따라 reservation 유무별로 끝낸 작업 수](../assets/fig-throughput.png)

*주황은 다음 칸이 비면 가는 규칙(move if free)이고 파랑은 경로 전체를 잡는 규칙(reserve)입니다. 왼쪽에서 주황은 멈추고 파랑은 작업(jobs) 40개를 모두 끝냅니다. 오른쪽에서 로봇이 6대를 넘으면 파랑도 더 늘지 않습니다.*

[![예약한 칸](../assets/clip-example.jpg)](../assets/clip-example.mp4)

*호박색은 잡아 둔 칸입니다. 빨간 막대는 경로가 비지 않은 차를 세웁니다.*

<details><summary>The math (optional)</summary>

deadlock은 네 가지가 함께 있어야 생깁니다. 한 칸에 로봇 하나, 쥔 채로 기다리기, 밀어내지 않기, 기다림의 고리입니다. 하나라도 깨면 생기지 않습니다. 경로 전체를 잡는 규칙은 둘째를 깹니다.

</details>

## 만들기

```python
# {0: 1, 1: 2, 2: 3, 3: 0} -> [0, 1, 2, 3], a loop
# {0: 1, 1: 2} -> None, a chain that ends
def find_cycle(g: dict):
    for start in g:
        seen, r = [], start
        while r in g and r not in seen:
            seen.append(r)
            r = g[r]                      # go to the robot it waits for
        if r in seen:                     # back at a robot we already met
            return seen[seen.index(r):]
    return None

# four cars in the crossing -> {0: 1, 1: 2, 2: 3, 3: 0}
def wait_for(self) -> dict:
    g = {}
    for r, i in self.at.items():
        p = self.paths[r]
        if i + 1 < len(p) and p[i + 1] in self.occ:
            g[r] = self.occ[p[i + 1]]     # who stands on the square it needs
    return g

# car 0 -> all 3 squares with "reserve", only the first one with "naive"
need = p if self.policy == "reserve" else p[:1]
```

```bash
cd robotics-engineering-from-scratch
python3 -m pytest phases/14-multi-robot-and-swarms/03-traffic-and-deadlock -q
python3 phases/14-multi-robot-and-swarms/03-traffic-and-deadlock/code/main.py
```

## 실제 도구로 보기

`find_cycle`(cycle은 화살표의 고리)을 이미 만들어진 고리 탐지기와 대조해 보세요.

## 결과물

`outputs/skill-traffic-deadlock.md`는 로봇 무리의 교통 규칙을 살피는 점검표입니다. 영어로 되어 있습니다.

## 연습 문제

1. A는 B를, B는 C를 기다리고 C는 아무도 기다리지 않습니다. deadlock일까요?
2. 모든 칸에 번호를 붙입니다. 자동차는 번호가 커지는 순서로만 칸을 잡을 수 있습니다. 고리가 생길까요?
3. `code/main.py`에서 `4, "naive")`를 `3, "naive")`로 바꾸세요. 안에 최대 3대만 들어갑니다. 무엇이 출력되고 왜 그럴까요?

<details><summary>정답</summary>

1. 아닙니다. C가 움직이고 B, A가 차례로 움직입니다.
2. 생기지 않습니다. 고리 안의 차는 모두 자기 칸보다 큰 번호를 기다립니다. 한 바퀴 돌면 번호가 끝없이 커져야 합니다.
3. `cycle: None`입니다. 3번이 밖에 있어서 그 칸이 비고 2번이 갈 수 있습니다.

사이트 미션: `cycle: None`입니다. 0번만 들어갔습니다.

</details>
