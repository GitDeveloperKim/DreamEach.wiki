## 트리 (Tree)
# 이진트리에서 
* 부모노드 : N
* 자식 노드 : Nx2, Nx2+1
* 자식 노드 -> 부모노드 : N/2
* 필요한 노드의 개수 2^h+1 -1 or 보통 4*N이면 커버 가능 (종만북) 
* 트리의 높이 logN
### 문제풀이
[백준 10815](https://github.com/GitDeveloperKim/DreamEach/blob/master/DreamEach/src/binarysearch/baekjoon10815/Main.java)
[백준 5639](https://github.com/GitDeveloperKim/DreamEach/blob/master/DreamEach/src/tree/baekjoon5639/Main.java)
## 세그먼트 트리 (Segment Tree)
백준 이론 설명 [click](https://www.acmicpc.net/blog/view/9)
___
문제풀이 [백준2042](https://github.com/GitDeveloperKim/DreamEach/blob/master/DreamEach/src/baekjoon2042/Main.java)

세그먼트 트리 생성 수도코드
<pre>
<code>
static long init (int node, int start, int end) {
	if (start == end) {
		// leaf node
		return tree[node] = array[start];
	} else {
		// not leaf node
		return tree[node] = init (node*2, start, (start+end)/2) + init (node*2+1, (start+end)/2+1, end);	// init left child node and right child node 
	}
}
</code>
</pre>
구간합 구하기 수도코드 
left right 가 찾아야 하는 구간, start, end가 탐색 구간 
<pre>
<code>
static long sum (int node, int start, int end, int left, int right) {
	if (left > end || right < start) {
		return 0;
	} 
	if (left <= start && end <= right) {
		return tree[node];
	}
	return sum (node*2, start, (start+end)/2, left, right) + sum (node*2+1, (start+end)/2+1, end, left, right);		
}
</code>
</pre>
세그먼트 트리 업데이트 수도코드
<pre>
<code>
static void update (int node, int start, int end, int index, long diff) {
	if (index < start || index > end) 
		return;
	tree[node] += diff;	
	if (start != end) {
		update (node*2, start, (start+end)/2, index, diff);
		update (node*2+1, (start+end)/2+1, end, index, diff);
	}
}
</code>
</pre>

### Fenwick Tree
백준 이론 설명 [click](https://www.acmicpc.net/blog/view/21)
