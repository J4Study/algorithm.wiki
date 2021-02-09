# 이진 탐색/이분 탐색(Binary Search) 이란?
**정렬되어 있는 배열**에서 특정한 값을 찾아내는 알고리즘이다.(정렬되어 있지 않으면 탐색할 수 없음) <br>
배열의 **중간에 있는 임의의 값을 선택**하여 찾고자 하는 값 X와 비교한다. X가 중간 값보다 작으면 중간 값을 기준으로 좌측의 데이터들을 탐색하고, X가 중간값보다 크면 배열의 우측을 대상으로 다시 탐색한다. 동일한 방법으로 다시 중간의 값을 임의로 선택하고 비교한다. 해당 값을 찾을 때까지 이 과정을 반복한다.<br>
탐색하는 배열의 크기를 반으로 줄이면서 탐색할 수 있어, 이진 탐색/이분 탐색은 순차 탐색에 비해 엄청나게 빠른 속도로 원하는 데이터를 찾을 수 있다.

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
    29의 인덱스 : 3

