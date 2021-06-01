# Array(배열)

**배열이란?**

여러개의 값을 순차적으로 나열한 자료구조

> **요소(element)** : 배열이 가지고 있는 값  
> **인덱스(index)** : 자신의 위치를 나타내는 0 이상의 정수


자바스크립트에서 배열은 인덱스를 나타내는 문자열을 프로퍼티 키로 가지며, length 프로퍼티를 갖는 특수한 객체(Object) 타입이다!


배열과 일반 객체의 차이점은 배열은 '값의 순서'와 'length 프로퍼티'를 가지고 있다는 것이다.

자바스크립트 배열은 일반 배열보다 특정 요소를 탐색하거나 배열 요소를 삽입 또는 삭제하는 경우에는 더 빠르다.


<br>

**생성**
1) 배열 리터럴  
```js
const arr = [a, b, c];
```
2) Array 생성자 함수
```js
const arr = new Array(10);
console.log(arr.length);   // 10
```
3) Array.of, Array.from 메서드
```js
Array.of('a', 'b', 'c')

Array.from({length:2, 0: 'a', 1:'b'});    // [a, b]
Array.from('Hello');                      // ['H', 'e', 'l', 'l', 'o']
Array.from({length:3}, (_, i)=>i);        // [0, 1, 2]
```

**추가와 갱신**
```js
const arr = [0];

//요소 추가
arr[1] = 1;    //추가
arr['2'] = 2;
arr[4] = 4;
console.log(arr.length)    // 5 -> 희소배열이 됨

//프로퍼티 추가
arr['a'] = 1;
arr.b = 2;
arr[1.2] = 3;
arr[-1] = 4;

console.log(arr)    //[0, 1, 2, empty, 4, a:1, b:2, 1.2:3, -1:4]
console.log(arr.length)    // 5 -> 프로퍼티는 length에 영향을 주지 않는다.
```
**삭제**
```js
const arr = [1, 2, 3];

delete arr[1];
console.log(arr)    // [1, empty, 3] lenth 프로퍼티에 영향을 주지 않아 희소배열이 되므로 사용하지 않는 것이 좋다

arr.splice(1, 1);
console.log(arr)   // [1, 3]
```

----------
# Stack(스택)

**스택이란?**

데이터를 마지막에 밀어 넣고, 마지막 데이터를 먼저 꺼내는 후입 선출(LIFO) 방식의 자료구조이다.  
push와 pop 메서드를 사용하면 쉽게 구현할 수 있다.

```js
// push() -마지막 요소로 추가
const arr = [1, 2];
console.log(arr.push(3, 4));    // 4  마지막 요소로 추가하고, 변경된 length값을 반환

// pop() - 마지막 요소 제거
console.log(arr.pop())          // 4 ->제거한 요소를 반환
```

--------
# Queue(큐)

**큐란?**

데이터를 마지막에 밀어 넣고, 처음 데이터를 먼저 꺼내는 선입 선출(FIFO) 방식의 자료구조이다.  
push와 shift메서드를 사용하면 쉽게 구현할 수 있다.
```js
// push()
const arr = [1, 2];
console.log(arr.push(3, 4));      // 4

// shift() - 첫번째 요소 제거
console.log(arr.shift())          // 1 ->제거한 요소를 반환
```
-------
# LinkedList(연결리스트)

[참고](https://www.zerocho.com/category/Algorithm/post/58008a628475ed00152d6c4d)

