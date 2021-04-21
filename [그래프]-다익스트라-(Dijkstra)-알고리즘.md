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
- 정점의 갯수는 많은데 간선의 갯수가 적은 경우 매우 비효율적이다.

```java
public class Dijkstra_Algorithm {

    public static int number = 6;
    public static int INF = 10000000; // 무한대를 표현
    public static boolean[] visited = new boolean[6]; // 방문여부
    public static int[] distance = new int[6];    // 거리

    // 전체 그래프를 초기화한다.
    public static int[][] arr = {
            {0, 2, 5, 1, INF, INF},
            {2, 0, 3, 2, INF, INF},
            {5, 3, 0, 3, 1, 5},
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
	static int max = 10000000;
	public static void main(String[] args) {
		arr = new int[6][6];
		visit = new boolean[6];
		distance = new int[6];
		
		
		arr = new int[][]{ { 0, 2, 5, 1, max, max },
						   { 2, 0, 3, 2, max, max },
						   { 5, 3, 0, 3, 1, 5 },
						   { 1, 2, 3, 0, 1, max },
						   { max, max, 1, 1, 0, 2 },
						   { max, max, 5, max, 2, 0 } };
		
		
		num = arr.length;
		
		for(int i=0;i<num;i++) {//우선 distance배열에 모두 최댓값을 삽입
			distance[i] = max;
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
