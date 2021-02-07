## 트리 (Tree)
# 이진트리에서 
* 부모노드 : N
* 자식 노드 : N*2, N*2+1
* 자식 노드 -> 부모노드 : N/2
* 필요한 노드의 개수 2*N-1 
## 세그먼트 트리 (Segment Tree)
백준 이론 설명 [click](https://www.acmicpc.net/blog/view/9)
''' c++
// a: 배열 a
// tree: 세그먼트 트리
// node: 세그먼트 트리 노드 번호
// node가 담당하는 합의 범위가 start ~ end
long long init(vector<long long> &a, vector<long long> &tree, int node, int start, int end) {
    if (start == end) {
        return tree[node] = a[start];
    } else {
        return tree[node] = init(a, tree, node*2, start, (start+end)/2) + init(a, tree, node*2+1, (start+end)/2+1, end);
    }
}
'''