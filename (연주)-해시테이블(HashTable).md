
## 해시 테이블(Hash Table)

: 해시 테이블은 키(key) 1개와 값(value) 1개가 1:1로 연관되어 <U>키에 결과 값을 저장하는 자료구조</U>이다.  
 &nbsp; 따라서 키를 이용하여 값을 도출할 수 있다.


![해시테이블](https://upload.wikimedia.org/wikipedia/commons/thumb/7/7d/Hash_table_3_1_1_0_1_0_0_SP.svg/440px-Hash_table_3_1_1_0_1_0_0_SP.svg.png)

> **해시함수(hash function)** 는 데이터의 효율적 관리를 목적으로 임의의 길이의 데이터를 **고정된 길이의 데이터로 매핑**하는 함수이다. 이 때 매핑 전 원래 데이터의 값을 키(key), 매핑 후 데이터의 값을 해시값(hash value), 매핑하는 과정 자체를 해싱(hashing)이라고 한다

<br>

키(key)는 해시함수(hash function)를 통해 해시(hash)로 변경이 되며 해시는 값(value)과 매칭되어 저장소에 저장이 된다.  

* **키(key)** : 고유한 값이며, 해시 함수의 input이 된다. 다양한 길이의 값이 될 수 있다. 이 상태로 최종 저장소에 저장이 되면 다양한 길이 만큼의 저장소를 구성해 두어야 하기 때문에 해시 함수로 값을 바꾸어 저장이 되어야 공간의 효율성을 추구할 수 있다.

* **해시함수(Hash Function)** : 키(key)를 해시(hash)로 바꿔주는 역할. 다양한 길이를 가지고 있는 키를 일정한 길이를 가지는 해시로 변경하여 저장소를 효율적으로 운영할 수 있도록 도와준다. 다만, 서로 다른 키가 같은 해시가 되는 경우를 해시 충돌(Hash Collision)이라고 하는데, <i style="color:gold;">해시 충돌을 일으키는 확률을 최대한 줄이는 함수를 만드는 것이 중요하다.</i>

* **해시(Hash)** : 해시 함수(Hash Function)의 결과물이며, 저장소(bucket, slot)에서 값(value)과 매칭되어 저장된다.

* **값(Value)** : 저장소(bucket, slot)에 최종적으로 저장되는 값으로 키와 매칭되어 저장, 삭제, 검색, 접근이 가능해야 한다.
<br>

---------------


## 해시 충돌(Collision)  

해시충돌(Collision)을 해결하는 방법으로 우회해서 해결하는 방법으로 개방 주소법(Open Address), 값을 연결하는 분리 연결법이 있다.  

### 1. 개방 주소법(Open Address)  
: 해시 충돌이 발생하면 테이블 내의 새로운 주소를 탐사(Probe)한 후, 비어있는 곳에 충돌된 데이터를 입력하는 방식이다. 해시 함수를 통해서 얻은 인덱스가 아니라 다른 인덱스를 허용한다는 의미로 개방 주소(Open Address)라고 한다.  


*  선형 탐사법(Linear Probing) : 충돌시, n만큼 이동한 인덱스 부여
*  제곱 탐사법(Quadratic Probing) : n(충돌횟수)^2^만큼 이동하여 탐사한 인덱스 부여
*  이중해싱(Double Hashing) : 충돌시, 또 다른 해시함수를 이용하여 이동할 탐사폭을 구함

<br>

### 2. 분리 연결법(Separate Chaining)  
: 해쉬 테이블의 버킷에 하나의 값이 아니라 링크드 리스트(Linked List)나 트리(Tree)를 사용하는 방법  
  
<br>

<b>* 테이블 크기 재할당(Resizing)</b>  
개방 주소법으로 탐사 시 테이블이 꽉 찼을 경우 기존 크기의 두 배정도로 새로운 테이블을 선언해서 기존 테이블의 데이터를 그대로 옮겨 담는 방법을 사용한다. 
분리 연결법을 사용한 해시 테이블의 경우 재해싱(Rehashing)을 통해 너무 길어진 리스트의 길이를 나누어서 다시 저장하는 방법을 사용하기도 한다.

<br><br><br>

-------------------


## * Map과 Set

자바스크립트에서 해쉬 테이블은 Object가 대표적이지만, 다른 프로그래밍 언어에 존재하는 해쉬 테이블의 종류인 Map, Set 또한 ES6 이후 자바스크립트에 추가가 되었다.
<br>

- **Map** : 자바스크립트의 객체에서 key는 언제나 문자열만 가능하지만, Map은 key에 함수, 숫자, 배열 같은 타입이 들어오는 것도 가능하다. 또한 객체는 정렬되지 않은 반면, Map은 order가 있다.

- **Set** : Set은 Map과 거의 유사하지만, 메모리 공간에 value는 저장하지 않고 key만 저장한다는 점이 다르다. Set에서는 key = value 라고 볼 수 있다.

<br><br>

JavaScript 에는 Key - Value로 이루어진 Object가 있는데 왜 Map과 Set이 나온 것 일까?

일반 객체로는 이런 문제점을 해결 할 수 없다.
* 객체의 키로 내장 메소드의 이름을 사용할 시 이름 충돌이 일어날 수 있다.
* 속성의 Key는 항상 문자열 이어야 한다.
* 객체에 얼마나 많은 속성이 존재하는지 알아낼 수 있는 효과적인 방법이 없다.(size나 length 같은 메서드가 없다.)
* 일반 객체를 반복하려면 많은 비용이 소모된다.  
	여기서 가장 큰 문제점은 일반 객체는 iterable 하지 않기 때문에 **iterable을 사용하는 모든 문법에 객체를 사용할 수 없다.**  
  

하지만 위의 기능들을 필요로 하지 않는다면, 일반 객체를 사용하는 것이 올바른 선택일 수 있다.  
<br>

### Map 사용법

```js
const myMap = new Map;			// 생성
myMap.set('abc', 'apple');		// 추가

const obj1 = { name: 'lyj', gender: 'F'};
const obj2 = {};

myMap.set(obj1, obj2);			// 키와 값으로 객체를 받을 수 있음
myMap.get(obj1); 			// -> {}

for(const [key, value] of myMap) { 
	console.log(`${key} = ${value}`);  // -> abc = apple [object Object] = [object Object]
}

myMap.forEach(value, key) => { 		// 다른 forEach와의 호환을 위해서 value, key 순
	console.log(`${key} = ${value}`);  
}, myMap);

myMap.clear();				// 전부 삭제 
console.log(myMap.size);		// 0

```
<br>  

### Set 사용법
```js
let mySet = new Set;				// 생성
let iterSet = new Set([1, 2, 3]);		// iterable한 객체로 초기값 셋팅

console.log(iterSet.size);			// -> 3
console.log(iterSet.has(1));			// -> true

mySet.add(1).add(2).add(3);			// 추가
mySet.delete(1).delete(2);			// 삭제 
iterSet.forEach((value, value, iter) => v);     // Array.prototype.forEach 와 같은 forEach를 제공함
iterSet.clear();				// 모든 값 삭제
```

<br><br><br>


*참고  
- https://velog.io/@cyranocoding/Hash-Hashing-Hash-Table%ED%95%B4%EC%8B%9C-%ED%95%B4%EC%8B%B1-%ED%95%B4%EC%8B%9C%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%9E%90%EB%A3%8C%EA%B5%AC%EC%A1%B0%EC%9D%98-%EC%9D%B4%ED%95%B4-6ijyonph6o
- https://excelsior-cjh.tistory.com/125

- https://evan-moon.github.io/2019/06/25/hashtable-with-js/
- https://velog.io/@yesdoing/JavaScript-Collections