# 🌱 Spring Boot 5일 집중 스터디

Spring Boot로 게시판(CRUD)과 댓글 REST API를 만들며 백엔드 기본기를 익힌 기록이에요. 교재 개념 실습과 장별 연습문제를 매일 커밋했고, 공부한 내용은 블로그에 정리했어요.

| 항목 | 내용 |
| :-- | :-- |
| **기간** | 2025.08.28 ~ 2025.09.01 (5일) |
| **기술** | Java 17, Spring Boot, Spring Data JPA, H2, Mustache, Gradle |
| **결과물** | 게시판 CRUD, 회원·커피 연습문제, 댓글 REST API와 뷰 |

## 📅 일차별 학습 내용

| 일차 | 주제 | 실습 |
| :-- | :-- | :-- |
| 1일차 | 웹 서비스 동작 원리, MVC 패턴, 뷰 레이아웃 | Mustache 템플릿, 헤더·푸터 레이아웃 |
| 2일차 | 폼 데이터 처리, 데이터 조회 | DTO·Entity, JPA Repository로 게시글 생성·조회 (5장) |
| 3일차 | 링크와 리다이렉트, 수정·삭제, REST API | 게시글 수정·삭제, `@RestController` 게시판 API (6~11장) |
| 4일차 | 서비스 계층과 트랜잭션, 테스트 코드 | `@Service`·`@Transactional`, `ArticleServiceTest`·`CommentRepositoryTest` (11~13장) |
| 5일차 | 댓글 엔티티·REST API 설계, 댓글 뷰 | `Comment` 엔티티, 댓글 CRUD API, 자바스크립트 `fetch`로 댓글 화면 (14~19장) |

## 📁 구조

```
src/main/java/com/example/firstproject
├── api/          # ArticleApi, CommentApi, CoffeeApi 등 REST 컨트롤러
├── controller/   # Article, Member 뷰 컨트롤러
├── dto/ entity/ repository/ service/
src/main/resources/templates   # Mustache 뷰 (articles, layouts, 연습문제)
```

## 📝 블로그 정리

1일차 웹 서비스 동작 원리 ~ 뷰 레이아웃 · 2일차 폼 데이터 처리 ~ 데이터 조회 · 3일차 링크와 리다이렉트 ~ REST API · 4일차 서비스와 트랜잭션 ~ 테스트 코드 · 5일차 댓글 API 설계 ~ 댓글 뷰 페이지
