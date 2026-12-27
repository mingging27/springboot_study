# 🌱 Spring Boot 5일 집중 스터디

Spring Boot로 게시판(CRUD)과 댓글 REST API를 구현하며 백엔드 기초를 학습한 기록이다. 교재 실습과 장별 연습문제를 매일 커밋하고, 학습 내용을 블로그에 정리하였다.

| 항목 | 내용 |
| :-- | :-- |
| **기간** | 2025.08.28 ~ 2025.09.01 (5일) |
| **기술** | Java 17, Spring Boot, Spring Data JPA, H2, Mustache, Gradle |
| **결과물** | 게시판 CRUD, 회원·커피 연습문제, 댓글 REST API 및 뷰 |

## 📅 일차별 학습 내용

| 일차 | 주제 | 실습 |
| :-- | :-- | :-- |
| 1일차 | 웹 서비스 동작 원리, MVC 패턴, 뷰 레이아웃 | Mustache 템플릿, 헤더·푸터 레이아웃 |
| 2일차 | 폼 데이터 처리, 데이터 조회 | DTO·Entity, JPA Repository 기반 게시글 생성·조회 (5장) |
| 3일차 | 링크 및 리다이렉트, 수정·삭제, REST API | 게시글 수정·삭제, `@RestController` 게시판 API (6~11장) |
| 4일차 | 서비스 계층 및 트랜잭션, 테스트 코드 | `@Service`·`@Transactional`, `ArticleServiceTest`·`CommentRepositoryTest` (11~13장) |
| 5일차 | 댓글 엔티티·REST API 설계, 댓글 뷰 | `Comment` 엔티티, 댓글 CRUD API, JavaScript `fetch` 기반 댓글 화면 (14~19장) |

## 📁 폴더 구조

```
src/main/java/com/example/firstproject
├── api/          # ArticleApi, CommentApi, CoffeeApi 등 REST 컨트롤러
├── controller/   # Article, Member 뷰 컨트롤러
├── dto/ entity/ repository/ service/
src/main/resources/templates   # Mustache 뷰 (articles, layouts, 연습문제)
```
