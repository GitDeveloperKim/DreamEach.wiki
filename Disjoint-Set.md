### disjoint set 
[click](https://gmlwjd9405.github.io/2018/08/31/algorithm-union-find.html)

### union
<pre><code>
public static int find (int x) {
	if (x == parent[x]) {
		return x;
	} else {
		return parent[x] = find(parent[x]);
	}		
}
</pre></code>
### find
<pre><code>
public static void union (int x, int y) {
	x = find(x);
	y = find(y);
	
	if (x != y) {
		parent[y] = x;
	}
}
</pre></code>