# HashTable

- ### 해시테이블이란 ? <br>
    원소가 저장될 자리가 원소의 값에 의해 결정되는 자료구조다.<br>
    즉, 저장된 자료와의 비교를 통해 자리를 찾지 않고 단 한 번의 계산으로 자신의 자리를 찾는다.<br>
    (원소끼리 비교해 자리를 찾는 것이 아니라 자신의 값이 자신의 자리를 바로 결정한다.)<br><br>

해시 함수는 키값을 입력 받아 테이블 상의 주소를 리턴한다.<br>
해시 테이블은 저장 주소를 단번에 계산할 수 있지만 만약 다른 키 값이 해싱을 통해 같은 해시를 받았다면, 같은 값을 한 자리에 넣을 수 없다.<br>
이렇게 해시 테이블 내의 한 주소를 놓고 두 개 이상의 원소가 자리를 다투는 것을 ***충돌(Collision)*** 이라고 한다.<br><br>

충돌 해결에는 크게 두가지 방법이 있다.<br>
- 첫 번째는 체이닝인데, 해시 테이블의 각 주소가 연결 리스트의 헤더 역할을 하고, 여기에 해당 주소로 들어오는 원소들이 연결 리스트로 연결되는 것이다.<br>
- 두 번째는 개방 주소 방법인데, 체이닝처럼 추가 공간을 사용하지 않고 어떻게든 해시 테이블 안에서 충돌을 해결한다. 충돌이 일어나면 원소가 원래 들어갈 자리가 아니더라도 테이블의 다른 자리를 찾아 들어간다.<br>

***

- ### 체이닝
같은 주소로 해싱되는 원소를 모두 하나의 연결 리스트에 매달아서 관리한다.<br>
![](https://blog.kakaocdn.net/dn/cWVpUJ/btqT6G9nyuO/xFacwxno5heJw9dGsGudi1/img.png)<br><br>

- ### 개방주소 방법
개방주소 방법은 체이닝과 같은 추가 공간을 허용하지 않는다. 충돌이 일어나더라도 어떻게든 주어진 테이블 공간에서 해결한다. 따라서 모든 원소가 반드시 자신의 해시값과 일치하는 주소에 저장된다는 보장은 없다.<br><br>

   - 선형 탐사법(Linear Probing)<br><br>

선형 탐사법은 선형으로 순차적으로 탐사하는 방법이다.<br>
만약 해시 함수에 a을 넣었을 때, 1이 나오고 b를 넣었을때 값이 1이 나와 충돌이 발생하게 되면 값을 2번 인덱스에 저장한다. 이런 방식으로 빈 공간이 나타날 때까지 순차적으로 탐사를 진행한다.<br>
 
```js
0	1	2	3	4	5
 	a	b	c	d	 	 
```

선형 탐사법의 단점은 특정 해시 값의 주변이 모두 채워져 있는 일차 군집화(Primary Clustering) 문제에 취약하다는 것이다.<br>
같은 해시가 여러 번 나오는 상황이라면, 선형 탐사법을 사용하면 데이터가 연속되게 저장될 가능성이 높아진다. <br>
이런 경우 해시의 값이 1이 나왔을 때뿐만 아니라 2나 3이 나왔을 때도 충돌이 발생한다.<br>
이미 해시 값으로 2, 3에 해당하는 곳에 데이터가 저장되어있기 때문에, 계속해서 해시 값으로 1이 나왔고, 새롭게 2, 3이 나오더라도, 저장하려고 하는 공간에 데이터가 있기 때문에 충돌이 나게 된다.<br>
이런 식으로 충돌이 계속될수록 데이터가 연속되게 저장되기 때문에 데이터 덩어리가 더 커진다. 이것이 바로 Primary Clustering 이다.<br><br>

   - 제곱 탐사법(Quadratic Probing)<br><br>

제곱 탐사법은 탐사하는 폭이 고정폭이 아닌 제곱으로 늘어나는 부분에서 선형 탐사법과 차이점을 가진다.<br>
첫 번째 충돌이 발생했을 때는 충돌 난 지점을부터 1의 제곱만큼, 두 번째 충돌이 발생했을 때는 2의 제곱만큼, 세 번째는 3의 제곱만큼 탐사하는 스텝이 빠르게 커진다.<br>
선형 탐사법 때와 동일한 상황에서 제곱 탐사법을 사용하면 해시 테이블은 아래와 같은 모양이 된다.
 
```js
0	1	2	3	4	5	6	...	10
 	a	b	 	c	 	 	 	 d
```

첫번째 충돌이 났을 때 a은 충돌난 1번 인덱스로부터 1의 제곱 = 1만큼의 옆 인덱스로 들어간다.<br>
두번째 충돌이 났을 때 b은 충돌이 난 1번 인덱스로부터 2의 제곱 = 4만큼의 옆 인덱스로 들어간다.<br>
세번째 충돌이 났을 때 c은 충돌이 난 1번 인덱스로부터 3의 제곱 = 9만큼의 옆 인덱스로 들어간다.<br>

이렇게 제곱 탐사법을 사용하면 충돌이 발생하더라도 데이터의 밀집도가 선형 탐사법보다 많이 낮기 때문에 다른 해시값까지 영향을 받아서 연쇄적으로 충돌이 발생할 확률이 많이 줄어든다.<br>
그래도 결국 해시로 1이 여러 번 나오면 계속 충돌이 나는 것은 피할 수 없다.<br>
결국 데이터의 군집은 피할 수 없는 숙명이므로 이 현상을 이차 군집화(Secondary Clustering)이라고 부른다.<br><br>

   - 이중 해싱(Double Hashing)<br><br>

이중 해싱은 해시 함수를 이중으로 사용하는 것을 뜻한다.<br>
하나는 최초 해시를 얻을 때 사용하고, 다른 하나는 충돌이 났을 경우 탐사 이동폭을 얻기 위해 사용한다.<br>
이렇게 하면, 최초 해시로 같은 값이 나오더라도 다른 해시 함수를 거치면서 다른 탐사 이동폭을 제공하기 때문에 다른 공간에 값이 골고루 저장될 확률도 높아진다.<br><br>

위의 선형 탐사법과 제곱 탐사법을 사용했다면 모두 해시의 결과가 1이어서 연쇄적으로 충돌이 발생해야 할 값들이다.<br>
하지만 이중 해싱을 사용하면 한 번의 충돌만으로 모든 값을 저장할 수 있다.<br>


```js
(완성본 아님)

const getIndexBelowMaxForKey = function(str, max){
      var hash = 0;
      for (var i = 0; i < str.length; i++) {
        hash = (hash<<5) + hash + str.charCodeAt(i);
           hash = hash & hash;
        hash = Math.abs(hash);
      }
      return hash % max;
};

class HashTable {
  constructor() {
    this.limit = 8;
    this.storage = LimitedArray(this._limit);
  }

  insert(k, v) {
    var index = getIndexBelowMaxForKey(k, this.limit);
    let value = this.storage.get(index);
    let obj = {};
    if (value) {
      obj = value;
      obj[k] = v;
      this.storage.set(index, obj);
    } else {
      obj[k] = v;
      this.storage.set(index, obj);
    }
  }

  retrieve(k) {
    var index = getIndexBelowMaxForKey(k, this.limit);
    return this.storage.get(index)[k];
  }

  remove(k) {
    var index = getIndexBelowMaxForKey(k, this.limit);
    this.storage.each(function (el, i) {
      if (index === i) {
        delete el[k];
      }
    });
  }
}

```
### javascript - Map, Set<br>
자바스크립트에서 해쉬 테이블은 Object가 대표적이지만, 다른 프로그래밍 언어에 존재하는 해쉬 테이블의 종류인 Map, Set 또한 ES6 이후 자바스크립트에 추가가 되었다.<br>
- Map : 자바스크립트의 객체에서 key는 언제나 문자열만 가능하지만, Map은 key에 함수, 숫자, 배열 같은 타입이 들어오는 것도 가능하다.<br>
또한 객체는 정렬되지 않은 반면, Map은 order가 있다.<br>
- Set : Set은 Map과 거의 유사하지만, 메모리 공간에 value는 저장하지 않고 key만 저장한다는 점이 다르다.

HashTable : https://evan-moon.github.io/2019/06/25/hashtable-with-js/<br>
Map, Set : https://velog.io/@yesdoing/JavaScript-Collections