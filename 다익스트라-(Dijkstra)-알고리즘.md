## 1. 다익스트라 (Dijkstra) 알고리즘 이란 ?
  하나의 시작점에서 하나의 도착점을 가는 최.단.경.로를 찾는 알고리즘

## 2. 특징
- 그래프의 각 간선은 음의 값을 가져서는 안된다. 음의 값은 벨만포드 알고리즘을 사용하셔야합니다 :)
- 다익스트라 알고리즘에서는 아직 가지 않은 정점은 무한대로 표기한다. 
- BFS 에서는 Queue를 사용했다면 다익스트라 알고리즘은 우선순위 큐를 사용한다

## 3. 동작 원리
![](![](https://postfiles.pstatic.net/MjAyMDA4MjBfMTYy/MDAxNTk3ODk5NzcyODA2.K_COY-6imwfNYYqS1r0lgxOPnIP6dzEAKvywpIxYHIwg.vvwVbm_iLUY1fx5JPIIe0eBq4JXOUgId48lo0gtONDgg.PNG.merongvvvv/image.png?type=w966))