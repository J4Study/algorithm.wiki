# Stack (스택)
1. 특징
* 후입선출 (LIFO)
* 데이터를 쌓는 형식으로 저장
* 주로 깊이 우선 탐색 (DFS) 에서 사용
* 재귀적 함수를 호출할 때 사용
* 기본적으로 push를 이용하여 값을 추가하지만 add로 추가할 수도 있다.
> 사용법
```Java
// 스택 샘플
public class StackSample {

	public void sample() {
                // 스택 선언
		Stack<Integer> stack = new Stack<>();

		stack.add(1); // 1을 넣는다
		stack.add(2); // 2를 넣는다
		stack.add(3); // 3을 넣는다 
		System.out.println("현재 stack의 상태 : " + stack); // [1,2,3]
		
		Stack<Integer> stack2 = new Stack<>();
		stack2.push(4); // 4를 넣는다
		stack2.push(5); // 5를 넣는다
		stack2.addAll(stack);
		System.out.println("현재 stack2의 상태 : " + stack2); // [4,5,1,2,3]
		
		Stack<Integer> stack3 = new Stack<>();
		stack3.addAll(stack);
		stack3.addAll(stack2); // [1,2,3,4,5,1,2,3]
		System.out.println("추가한 값 : " + stack + "(stack), " + stack2 + "(stack2), \n현재 stack3의 상태 : " + stack3);
                // 추가한 값 : [1, 2, 3](stack), [4, 5, 1, 2, 3](stack2)
		System.out.println("pop으로 꺼낸 값 : " + stack3.pop() + ", \n현재 stack3의 상태 : " + stack3); // 3
		System.out.println("peek으로 꺼낸 값 : " + stack3.peek() + ", \n현재 stack3의 상태 : " + stack3); // 2
		System.out.println("stack3의 크기 : " + stack3.size()); // 7
		System.out.println("stack3이 비어있는지 체크 : " + stack3.empty()); // false
		System.out.println("stack3에 2가 포함되는지 체크 : " + stack3.contains(2)); // true
		System.out.println("*** clear로 모든 값을 제거 ***");
		stack3.clear();
		System.out.println("현재 stack3의 상태 : " + stack3); // []
	}
	
	public static void main(String[] args) {
		// TODO Auto-generated method stub

		StackSample ss = new StackSample();
		ss.sample();
		
	}

}
```
# Queue (큐)
1. 특징
* 선입선출 (FIFO)
* 먼저 저장한 데이터가 먼저 나오는 형식
* 넓이 우선 탐색 (BFS) 에서 사용
* 큐의 앞쪽 (front)은 삭제 연산만 수행, 큐의 뒷쪽 (rear)은 삽입 연산만 수행
* Stack은 클래스이기 때문에 바로 객체 생성이 가능하지만, Queue는 인터페이스이므로 사용자가 직접 Queue를 구현하거나 Queue를 구현한 클래스를 사용해야한다.
> 사용법
```Java
Queue<Integer> queue = new LinkedList<>();
// LinkedList 를 이용해서 Queue 생성
queue.add(1); // 1 추가
queue.add(2); // 2 추가
queue.offer(3); // 3 추가

queue.poll(); // queue의 첫번째 값을 반환하고 비어있다면 null
queue.remove(); // queue의 첫번째 값을 삭제
queue.clear(); // queue를 초기화

queue.peek(); // queue의 첫번째 값을 참조만 하고 싶을 때
```
# Array (배열)
1. 특징
* 여러 데이터를 하나의 이름으로 그룹핑해서 관리하기 위한 자료구조.
index와 값의 쌍으로 구성
* index는 값에 대한 유일무이한 식별자
* 연속된 메모링의 공간으로 이루어져 있다.
* 배열은 정의와 동시에 길이를 지정하며 길이를 바꿀 수 없다.
2. 장점
* 인덱스를 통한 검색이 용이.
* 연속적으로 메모리 관리가 편하다.
3. 단점
* 크기가 고정되어 있기 때문에 어떤 엘리먼트가 삭제되면, 삭제된 상태를 빈 공간으로 남겨두어야한다 -> 메모리 낭비
* 정적으로 배열의 크기를 컴파일 이전에 정해주어야 한다.
* 컴파일 이후 배열의 크기를 변동할 수 없다.

> 배열의 생성
```Java
int[] numbers = new int[5];
// new 연산자에 의해서 메모리의 빈 공간에 5개의 int형 데이터를 저장할  있는 공간이 마련된다.
// 각 배열의 요소는 자동적으로 int의 기본값인 0으로 초기화된다.
```
> 배열의 초기화
```Java
// 첫 번째 방법
int[] numbers = {10, 20, 30, 40, 50};
// 선언과 초기화를 함께 진행하는 경우

// 두 번째 방법
int[] numbers = new int[]{10, 20, 30, 40, 50};
// 선언과 초기화를 각각 진행하는 경우
```

> 배열의 활용
```Java
// 다차원 배열 (2차원 이상의 배열)
int[][] arr = new int[5][2]; // 5행 2열의 2차원 배열을 생성
// 가변 배열
int[][] arr = new int[5][]; 
// 마지막 차수의 크기를 지정하지 않고, 추후에 각기 다른 크기의 배열을 생성함으로써 고정된 형태가 아닌 보다 유동적인 가변 배열을 구성할 수 있다.
arr[0] = new int[4];
arr[1] = new int[3];
arr[2] = new int[2];
arr[3] = new int[2];
arr[4] = new int[3];

int[][] score = {
{100, 100, 100, 100},
{20, 20, 30},
{30, 30},
{40, 40},
{50, 50, 60}
};
```

# List (리스트)
1. 특징
* 리스트는 순서가 있는 앨리먼트의 모임으로 배열과는 다르게 빈 앨리먼트는 절대 허용하지 않는다.
* 리스트는 배열이 가지고 있는 index 라는 장점 대신 **빈틈없는 데이터의 적재** 라는 장점을 취한다.
* 리스트에서 인덱스는 몇 번째 데이터인가 정도(순서)의 의미를 가진다.
* 빈 앨리먼트를 허용하지 않는다 -> java에서는 허용하는 경우가 있다.
* 순차성을 보장하지 못하기 때문에 데이터의 갯수가 확실하게 정해져 있고, 자주 사용된다면 배열이 더 효율적이다.
* 불연속적으로 메모리 공간을 차지한다.
* 포인터를 이용한 접근을 한다.
2. 장점
* 포인터를 통하여 다음 데이터의 위치를 가르키고 있고 삽입, 삭제에 용이하다.
* 동적이므로 크기가 정해져 있지 않다.
* 메모리의 재 사용이 편리하다.
* 불연속적이므로 메모리의 관리가 편리하다.
3. 단점
* 검색 성능이 좋지 않다.
* 포인터를 통해 다음 데이터를 가리키므로 추가적인 메모리 공간이 발생하다.

# Java List Collection
> List는 Collection 인터페이스를 확장한 자료형으로 동일한 데이터의 중복 입력이 가능하며, 순차적이고 다량의 데이터를 입력할 때 주로 사용한다. 종류에는 Vector, ArrayList, LinkedList 가 있다.

# ArrayList
1. 특징
* 일반 배열과 ArrayList는 인덱스로 객체를 관리한다는 점에서 동일하지만, 크기를 동적으로 늘릴 수 있다는 점에서 차이점이 있다. 
* ArrayList에서 특정 index의 객제를 제거하게 되면, 제거한 객제의 인덱스부터 마지막 인덱스까지 모두 앞으로 한 칸씩 이동한다.
* 객체가 추가되면 한 칸씩 뒤로 이동하게 된다.
* index 값을 유지하기 귀해 전체 객체의 위치 이동.
* 잦은 원소의 이동, 삭제가 발생할 경우 ArrayList보다 LinkedList를 사용하는 것이 좋다.

> ArrayList 구현
```Java
// 선언
ArrayList<Integer> arrList = new ArrayList<Integer>();

// add() 메소드를 이용한 요소의 저장
arrList.add(30);
arrList.add(20);
arrList.add(30);
arrList.add(40);

// for문과 get() 메소드를 이용한 요소의 출력
for(int i = 0; i < arrList.size(); i++) {
   System.out.println(arrList.get(i));
} 

// remove() 메소드를 이용한 요소의 제거
arrList.remove(1);

// enhanced for문과 get() 메소드를 이용한 요소의 출력
for(int e : arrList) {
   System.out.println(e);
}

//Collection.sort() 메소드를 이용한 요소의 정렬
Collection.sort(arrList);

//iterator() 메소드와 get() 메소드를 이용한 요소의 출력
Iterator<Integer> iter = arrList.iterator();
while (iter.hasNext()) {
   System.out.print(iter.next());
}

// set() 메소드를 이용한 요소의 변경
arrList.set(0, 20);
```

![ArrayList 삽입 과정](https://media.vlpt.us/images/adam2/post/448cdf66-1186-469d-bcb8-868c8897c49f/image.png)
ArrayList의 삽입

![ArrayList 삭제 과정](https://media.vlpt.us/images/adam2/post/fff2cfde-fc6b-4423-bbe3-2e1109c09968/image.png)
ArrayList의 삭제

# LinkedList
1. 특징
* 노드 간에 연결 (link)을 통해서 리스트로 구현된 객체이다.
* 다음 노드의 위치 정보만 가지고 있으며, index가 없기 때문에 순차 접근만 가능하다. 
* 탐색에는 불리하지만 노드 추가/삭제에는 유리하다.

![LinkedList의 삽입 과정](https://media.vlpt.us/images/adam2/post/fe15b837-a8c7-4be2-ac26-bf7aabaa9873/image.png)
LinkedList의 삽입

![LinkedList의 삭제 과정](https://media.vlpt.us/images/adam2/post/39e70de3-ff85-4076-b598-c7997d4b6406/image.png)
LinkedList의 삭제
