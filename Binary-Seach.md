### 파라매트릭 서치

### Binary Search
* Binary Search에서 주의해야할 점은 while(left<=right)에서 등호를 꼭 붙여야 하는 것입니다.
안 붙이게 되면, 원소가 하나 남았을 때 찾고자 하는 값과 남아있는 원소를 비교하지 않고 바로 while 문을 빠져나올 수 있기 때문에 꼭 등호를 붙여야 합니다.
* 반대로 부등호를 빼면 lower bound를 찾을 수 있을것

### 문제 풀이
[백준2805 나무자르기](https://github.com/GitDeveloperKim/DreamEach/blob/master/DreamEach/src/binarysearch/baekjoon2805/Main.java)