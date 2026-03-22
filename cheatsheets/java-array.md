# Java Array 치트시트

## 기본
```java
int[] arr = new int[n];
int[][] board = new int[n][m];
```

## 정렬
```java
Arrays.sort(arr);
Arrays.sort(arr, 0, n);
```

### 내림차순 정렬(Integer 배열)
```java
Integer[] arr = {3, 1, 2};
Arrays.sort(arr, Collections.reverseOrder());
```

## 초기화
```java
Arrays.fill(arr, -1);
```

## 복사
```java
int[] copy = Arrays.copyOf(arr, arr.length);
int[] partial = Arrays.copyOfRange(arr, 0, 3);
```

## 출력
```java
System.out.println(Arrays.toString(arr));
System.out.println(Arrays.deepToString(board));
```

## 자주 쓰는 패턴

### 누적합
```java
int[] prefix = new int[n + 1];
for (int i = 0; i < n; i++) {
    prefix[i + 1] = prefix[i] + arr[i];
}
```

### 최대/최소
```java
int max = Arrays.stream(arr).max().getAsInt();
int min = Arrays.stream(arr).min().getAsInt();
```

## 주의
- primitive 배열은 `Collections.reverseOrder()` 사용 불가
- 2차원 배열 출력은 `deepToString()` 사용
- 범위 복사 시 끝 인덱스는 미포함
