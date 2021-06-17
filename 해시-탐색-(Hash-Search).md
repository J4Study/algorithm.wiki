<br>

해시 테이블의 기본연산(삽입, 삭제, 탐색) 중 하나인 탐색을 알기 보기 위해 해시 테이블을 먼저 알아보자.  

-> [해시테이블(HashTable)]((연주)-해시테이블(HashTable))

<br>

***

## * 해시 탐색(Hash Search)
선형 탐색법이나 이진 탐색법의 전제 조건은 어떤 데이터가 어느 index에 들어 있는지 전혀 모르는 상태에서 검색을 시작한다는 것이었다. 하지만, 해시 탐색법 은 데이터의 '내용' 과 저장한 곳의 'index' 를 미리 연결해 줌으로써 짧은 시간에 탐색할 수 있도록 고안된 알고리즘 이다.
해시 탐색법은 '데이터를 데이터와 같은 index에 넣어 두면 한 번에 찾을 수 있지 않을까?' 라는 생각에서 시작된다.(-> 직접주소테이블 - Direct Address Table)   
예를 들어, ​ 해시가 24인 데이터는 index 24 에 넣어 두고, ​ 6은 index 6​ 에 넣어두는 방법이다.
<br>
하지만 직접주소테이블은 낭비되는(비어있는) 메모리가 많다는 단점이 있다.  

<i>이를 해시함수로 보완하여 만든 게 해시테이블이다.</i>
  
<br>

### 시간복잡도
각각의 Key값은 해시함수에 의해 고유한 index를 가지게 되어 바로 접근할 수 있으므로 평균 O(1)의 시간복잡도로 데이터를 조회할 수 있다. 하지만 `데이터의 충돌`이 발생한 경우 Chaining에 연결된 리스트들까지 검색을 해야 하므로 O(N)까지 시간복잡도가 증가할 수 있다.

<br>

## **Javascript에서의 구현**
```js

class HashTable {
  constructor(size) {
    this.table  = new Array(size);
    this.values = [];
  }

  //해시함수
  hash(string) {
    const H   = 37;
    let total = 0;

    for (var i = 0; i < string.length; i++) {
      total += H * total + string.charCodeAt(i);
    }
    total %= this.table.length;
    if (total < 1) {
      this.table.length -1
    }
    return parseInt(total);
  }

  put(data) {
    const pos = this.hash(data);
    this.table[pos] = data;
  }

  get(key) {
    return this.table[this.hash(key)];
  }

```


```js
class HashTable {
  constructor() {
    this.values = {};
    this.length =  0;
    this.size =  0;
  }

  calculateHash(key) {
    return key.toString().length % this.size;
  }

  insert(key, value) {
    const hash = this.calculateHash(key);
    if (!this.values.hasOwnProperty(hash)) {
      this.values[hash] = {};
    }
    if (!this.values[hash].hasOwnProperty(key)) {
       this.length++;
    }
    this.values[hash][key] = value;
  }

  search(key) {
     const hash = this.calculateHash(key);
     if (this.values.hasOwnProperty(hash) && this.values[hash].hasOwnProperty(key)) {
       return this.values[hash][key];
     } else {
       return null;
     }
  }
}
```
**출력**
```js
const ht = new HashTable();
ht.insert("Canada", "300");
ht.insert("Germany", "100");
ht.insert("Italy", "50");
console.log(ht.search("Italy"));

```
```
50
```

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
- https://velog.io/@yesdoing/JavaScript-Collections