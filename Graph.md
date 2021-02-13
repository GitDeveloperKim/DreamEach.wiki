## Graph
## Vertex, Edge
## 그래프 표현
* 인접 행렬 (Adjacent Matrix)
* 인접 리스트 (Adjacent List)
* 인접 셋 (Adjacency Set)
* 간선의 배열 
<pre><code>
// declare
public static ArrayList <ArrayList<Integer>> graph;

// init
graph = new ArrayList<ArrayList<Integer>>();

// input 		
for (int i = 0; i < N+1; i++) {
	graph.add(new ArrayList<Integer>());
}

// adjacent list example
for (int i = 0; i < M; i++) {
	int []temp = new int[2];
	temp[0] = in.nextInt();          // src
	temp[1] = in.nextInt();          // dst
	graph.get(temp[0]).add(temp[1]); // from src to dst
}
</code></pre>

## 위상정렬 (Topological Sort)
위상정렬 개념 [click](https://terms.naver.com/entry.nhn?docId=3579618&cid=59086&categoryId=59093)
<pre><code> 
// input 
for (int i = 0; i < M; i++) {
	cin >> a;
	cin >> b;
	++indegree[b]; // 두번째 도착지 갯수를 저장해둔다
	topology[a].push_back(b);  
}
// init 
queue <int> q;

for (int i = 1; i <= N; i++) {
	if (indegree[i] == 0) {
		q.push(i);					
	}
}

// topology sort 
while (!q.empty()) {
	int temp = q.front();
	q.pop();
	cout << temp << " ";

	for (int i = 0; i < topology[temp].size(); i++) {			
		if (--indegree[topology[temp][i]] == 0) {
			q.push(topology[temp][i]);
		}			
	}
}
</pre></code>
* [백준 2252](https://www.acmicpc.net/problem/2252)
* [백준 1766](https://github.com/GitDeveloperKim/DreamEach/blob/master/DreamEach/src/topologysort/baekjoon1766/Main.java)

## 탐색
* 깊이 우선탐색 (DFS) 
* 너비 우선탐색 (BFS) 

## 최소비용신장트리 (MST: Minimum Spanning Tree)
* Prime
* Kruskal

## 최단 경로
**최단 거리 알고리즘 유형** 
1. 비가중 그래프에서의 최단 경로
2. 가중 그래프 
**최단 경로 알고리즘의 응용** 
1. 한곳에서 다른 곳으로 이동하는 가장 빠른길 찾기 
2. 한 도시에서 다른 도시로 데이터를 보내거나 이동하는 가장 경제적인 방법 찾기 
**간선의 가중치가 있는 그래프에서 두 정점 사이의 경로들 중에 간선의 가중치의 합이 최소인 경로**
1. 다익스트라 (Dijkstra)
2. 벨만-포드 (Bellman-Ford)
* 플로이드-워셜 (Floyd-Warshall)