## 깊이우선탐색(DFS)

### * **그래프탐색**이란? 
하나의 정점에서 시작하여 차례대로 모든 정점들을 한 번씩 방문하는 것<br>
예) 특정 도시에서 다른 도시로 갈 수 있는지 없는지, 전자 회로에서 특정 단자와 단자가 서로 연결되어 있는지<br>

### 깊이 우선 탐색(DFS, Depth-First Search)이란?
루트 노드(혹은 다른 임의의 노드)에서 시작해서 다음 분기(branch)로 넘어가기 전에 해당 분기를 완벽하게 탐색하는 방법<br>
(정점의 자식들을 먼저 탐색하는 방식)<br>

깊이우선탐색과 너비우선탐색은 방문해야 할 우선순위의 차이인 것인데, 너비우선탐색은 **"층"**이 우선이 되었지만, 깊이우선탐색은 **"깊이"** 즉, **자식들**이 우선순위가 된다.<br>
부모로 부터 자식까지 아래로 쭉 훑고, 그 옆의 부모 노드로 방문이 넘어가게 된다.
너비우선탐색을 회사 조직도에서 보면, 한 계급(층)으로 나열하는 것으로, 깊이우선탐색은 부서 단위라고 생각하면 된다. 회사의 조직도에서 사장 다음에 영업부서, 개발부서, 디자인부서가 있다고 한다면, 각각의 부서에서는 부장-대리-사원이 있다. 이 회사의 구성원들을 깊이우선탐색으로 이름을 나열하면, 영업부서의 부장-대리-사원, 개발부서의 부장-대리-사원, 디자인부서의 부장-대리-사원 순으로 이름이 나열될 것이다.<br><br>

- 한 개의 큐와 한 개의 스택을 사용한다.
- 미로 게임 등에서 경로가 존재하는지를 판별할 때 유용하다.
- 미로를 탐색할 때 **한 방향으로 갈 수 있을 때까지 계속 가다가** 더 이상 갈 수 없게 되면 다시 가장 가까운 갈림길로 돌아와서<br>
다른 방향으로 다시 탐색을 진행한다
- 넓게(wide) 탐색하기 전에 깊게(deep) 탐색한다
- 모든 노드를 방문 하고자 하는 경우에 이 방법을 선택한다
- 깊이 우선 탐색(DFS)이 너비 우선 탐색(BFS)보다 좀 더 간단하다
- 단순 검색 속도 자체는 너비 우선 탐색(BFS)에 비해서 느리다
- needVisit 스택과 visited 큐, 두 개의 자료 구조를 생성한다.
- BFS 구조는 이전 노드와 연결된 노드들을 먼저 탐색해야 하기 때문에 queue. DFS는 이전 노드가 아니라 자기 자신과 연결되었던 노드들 먼저 탐색하기 때문에 stack을 사용한다.<br><br>

![https://www.fun-coding.org/](https://www.fun-coding.org/00_Images/BFSDFS.png)
출처 : https://www.fun-coding.org/

BFS 방식: A - B - C - D - G - H - I - E - F - J<br>
DFS 방식: A - B - D - E - F - C - G - H - I - J

### 구현
```js
const graph = {
  A: ["B", "C"],
  B: ["A", "D"],
  C: ["A", "G", "H", "I"],
  D: ["B", "E", "F"],
  E: ["D"],
  F: ["D"],
  G: ["C"],
  H: ["C"],
  I: ["C", "J"],
  J: ["I"],
};

// (graph, 시작 정점)
const dfs = (graph, startNode) => {
  let needVisitStack = []; // 탐색을 해야 할 노드들
  let visitedQueue = []; // 탐색을 마친 노드들

  needVisitStack.push(startNode);

  // 탐색을 해야 할 노드가 남아 있다면
  while (needVisitStack.length !== 0) {
    const node = needVisitStack.pop();
    if (!visitedQueue.includes(node)) {
      visitedQueue.push(node);
      needVisitStack = [...needVisitStack, ...graph[node]];
    }
  }

  return visitedQueue;
};

console.log(dfs(graph, "A"));
// ["A", "C", "I", "J", "H", "G", "B", "D", "F", "E"]
```

```js
const graph = {
  A: ["B", "C"],
  B: ["A", "D"],
  C: ["A", "G", "H", "I"],
  D: ["B", "E", "F"],
  E: ["D"],
  F: ["D"],
  G: ["C"],
  H: ["C"],
  I: ["C", "J"],
  J: ["I"],
};

const bfs = (graph, startNode) => {
  let visited = []; // 탐색을 마친 노드들
  let needVisit = []; // 탐색해야할 노드들

  needVisit.push(startNode); // 노드 탐색 시작

  while (needVisit.length !== 0) { // 탐색해야할 노드가 남아있다면
    const node = needVisit.shift(); // queue이기 때문에 선입선출, shift()를 사용한다.
    if (!visited.includes(node)) { // 해당 노드가 탐색된 적 없다면
      visited.push(node); 
      needVisit = [...needVisit, ...graph[node]];
    }
  }
  return visited;
};

console.log(bfs(graph, "A"));
// ["A", "B", "C", "D", "G", "H", "I", "E", "F", "J"]
```

### 시간복잡도
DFS와 BFS는 모두 노드 수+간선 수만큼의 복잡도를 지닌다. 즉, O(n)