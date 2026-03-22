# Coding Test Study Log

Java 기반 코딩테스트 학습 저장소 템플릿이다.  
목표는 단순 정답 저장이 아니라, **문제 해결 패턴 축적**, **실수 유형 관리**, **재풀이 관리**, **Java 치트시트 축적**까지 한 흐름으로 만드는 것이다.

## 저장소 목표
- 매일 1문제 이상 풀이 및 기록
- Java 문법/라이브러리 숙련도 향상
- 유형별 반복 학습
- 실수 패턴 누적 관리
- 재풀이를 통한 실전 대응력 강화

## 권장 폴더 구조
```text
coding-test/
├─ README.md
├─ GUIDE.md
├─ problems/
│  ├─ templates/
│  │  ├─ problem-template.md
│  │  └─ MainTemplate.java
│  ├─ baekjoon/
│  │  ├─ silver/
│  │  └─ gold/
│  ├─ programmers/
│  └─ leetcode/
├─ cheatsheets/
│  ├─ java-string.md
│  ├─ java-array.md
│  ├─ java-collections.md
│  ├─ java-date-time.md
│  ├─ java-io-fastinput.md
│  └─ java-patterns.md
└─ reviews/
   ├─ weak-points.md
   ├─ mistake-patterns.md
   └─ reattempt-schedule.md
```

## 사용 원칙
1. 문제마다 `.java` 파일과 `.md` 파일을 함께 둔다.
2. `.java` 파일은 제출 가능한 깔끔한 코드 중심으로 유지한다.
3. `.md` 파일에는 사고 과정, 회고, 복잡도, 재풀이 여부를 기록한다.
4. 틀린 문제와 헷갈린 문제는 반드시 `reviews/`에도 누적한다.
5. 새로 배운 Java 문법/패턴은 `cheatsheets/`에 축적한다.

## 문제 파일 예시
```text
problems/baekjoon/silver/
├─ bj_1920_수찾기.java
└─ bj_1920_수찾기.md
```

## 추천 메타 정보
문제별 md 파일 상단에 아래 정보를 유지하면 검색성과 복습 효율이 좋아진다.
- 사이트
- 문제 번호 / 문제명
- 난이도
- 분류 태그
- 풀이 날짜
- 재풀이 필요 여부
- 재풀이 예정일
- 최종 상태(완전 이해 / 부분 이해 / 재풀이 필요)

## 운영 루틴 예시
- 평일: 1문제 풀이 + 회고 작성
- 주말: 주중 실패 문제 재풀이
- 매주 1회: `mistake-patterns.md`와 `weak-points.md` 갱신
- 매주 1회: 새로 배운 API/패턴을 cheatsheet에 반영

## 추천 커밋 메시지 예시
- `solve: bj 1920 수찾기`
- `review: programmers hash 의상 재풀이`
- `docs: add string cheatsheet`
- `refactor: bfs template cleanup`

## 핵심 원칙
이 저장소는 “많이 푼 흔적”보다 **다시 틀리지 않기 위한 구조**에 가깝다.  
즉, 정답 수집보다 **실수와 약점의 구조화**가 더 중요하다.
