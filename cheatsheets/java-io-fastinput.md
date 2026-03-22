# Java 빠른 입력/출력 치트시트

## BufferedReader + StringTokenizer
```java
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
StringTokenizer st = new StringTokenizer(br.readLine());
int n = Integer.parseInt(st.nextToken());
```

## 여러 줄 입력 처리 템플릿
```java
static BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
static StringTokenizer st;

static int nextInt() throws IOException {
    while (st == null || !st.hasMoreTokens()) {
        st = new StringTokenizer(br.readLine());
    }
    return Integer.parseInt(st.nextToken());
}
```

## 출력 최적화
```java
StringBuilder sb = new StringBuilder();
sb.append(answer).append('\n');
System.out.print(sb);
```

## 주의
- `Scanner`는 편하지만 느릴 수 있음
- 출력이 많을 때는 `StringBuilder`를 적극 사용
- 입력 형식이 복잡하면 helper method를 두는 것이 좋음
