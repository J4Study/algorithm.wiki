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

<br><br>