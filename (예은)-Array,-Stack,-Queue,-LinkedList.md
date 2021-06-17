# Array

- ### 배열이란 ? <br>
    여러 개의 값을 순차적을 나열한 자료구조다. **자바스크립트에서 배열이라는 타입은 존재하지 않는다.** 배열은 객체타입이다.<br>
    배열의 생성자 함수는 Array이며, 배열의 프로토타입 객체는 Array.prototype이다.<br><br>

자료구조에서 말하는 배열은 동일한 크기의 메모리 공간이 빈틈없이 연속적으로 나열된 자료구조를 말한다.(일반적인 배열)<br>
- **일반적인 배열**은 인덱스로 요소에 빠르게 접근할 수 있다. 하지만 특정 요소를 검색하거나 요소를 삽입 또는 삭제하는 경우에는 효율적이지 않다.<br>
- **자바스크립트 배열**은 해시 테이블로 구현된 객체이므로 인덱스로 요소에 접근하는 경우 일반적인 배열보다 성능적인 면에서 느릴 수 밖에 없는 구조적인 단점이 있다. 하지만 특정 요소를 검색하거나 요소를 삽입 또는 삭제하는 경우에는 일반적인 배열보다 빠른 성능을 기대할 수 있다.

- **밀집 배열** : 배열의 요소가 하나의 데이터 타입으로 통일되어 있으며 서로 연속적으로 인접해 있는 배열
- **희소 배열** : 배열의 요소를 위한 각각의 메모리 공간은 동일한 크기를 갖지 않아도 되며, 연속적으로 이어져 있지 않을 수도 있는 배열. 즉, 배열의 요소가 연속적으로 위치하지 않고 일부가 비어 있는 배열

** 자바스크립트는 희소 배열을 문법적으로 허용하지만 희소 배열은 사용하지 않는 것이 좋다. 희소 배열은 연속적인 값의 집합이라는 배열의 기본적인 개념과 맞지 않으며, 성능에도 좋지 않은 영향을 준다. 배열에는 같은 타입의 요소를 연속적으로 위치시키는 것이 최선이다.

***

- ### 배열 생성
   - 배열 리터럴<br><br>
    ```js
    const arr = [1, 2, 3];
    console.log(arr.length); // 3

    const arr2 = [1, ,3] // 희소 배열
    console.log(arr2.length);
    console.log(arr2); // [1, empty, 3]
    console.log(arr2[2]); // undefined
    ```
   - Array 생성자 함수<br><br>
    ```js
    // 전달된 인수가 1개이고 숫자인 경우 길이가 10인 배열이 생성된다.
    const arr = new Array(10);
    console.log(arr); // [empty x 10]
    console.log(arr.length); // 10

    // 전달된 인수가 없는 경우 빈 배열을 생성한다. 즉, 배열 리터럴 []과 같다.
    const arr2 = new Array(); // []

    // 전달된 인수가 2개 이상이거나 숫자가 아닌 경우 인수를 요소로 갖는 배열을 생성한다.
    const arr3 = new Array(1, 2, 3); // [1, 2, 3]

    // 전달된 인수가 1개지만 숫자가 아니라면 인수를 요소로 갖는 배열을 생성한다.
    const arr4 = new Array({}); // [{}]
    ```
   - Array.of<br><br>
    ```js
    // Array 생성자와 달리 전달된 인수가 1개이고 숫자이더라도 인수를 요소로 갖는 배열을 생성한다.
    const arr = Array.of(1); // [1]

    const arr2 = Array.of(1, 2, 3); // [1, 2, 3]
    const arr3 = Array.of('string'); // ['string']
    ```
   - Array.from : 유사 배열 객체 또는 이터러블 객체를 인수로 전달받아 배열로 변환하여 반환<br><br>
    ```js
    const arr = Array.from({ length: 2, 0: 'a', 1: 'b' }); // ['a', 'b']
    const arr2 = Array.from({ length: 2, 0: 'a', 2: 'b' }); // ['a', undefined]
    
    const arr3 = Array.from('Hello'); // ['H', 'e', 'l', 'l', 'o']

    const arr4 = Array.from([1, 2, 3], x => x + x); // [2, 4, 6]
    ```

- ### 배열 요소의 참조

    ```js
    const arr = [1, 2];
    console.log(arr[0]); // 1
    console.log(arr[2]); // undefined
    ```

- ### 배열 요소의 추가와 갱신

    ```js
    const arr = [];

    // 배열 요소의 추가
    arr[0] = 1;
    arr['1'] = 2;

    // 프로퍼티 추가
    arr['foo'] = 3;
    arr.bar = 4;
    arr[1.1] = 5;
    arr[-1] = 6;

    console.log(arr); // [1, 2, foo: 3, bar: 4, '1.1': 5, '-1': 6]

    // 프로퍼티는 length에 영향을 주지 않는다.
    console.log(arr.length); // 2
    ```

- ### 배열 요소의 삭제

    ```js
    const arr = [1, 2, 3];

    // 배열 요소의 삭제
    delete arr[1];
    console.log(arr); // [1, empty, 3]

    // length 프로퍼티에 영향을 주지 않는다. 즉 희소 배열이 된다.
    console.log(arr.length); // 3
    ```

** delete 연산자는 객체의 프로퍼티를 삭제한다. 하지만 해당 배열을 희소배열로 만들기 때문에 사용하지 않는 것이 좋다.
삭제를 위해서 Array.prototype.splice메서드를 사용한다

   ```js
    const arr = [1, 2, 3];

    // Array.prototype.splice(삭제를 시작할 인덱스, 삭제할 요소 수)
    // arr[1]부터 1개의 요소를 제거
    arr.splice(1, 1);
    console.log(arr); // [1, 3]

    // length 프로퍼티가 자동 갱신된다.
    console.log(arr.length); // 2
   ```

# Stack

- ### 스택이란 ? (push, pop)<br>
    스택은 '차곡 차곡 쌓여진 더미'를 의미한다. 데이터를 마지막에 넣고, 마지막에 넣은 데이터를 먼저 꺼내는 후입선출(LIFO - Last In First Out)방식의 자료구조다.<br>
    스택에 데이터를 넣는 것을 푸시라 하고 스택에서 데이터를 꺼내는 것을 팝이라 한다.<br><br>

Array.prototype.push
- push 메서드는 인수로 전달받은 모든 값을 원본 배열의 마지막 요소로 추가하고 변경된 **length 프로퍼티 값을 반환**한다.<br>
- push 메서드는 원본 배열을 직접 변경한다. 따라서 push 메서드보다 es6의 스프레드 문법을 사용하는 편이 좋다.<br>
- 성능 면에서 좋지 않다. 마지막 요소로 추가할 요소가 하나뿐이라면 push 메서드 보다 length 프로퍼티를 사용하는게 더 빠르다.

```js
const arr = [1, 2];

let result = arr.push(3, 4);
console.log(result); // 4
console.log(arr); // [1, 2, 3, 4]

arr[arr.length] = 5;
console.log(arr); // [1, 2, 3, 4, 5]

const newArr = [...arr, 6];
console.log(newArr); // [1, 2, 3, 4, 5, 6];
console.log(arr); // [1, 2, 3, 4, 5];
```

Array.prototype.pop
- pop 메서드는 원본 배열에서 마지막 요소를 제거하고 제거한 요소를 반환한다.<br>
- 원본이 빈 배열이라면 undefined를 반환한다.<br>
- pop 메서드는 원본 배열을 직접 변경한다.

```js
const arr = [1, 2];

let result = arr.pop();
console.log(result); // 2

console.log(arr); // [1]
```

# Queue

- ### Queue란 ? (push, shift) <br>
    스택은 '차곡 차곡 쌓여진 더미'를 의미한다. 데이터를 마지막에 넣고, 처음 데이터, 즉 가장 먼저 넣은 데이터를 먼저 꺼내는 선입선출(FIFO - First In First Out)방식의 자료구조다.<br>
    스택은 언제나 마지막에 넣은 최신 데이터를 취득하지만 큐는 언제나 데이터를 넣은 순서대로 취득한다.<br><br>

Array.prototype.shift
- shift 메서드는 원본 배열에서 첫 번째 요소를 제거하고 제거한 요소를 반환한다.<br>
- 원본이 빈 배열이라면 undefined를 반환한다.<br>
- shift 메서드는 원본 배열을 직접 변경한다.

```js
const arr = [1, 2];

let result = arr.shift();
console.log(result); // 1

console.log(arr); // [2]
```

# LinkedList

- ### LinkedList란 ?<br>
    각 노드가 데이터와 포인터를 가지고 한 줄로 연결되어 있는 방식으로 데이터를 저장하는 자료 구조이다.(데이터들을 링크로 연결)<br>
    이름에서 말하듯이 데이터를 담고 있는 노드들이 연결되어 있는데, 노드의 포인터가 다음이나 이전의 노드와의 연결을 담당하게 된다.<br><br>

배열 리스트
- 가장 간단한 메모리 데이터 구조이다.
- (장) 동일한 데이터 타입을 연속적으로 저장할 수 있다.
- (장) 간단하고, 사용이 쉬우며 데이터를 참조하기 쉽다.
- (단) 고정된 크기(JS 제외)를 가지고 있어서 배열의 처음이나 중간에서 원소를 넣고 빼려면 비싼 연산을 빈번하게 해야 한다.
- 탐색과 정렬을 자주 한다면 배열 리스트

연결 리스트
- 일련의 원소를 배열처럼 차례대로 저장하지만 원소들이 메모리상에 연속적으로 위치하지 않는다. 노드로 구현된 리스트이다. 링크 하나에 4 byte 메모리를 차지하며, 더블 링크드일 경우엔 노드 하나에 8 byte의 링크 메모리를 차지한다.
- (장) 배열에 비해 데이터의 추가 및 삽입이 용이하다.
- (장) 배열보다 메모리를 효율적으로 쓸 수 있다.
- (단) 특정 위치의 데이터를 검색하기 위해서는 처음부터 끝까지 순회해야 하기 때문에 탐색에 비효율적이다.
- 추가와 삭제가 많다면 연결 리스트

```js
class Node {
  constructor(data) {
    this.data = data;
    this.next = null;
  }
}


class LinkedList {
  constructor() {
    this.head = null;
    this.length = 0;
  }

  append(data) {
    let node = new Node(data);
    let curr = this.head;
    if (!curr) {
      this.head = node;
    } else {
      while(curr.next) {
        curr = curr.next;
      }
      curr.next = node;
    }
    this.length++;
  }

  search(position) {
    if (position < 0 || position > this.length) return null;

    let curr = this.head;
    let index = 0;
    while(index++ < position) {
      curr = curr.next;
    }

    return curr.data;
  }

  removeAt(position) {
    if (position < 0 || position > this.length) return null;
    
    let curr = this.head;
    let prev, index = 0;

    if (position === 0) {
      this.head = curr.next;
    } else {
      while(index++ < position) {
        prev = curr;
        curr = curr.next;
      }

      prev.next = curr.next;
    }
    this.length--;
    curr.next = null;

    return curr.data;
  }

  indexOf(data) {
    let curr = this.head;
    let index = 0;
    while(curr) {
      if (curr.data === data) return index;
      index++;
      curr = curr.next;
    }
    return -1;
  }

  remove(data) {
    let index = this.indexOf(data);
    return this.removeAt(index);
  }
}
```

참조 : https://velog.io/@riceintheramen/Linked-list<br>
참조 : https://boycoding.tistory.com/33