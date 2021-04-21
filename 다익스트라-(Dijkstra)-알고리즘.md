## 1. 다익스트라 (Dijkstra) 알고리즘 이란 ?
  하나의 시작점에서 하나의 도착점을 가는 최.단.경.로를 찾는 알고리즘

## 2. 특징
- 그래프의 각 간선은 음의 값을 가져서는 안된다. 음의 값은 벨만포드 알고리즘을 사용하셔야합니다 :)
- 다익스트라 알고리즘에서는 아직 가지 않은 정점은 무한대로 표기한다. 
- BFS 에서는 Queue를 사용했다면 다익스트라 알고리즘은 우선순위 큐를 사용한다

## 3. 동작 원리
![다익스트라](https://postfiles.pstatic.net/MjAyMTAzMTZfMjE3/MDAxNjE1OTAxMDY3NzQ0.BE1eWKPNXxKvx2mYPEWwBqvycPpd7j8M7eB8vRDtRr0g.-oW0dVWdM-NTa9TywbBTsRgvLMYaPxpPuC5ZkFltKqMg.PNG.qo98333/image.png?type=w966)

> 0에서 출발한다고 가정했을 때 0 정점을 제외한 나머지로의 경로를 모두 무한대로 초기화

![다익스트라2](https://postfiles.pstatic.net/MjAyMTAzMTZfMjY3/MDAxNjE1OTAxMjA4MTQ3.cUOMFIS6UypYpohb2yZGBkRAI-oB2E41vay663-7GGwg.dtR7kExi7nMDmXthJdg8IBKGmQdiWgnus4LSnIy-9cQg.PNG.qo98333/image.png?type=w966)

> 0에서 갈 수 있는 정점은 1, 2, 3. 해당 점에서 각 정점으로의 가중치를 변경. 그중 가장 최단 거리인 정점 1로 이동

![다익스트라3](https://postfiles.pstatic.net/MjAyMTAzMTZfMTk3/MDAxNjE1OTAxMjU3NTc3._eN9_6CvgUXVLmsntsZeEQRc-FxfRM7NNLAMEW3V8KIg.SV1KBjecbcaXUOg3NEVMGsbWSyrwocJyDvVvMDgXzBgg.PNG.qo98333/image.png?type=w966)

> 1로 이동 후 방문했던 곳을 제외한 나머지 갈 수 있는 정점은 4, 5, 2
현재 위치의 점인 1의 가중치 5에서 각 점으로 이동하는 가중치를 더해서 현재까지 이동한 값과
최소값을 기록 해준다.

![다익스트라4](https://postfiles.pstatic.net/MjAyMTAzMTZfODYg/MDAxNjE1OTAxNTg0MTcz.d8yHS-I8IqAcmpmstp439vasPb2j5t6474e02bezdGAg.CgAWWlgmJp17j_fC6xFQ9oS_1RBILb4NcLkNbGQwv4Yg.PNG.qo98333/image.png?type=w966)

> 2, 4 , 5 중 최소값인 2번으로 이동한다 이동후 갈 수 있는 점인 3 , 5 중
현재 2번 가중치인 9에서 각 이동 가중치인 3 , 6을 더한다.
기존 값과 최소값을 기록 해준다.

![다익스트라5](https://postfiles.pstatic.net/MjAyMTAzMTZfMjkg/MDAxNjE1OTAyOTM5NTU4.LVZkZ0HgOTLgN2_GVTwM9kZ1OFH5ukG0HfAJgBCN2N0g.aFuB2SbGM7XMC-pdL6UIqHXoQgGXOhsSSmTb68Vb8_og.PNG.qo98333/image.png?type=w966)

> ​나머지 갈 수 있는 점중 4 , 5 , 3 중 최소 가치인 4 로 이동한다.
그렇게 최소값중 먼저 수 인 3으로 그 다음 5 로 이동한다.


***

## 4. 소스 구현
1. 배열
- 시간 복잡도 : O(N^2)   ( N : 정점의 수 )



2. 힙(우선순위 큐)
- 시간 복잡도 : O(E log N)   ( E : 간선의 수 , N : 정점의 수 )
