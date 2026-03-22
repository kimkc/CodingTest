# Java Date/Time 치트시트

## LocalDate
```java
LocalDate date = LocalDate.now();
LocalDate target = LocalDate.of(2026, 3, 22);
```

## LocalDateTime
```java
LocalDateTime now = LocalDateTime.now();
```

## 더하기 / 빼기
```java
date.plusDays(7);
date.minusMonths(1);
```

## 요일
```java
date.getDayOfWeek();
```

## 비교
```java
date.isBefore(other);
date.isAfter(other);
date.isEqual(other);
```

## 포맷팅
```java
DateTimeFormatter fmt = DateTimeFormatter.ofPattern("yyyy-MM-dd");
String formatted = date.format(fmt);
```

## 기간 차이
```java
long days = ChronoUnit.DAYS.between(start, end);
```

## 주의
- 코테에서는 빈도는 낮지만 구현/시뮬레이션 문제에서 유용함
- `java.time` 패키지를 우선 사용하고 구형 `Date`/`Calendar`는 피하는 편이 좋음
