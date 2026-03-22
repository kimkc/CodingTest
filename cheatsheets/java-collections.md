# Java Collections 치트시트

## ArrayList
```java
List<Integer> list = new ArrayList<>();
list.add(1);
list.get(0);
list.remove(0);
list.size();
```

## HashMap
```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.get("a");
map.getOrDefault("b", 0);
map.containsKey("a");
```

### 빈도수 세기
```java
map.put(key, map.getOrDefault(key, 0) + 1);
```

## HashSet
```java
Set<Integer> set = new HashSet<>();
set.add(1);
set.contains(1);
set.remove(1);
```

## Queue
```java
Queue<Integer> q = new LinkedList<>();
q.offer(1);
q.poll();
q.peek();
```

## Deque
```java
Deque<Integer> dq = new ArrayDeque<>();
dq.addFirst(1);
dq.addLast(2);
dq.pollFirst();
dq.pollLast();
```

## PriorityQueue
```java
PriorityQueue<Integer> pq = new PriorityQueue<>(); // 최소힙
pq.offer(3);
pq.offer(1);
pq.poll();
```

### 최대힙
```java
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
```

## 정렬 Comparator
```java
list.sort((a, b) -> a - b);
list.sort((a, b) -> b - a);
```

## 주의
- `HashMap`, `HashSet`은 순서 보장 안 함
- `ArrayDeque`는 스택/큐 둘 다 가능
- Comparator에서 `a - b`는 overflow 위험이 있어 `Integer.compare(a, b)`가 더 안전함
