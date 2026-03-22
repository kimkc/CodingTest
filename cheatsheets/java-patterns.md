# Java 알고리즘 패턴 치트시트

## BFS 템플릿
```java
Queue<int[]> q = new LinkedList<>();
boolean[][] visited = new boolean[n][m];
q.offer(new int[]{sx, sy});
visited[sx][sy] = true;

while (!q.isEmpty()) {
    int[] cur = q.poll();
    int x = cur[0], y = cur[1];

    for (int d = 0; d < 4; d++) {
        int nx = x + dx[d];
        int ny = y + dy[d];
        if (nx < 0 || ny < 0 || nx >= n || ny >= m) continue;
        if (visited[nx][ny]) continue;
        visited[nx][ny] = true;
        q.offer(new int[]{nx, ny});
    }
}
```

## DFS 템플릿
```java
static void dfs(int x) {
    visited[x] = true;
    for (int next : graph[x]) {
        if (!visited[next]) dfs(next);
    }
}
```

## 이분탐색 템플릿
```java
int left = 0, right = n - 1;
while (left <= right) {
    int mid = (left + right) / 2;
    if (arr[mid] == target) {
        break;
    } else if (arr[mid] < target) {
        left = mid + 1;
    } else {
        right = mid - 1;
    }
}
```

## 투포인터 템플릿
```java
int left = 0, right = 0, sum = 0;
while (right < n) {
    sum += arr[right++];
    while (sum > target) {
        sum -= arr[left++];
    }
}
```

## Union-Find 템플릿
```java
static int find(int x) {
    if (parent[x] == x) return x;
    return parent[x] = find(parent[x]);
}

static void union(int a, int b) {
    a = find(a);
    b = find(b);
    if (a != b) parent[b] = a;
}
```
