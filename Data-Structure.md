### 스택 (Stack) 

### 큐 (Queue)
<pre><code>
Queue<Integer> q = new LinkedList<Integer>();
q.add(1);
while(!q.isEmpty) {
    int temp = q.poll();
}
</code></pre>
### 연결 리스트 (Linked list)

### 이중연결 리스트 (Doubly Linked List)
* add, put, offer : deque의 first, last 요소 삽입
* addFirst(E e)
* addLast (E e)
* poll() : 제일 앞의 요소를 반환 받고, 요소 제거
* pollFirst() 
* pollLast()
* peek() : 제일 앞 요소를 반환 받고 요소를 제거하지 않는다
* peekFirst()
* peekLast() 
* get : First, Last에 있는 요소를 반환 받고 요소를 제거하지 않는다
* getFirst()
* getLast()
<pre><code>
import java.util.ArrayDeque;
import java.util.Deque;
import java.util.LinkedList;

public class Test {
    public static void main(String[] args) {
        Deque<Integer> deque1 = new ArrayDeque<>();
        Deque<Double> deque2 = new LinkedList<>();
    }
}
</pre></code>
* 참고 [click](https://eskeptor.tistory.com/98)

### 힙 (Heap) + 우선순위 큐(Priority Queue)
힙이란? [click](https://gmlwjd9405.github.io/2018/05/10/data-structure-heap.html)

### 셋 (SET)
* HashSet
- 중복된 값을 허용하지 않는다
- 순서를 보장하지 않는다 
- null 값을 저장할 수 있다 
- 내부적으로 HashMap을 사용하여 데이터 저장 

1) add()
2) remove()
3) size()
4) boolean contains(Object o)
5) isEmpty()

[백준 2776 암기왕](https://github.com/GitDeveloperKim/DreamEach/blob/master/DreamEach/src/hash/baekjoon2776/Main.java)

### 맵 (MAP)
* HashMap
* [my_code](https://github.com/GitDeveloperKim/DreamEach/commit/217edd0d93d3cf55ba955e0b8e2d0a74d7b8b99b)

### Sparse Table
* [click](http://blog.naver.com/PostView.nhn?blogId=kks227&logNo=220793361738&categoryNo=299&parentCategoryNo=0&viewDate=&currentPage=9&postListTopCurrentPage=1&from=postList)
* [click](https://onedaycoding.tistory.com/132)
* [click](https://blog.naver.com/mym0404/222237545153)

### 이중 우선순위 큐
[click](https://blog.naver.com/o____ri/222271033535)

