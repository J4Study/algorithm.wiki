# 이진 탐색/이분 탐색(Binary Search) 이란?
**정렬되어 있는 배열**에서 특정한 값을 찾아내는 알고리즘이다.(정렬되어 있지 않으면 탐색할 수 없음) <br>
정렬된 데이터의 집합을 이분화 하면서 탐색하는것이다.<br><br>
배열의 **중간에 있는 임의의 값을 선택**하여 찾고자 하는 값 X와 비교한다. X가 중간 값보다 작으면 중간 값을 기준으로 좌측의 데이터들을 탐색하고, X가 중간값보다 크면 배열의 우측을 대상으로 다시 탐색한다. 동일한 방법으로 다시 중간의 값을 임의로 선택하고 비교한다. 해당 값을 찾을 때까지 이 과정을 반복한다.<br><br>
탐색하는 배열의 크기를 반으로 줄이면서 탐색할 수 있어, 이진 탐색/이분 탐색은 순차 탐색에 비해 엄청나게 빠른 속도로 원하는 데이터를 찾을 수 있다.<br>
***

< 구현 > 

    var arr = [2,5,8,29,38,50,87,92,100];

    function binarySearch (dataArray,target) {

        let low = 0;
        let high = dataArray.length - 1;
        let mid;
        let guess;

        while (low <= high) {
            mid = Math.floor((high + low) / 2); // 중앙값 인덱스
            guess = dataArray[mid]; // 중앙값

            console.log('mid: ' + mid + ', guess: ' + guess);
        
            if (guess === target) {
                return mid; // 해당 인데스
            } else if (guess > target) {
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }

        return -1;
    }

    console.log('29의 인덱스 : ' + binarySearch(arr, 29));

< 결과 >

    mid: 4, guess: 38
    mid: 1, guess: 5
    mid: 2, guess: 8
    mid: 3, guess: 29
    29의 인덱스 : 3

< 설명 ><br><br>
1단계
```
 [2]    [5]    [8]    [29]   [38]   [50]   [87]   [92]   [100]
arr[0] arr[1] arr[2] arr[3] arr[4] arr[5] arr[6] arr[7] arr[8]
```
- 배열의 중간값 mid 찾기 : mid = (9+0)/2 = 4(내림)
- 중간값 확인 : arr[4] = 38
- 값 비교 : 38 > 29<br>

2단계
```
 [2]    [5]    [8]    [29]
arr[0] arr[1] arr[2] arr[3]
```
- 중간값 이전의 배열 부분 확인 (인덱스 0 ~ 3)
- 배열의 중간값 mid 찾기 : mid = (3+0)/2 = 1(내림)
- 중간값 확인 : arr[1] = 5
- 값 비교 : 5 < 29<br>

3단계
```
  [8]    [29]
 arr[2] arr[3]
```
- 중간값 이후의 배열 부분 확인 (인덱스 2 ~ 3)
- 배열의 중간값 mid 찾기 : mid = (3+2)/2 = 2(내림)
- 중간값 확인 : arr[2] = 8
- 값 비교 : 8 < 29<br>

4단계
```
  [29]
 arr[3]
```
- 중간값 이후의 배열 부분 확인 (인덱스 3 ~ 3)
- 배열의 중간값 mid 찾기 : mid = (3+3)/2 = 3(내림)
- 중간값 확인 : arr[3] = 29
- 값 비교 : 29 == 29
- **29의 인덱스 : 3**


