## 1. 다익스트라 (Dijkstra) 알고리즘 이란 ?
  하나의 시작점에서 하나의 도착점을 가는 최.단.경.로를 찾는 알고리즘

## 2. 특징
- 그래프의 각 간선은 음의 값을 가져서는 안된다. 음의 값은 벨만포드 알고리즘을 사용하셔야합니다 :)
- 다익스트라 알고리즘에서는 아직 가지 않은 정점은 무한대로 표기한다. 
- BFS 에서는 Queue를 사용했다면 다익스트라 알고리즘은 우선순위 큐를 사용한다

## 3. 동작 원리
![다익스트라1](https://t1.daumcdn.net/cfile/tistory/999F0B495AEF07B723)
> cost는 그 점을 가기 위한 값을 기록하는 배열
0번을 시작점으로 해서 0번에서 갈 수 있는 모든 정점에 대해 최단 거리를 구함<br>
아직 각 점들에 대한 거리를 아무것도 모름으로 모두 무한대로 초기화.<br>
0번점에서 시작함으로 0번으로 가는 값은 0으로 갱신.<br>

![다익스트라2](https://t1.daumcdn.net/cfile/tistory/9927E5495AEF07B717)

> 0번 점을 방문하고 0번 정점에서 갈 수 있는 1, 2, 3 정점에 대해 기존 cost배열에 있는 값과 0에서 가는 값을 비교해서 작을 경우 갱신.<br>
위 그래프의 경우 1, 2, 3 정점이 무한대 였음으로 각각 5, 8, 10으로 갱신.<br>

![다익스트라3](https://t1.daumcdn.net/cfile/tistory/99837D495AEF07B825)

> 방문하지 않은 정점 (1, 2, 3, 4, 5) 중에서 값이 가장 작은 정점 (1번) 방문.<br>
1번을 통해서 갈 수 있는 정점(2, 4, 5) 에 가는 거리는 0번에서 1번으로 가는 거리
5 에서 1번에서 각 정점으로 가는 거리 각각 1,2,5를 더해줌.<br>
2,4,5 번 모두 1번을 통해서 가는 거리가 더 짧음으로 2,4,5번점의 값을 갱신.<br>

![다익스트라4](https://t1.daumcdn.net/cfile/tistory/998F2C495AEF07B824)

> 방문하지 않은 정점 중 2번 값이 가장 작음으로 2번을 방문.<br>
2번 정점을 통해서 갈수 있는 3,5번의 정점을 이전의 값과 비교하면 9로 더 최단거리이므로 3을 갱신.<br>

![다익스트라5](https://t1.daumcdn.net/cfile/tistory/99BCCA495AEF07B820)

> ​같은 방법으로 4번 정점을 방문.<br>
4번 정점을 통해서 5번 정점으로 갈 경우 9 (4까지의 거리 7 + 4에서 5로 가는 거리 2) 임.<br>
기존의 10보다 최단거리이므로 갱신.<br>

![다익스트라6](https://t1.daumcdn.net/cfile/tistory/99EF49495AEF07B82E)

> 3번 정점을 방문.<br>
3번 정점에서 갈 수 있는 정점이 없음으로 다음 정점으로 이동.<br>

![다익스트라7](https://t1.daumcdn.net/cfile/tistory/99B5E5495AEF07B921)

> 5번 정점을 방문.<br>
5번 정점에서 갈 수 있는 정점이 없음으로 종료.<br>

위의 과정들을 거친뒤에 나타나는 cost배열이 실제 최단경로가 됨<br>


***

## 4. 소스 구현
1. 배열
- 시간 복잡도 : O(N^2)   ( N : 정점의 수 )
- 배열을 이용하는 경우는 매번 다음 방문할 최단거리인 점을 찾기 위해 선형탐색(O(V)) 을 해야한다.
- 정점의 갯수는 많은데 간선의 갯수가 적은 경우 매우 비효율적이다.

예 ) 
![소스구현예](https://postfiles.pstatic.net/MjAyMDA4MjBfMTYy/MDAxNTk3ODk5NzcyODA2.K_COY-6imwfNYYqS1r0lgxOPnIP6dzEAKvywpIxYHIwg.vvwVbm_iLUY1fx5JPIIe0eBq4JXOUgId48lo0gtONDgg.PNG.merongvvvv/image.png?type=w966)

```java
public class Dijkstra_Algorithm {

    public static int number = 6;
    public static int INF = 10000000; // 무한대를 표현
    public static boolean[] visited = new boolean[6]; // 방문여부
    public static int[] distance = new int[6];    // 거리

    // 그래프를 2차원 배열로 표현
    public static int[][] arr = {
            {0, 2, 5, 1, INF, INF},
            {2, 0, 3, 2, INF, INF},
            {5, 3, 0, 3, 1, 5},
            {1, 2, 3, 0, 1, INF},
            {INF, INF, 1, 1, 0, 2},
            {INF, INF, 5, INF, 2, 0}
    };

    public static void main(String args[]) {
        dijkstra(0);
        for (int i=0; i<number; i++) {
            System.out.println("다익스트라 결과: " + distance[i]);
        }
    }

    // 방문하지 않은 노드들 중에서 가장 최소 거리를 가지는 정점을 반환하는 함수
    public static int getSmallIndex() {
        int min = INF;
        int index = 0;

        for (int i=0; i<number; i++) {
            // 거리가 최소 거리보다 작고, 방문하지 않은 노드라면
            if (distance[i] < min && !visited[i]) {
                // 최소 거리를 해당 값으로 갱신해준다.
                min = distance[i];
                // 그 위치를 기억할 수 있도록한다.
                index = i;

            }
        }

        return index;

    }

    // 다익스트라를 수행하는 함수
    public static void dijkstra(int start) {
        for (int i=0; i<number; i++) {
            // 시작부터 모든 정점의 거리를 담아둔다.
            distance[i] = arr[start][i];
        }

        visited[start] = true;

        for (int i=0; i<number-2; i++) {
            // 현재 방문하지 않은 노드 중 가장 작은 index 를 현재 노드로 가져온 다음
            int current = getSmallIndex();
            // 해당 노드를 방문 처리해준다.
            visited[current] = true;
            // 그 노드에 인접한 모든 노드를 하나씩 확인
            for (int j=0; j<6; j++) {
                // 현재 그 노드를 방문하지 않았다면
                if (!visited[j]) {
                    // 현재 그 노드까지의 최소 비용에서 그 노드를 거쳐서 그 노드에 인접한 노드로 가는 것을 더한 값이
                    // < 현재 그 인접한 노드로 가는 최소 비용보다 작으면
                    if (distance[current] + arr[current][j] < distance[j]) {
                        // 그 값을 갱신해준다.
                        distance[j] = distance[current] + arr[current][j];
                    }

                }
            }
        }

    }
}

```

2. 힙(우선순위 큐)
- 시간 복잡도 : O(E log N)   ( E : 간선의 수 , N : 정점의 수 )

```java
//다익스트라 알고리즘(우선순위 큐 이용)
public class Dijkstra_Algorithm_PriorityQueue {
	static int[][] arr;
	static boolean[] visit;
	static int[] distance;
	static int num;
	static int INF = 10000000;

	public static void main(String[] args) {
		arr = new int[6][6];
		visit = new boolean[6];
		distance = new int[6];
		
                arr = new int[][]{ { 0, 2, 5, 1, INF, INF },
                                   { 2, 0, 3, 2, INF, INF },
                                   { 5, 3, 0, 3, 1, 5 },
                                   { 1, 2, 3, 0, 1, INF },
                                   { INF, INF, 1, 1, 0, 2 },
                                   { INF, INF, 5, INF, 2, 0 } };
		
		
		num = arr.length;
		
		for(int i=0;i<num;i++) {//우선 distance배열에 모두 최댓값을 삽입
			distance[i] = INF;
		}
		
		dijkstra(0);
		
		for(int i:distance) {
			System.out.print(i+" ");
		}
		System.out.println();

	}

	public static void dijkstra(int start) {
		PriorityQueue<Node3> pq = new PriorityQueue<Node3>();
		distance[start] = 0;//자기자신으로 가는 비용으 0
		pq.offer(new Node3(start, 0));
		
		while(!pq.isEmpty()) {
			int current = pq.peek().index;
			int cost = pq.peek().distance;
			
			pq.poll();
			
			if(cost>distance[current]) {
				continue;
			}
			
			for(int i=0;i<arr.length;i++) {
				if(arr[current][i]!=0 && distance[i] > distance[current] + arr[current][i]) {//distance[current] : 시작노드(1번노드)에서 current노드로 가는 direct비용
																							 //arr[current][j] : current노드에서 j노드로 가는 direct비용
					distance[i] = distance[current] + arr[current][i];
					pq.offer(new Node3(i, distance[i]));
				}
			}
			
			for(int i:distance) {
				System.out.print(i+" ");
			}
			System.out.println();
			
		}
	}
}

class Node3 implements Comparable<Node3>{
	public int index;
	public int distance;
	
	public Node3(int index, int distance) {
		this.index = index;
		this.distance = distance;
	}
	
	@Override
	public int compareTo(Node3 o) {//Node3으로 우선순위 큐를 만들었기 때문에 compareTo메소드를 재정의 해야한다.++
		return this.distance - o.distance;//오름차순으로 정렬
	}
	
}
```
