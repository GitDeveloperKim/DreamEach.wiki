### 구현 
- dx = {0, -1, 0, 1} // 동서남북
- dy = {1, 0, -1, 0} 

- public static int[] Dx = new int[]{-2, -2, -1, -1, 1, 1, 2, 2}; // 체스 말
- public static int[] Dy = new int[]{1, -1, 2, -2, 2, -2, 1, -1}; 

- x,y = 2,2 // 현재 위치

- 다음위치 
- nx = x + dx[i]
- ny = y + dy[i]
- arr[ny][nx] // 반대로 넣어야 x,y 의미 


### 스위핑 


### 투포인터