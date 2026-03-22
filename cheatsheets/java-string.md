# Java String 치트시트

## 자주 쓰는 메서드

### 길이
```java
s.length();
```

### 문자 접근
```java
s.charAt(i);
```

### 부분 문자열
```java
s.substring(start);
s.substring(start, end); // end 미포함
```

### 포함 여부 / 위치
```java
s.contains("ab");
s.indexOf("ab");
s.lastIndexOf("ab");
```

### 분리
```java
String[] arr = s.split(" ");
```

### 치환
```java
s.replace("a", "b");
s.replaceAll("[0-9]", "");
```

### 대소문자
```java
s.toLowerCase();
s.toUpperCase();
```

### 문자열 비교
```java
s1.equals(s2);
s1.equalsIgnoreCase(s2);
```

## 자주 쓰는 패턴

### 문자열 뒤집기
```java
String reversed = new StringBuilder(s).reverse().toString();
```

### 문자 배열 변환
```java
char[] chars = s.toCharArray();
```

### 숫자 변환
```java
int n = Integer.parseInt(s);
long x = Long.parseLong(s);
String v = String.valueOf(n);
```

## 주의
- 문자열 비교에 `==` 사용하지 말기
- `substring(start, end)`의 `end`는 포함되지 않음
- `split()`은 정규식 기반임

## 코테 자주 쓰는 상황
- 회문 판별
- 문자열 압축
- 파싱
- 문자 빈도 계산 전 전처리
