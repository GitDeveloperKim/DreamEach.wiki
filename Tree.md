## 트리 (Tree)
# 이진트리에서 
* 부모노드 : N
* 자식 노드 : Nx2, Nx2+1
* 자식 노드 -> 부모노드 : N/2
* 필요한 노드의 개수 2*N-1 
## 세그먼트 트리 (Segment Tree)
백준 이론 설명 [click](https://www.acmicpc.net/blog/view/9)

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
___
문제풀이 [백준2042](https://github.com/GitDeveloperKim/DreamEach/blob/master/DreamEach/src/baekjoon2042/Main.java)