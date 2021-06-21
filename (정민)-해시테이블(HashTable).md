# 해시테이블 (Hash Table)
1. 특징
* 해시 테이블이란 [키(Key)와 값(Value)] 이 하나의 쌍을 이루는 추상 자료형이다.
* 키(Key)와 값(Value)를 매핑시키는 과정을 해싱(Hashing) 이라고 한다.
* 검색 성능은 해시 함수의 성능과 해시 테이블의 크기에 좌우된다.
*  { "연필" : 200, "볼펜" : 300, "샤프" : 3000, "필통" : 15000 } 의 데이터가 있으면 키(Keys)를 특정 해시 함수(Hash Function)을 사용하여 다음과 같은 해시 테이블의 인덱스 형태로 만든 후 값(Values)을 저장한다.

![해시테이블](https://t1.daumcdn.net/cfile/tistory/99C13F495A61544C02)

2. 장점, 단점
* 해싱된 키(Hash Key)를 가지고 배열의 인덱스로 사용하기 때문에 삽입, 삭제, 검색이 매우 빠르다.
* 해시 함수(Hash Function)를 사용하는데 추가적인 연산이 필요하다.
* 적은 데이터 저장시 구현 방식에 따라 연결리스트(Linked List)를 사용하는 경우 오버 헤드의 부담이 생기고, 캐시 효율이 떨어진다.
* 해시 테이블(Hash Table)의 크기가 유한적이고 해시 함수(Hash Function)의 특성상 해시 충돌(Hash Collision)이 발생할 수 밖에 없다.
* 충돌이 없거나 적으면  O(1)의 상수 시간에 가까워지고, 충돌이 발생하면 할수록 성능은 점점 O(n)에 가까워진다.

3. 해시 충돌 (Hash Collision)
* 무한한 값(해시테이블에서는 KEY를 의미한다.)을 유한한 값(해시 테이블에서는 Hash를 의미한다.)으로 표현하면서 서로 다른 두 개 이상의 유한한 값이 동일한 출력 값을 가지게 된다는 것이다.

![](https://media.vlpt.us/post-images/cyranocoding/99252300-b226-11e9-89af-8fc0a61dbc3e/1YWWO5pFPN70lM7jOKsPHw.png)
* John과 Sandra의 hash가 같다. 이런 현상을 hash collision 이라고 한다.
* Hash Collision은 필연적으로 나타날 수 밖에 없다. n+1개의 비둘기가 n개의 비둘기 집에 들어간다면 적어도 1개 이상의 비둘기 집에 2마리 이상의 비둘기가 있을 것이다.

4. 해시 충돌 (Hash Collision) 의 해결 방법
1) chaining
**chaining**은 해시 테이블의 버킷을 관리하기위해 다른 자료구조(ex: LinkedList)를 더 추가하여 유연하게 만드는 구조 (더 자주 사용되는 기법)
2) open addressing 
**open addressing**은 해시테이블 버킷 크기는 고정시키되 저장해 둘 위치를 잘 찾는 데 관심을 둔 구조


> 사용법
```Java
// 해시테이블(Hash Table) 샘플 (chaining 기법 사용)

public class HashTable<K,V> {
 
  
    private transient HashTable.Bucket<?, ?>[] table;
 
    private static class Bucket<K, V> {
        public int hash; // 해시값
        public K key; // 키
        public V value; // 값
        public HashTable.Bucket<K, V> next; //
 
        public Bucket(int hash, K key, V value, Bucket<K, V> e) {
            this.hash = hash;
            this.key = key;
            this.value = value;
            this.next = e;
        }
    }
 
    public HashTable() {
        // 처음 10개정도의 bucket table 을 생성한다.
        table = new HashTable.Bucket<?, ?>[10];
    }
 
 
    public V put(K key, V value) {
 
        int hash = key.hashCode();
        // modular 연산을 통해 해시값을 얻어온다.
        int index = (hash) % table.length;
 
        // hash 깂이 동일한 것이 이미 추가되어 값만 업데이트하고 이전 값을  리턴한다.
        Bucket<K, V> entry = (Bucket<K, V>) table[index];
        for (; entry != null; entry = entry.next) {
            if ((entry.hash == hash) && entry.key.equals(key)) {
                V old = entry.value;
                entry.value = value;
                return old;
            }
        }
 
        // hash값이 동일한 것이 없으면 버킷의 리스트 맨앞에 데이터를 추가한다.
        Bucket newEntry = new Bucket(hash, key, value, (Bucket<K, V>) table[index]);
        table[index] = newEntry;
 
        return null;
    }
 
    public V get(K key) {
 
        int hash = key.hashCode();
        // modular 연산을 통해 해시값을 얻어온다.
        int index = (hash) % table.length;
 
        // hash값이 동일한 것이 있으면 리턴.
        Bucket<K, V> entry = (Bucket<K, V>) table[index];
        for (; entry != null; entry = entry.next) {
            if ((entry.hash == hash) && entry.key.equals(key)) {
                return entry.value;
            }
        }
        return null;
    }
}

```
위 코드에서 Bucket newEntry 선언 부분이 키값 충돌을 회피하기 위한 chaning 기법을 사용한 곳이다.

```Java
public class Main {

    public static void main(String[] args) throws IOException {
 
        // { (1 -> 20), (2 -> 70), (42 -> 80), (4 -> 25),
        // (12 -> 44) , (14 -> 32) (17 -> 11), (13 -> 78), (37 - > 98) }
        HashTable<Integer, Integer> hashTable = new HashTable<>();
 
        hashTable.put(1, 20)  ;
        hashTable.put(2, 70)  ;
        hashTable.put(42, 80) ;
        hashTable.put(4, 25)  ;
        hashTable.put(12, 44) ;
        hashTable.put(14, 32) ;
        hashTable.put(17, 11) ;
        hashTable.put(13, 78) ;
        hashTable.put(37, 98) ;
 
        System.out.println(hashTable.get(1)) ;
        System.out.println(hashTable.get(2)) ;
        System.out.println(hashTable.get(42)) ;
        System.out.println(hashTable.get(4)) ;
        System.out.println(hashTable.get(12)) ;
        System.out.println(hashTable.get(14)) ;
        System.out.println(hashTable.get(17)) ;
        System.out.println(hashTable.get(13)) ;
        System.out.println(hashTable.get(37)) ;
    }
 
}
```
