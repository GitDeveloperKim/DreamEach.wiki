## 람다, sorting
<pre><code 
Arrays.sort(arr, (int []a, int []b)->a[0] - b[0]);
</code></pre>

## 자주쓰는 변수명, 함수명 
* from, to
* src, dst

## input 
* 입력 갯수가 주어지지 않았을 때 
* [참고](https://www.acmicpc.net/board/view/6682)
* [백준 5639](https://github.com/GitDeveloperKim/DreamEach/blob/master/DreamEach/src/tree/baekjoon5639/Main.java)
<pre><code>
Scanner in = new Scanner (System.in);
BufferedReader br = new BufferedReader (new InputStreamReader(System.in));
String str = null;
while ((str=br.readLine()) != null && str.length() != 0) {

}
</code></pre>

## 자바 우선순위 큐 (힙) 
* 낮은 숫자부터 큰숫자로 오름차순으로 정렬
* Collections.serverOrder(), Comparable() 를 이용하여 변경 
* peek() : top이 가리키는 데이터, 우선순위가 가장 높은 데이터 
* poll() : 값을 반환하여 삭제
* offer(), add() : 값을 입력한다 
<pre><code>
package Practice;

import java.util.PriorityQueue;

public class Practice_20191110 {

	public static void main(String[] args) {
		PriorityQueue<Integer> heap = new PriorityQueue<Integer>();
		
		heap.add(5);
		heap.add(4);
		heap.add(3);
		heap.add(2);
		heap.add(1);
		
		System.out.println("heap.poll()="+heap.poll());
	}

}
</code></pre>
출처 [click](https://blog.naver.com/pooojw/221703387961)

<pre><code>
pq = new PriorityQueue<>((int [] a, int [] b)-> (a[1] > b[1])? 1: -1); // int배열 두번째 요소를 이용하여 오름차순으로 우선순위 큐 선언 
</code></pre>
