# 조지훈 | Java Backend Developer

Java와 Spring 기반의 백엔드 개발자로 성장하고 있습니다.

쌍용정보교육센터 Java Full-Stack 과정을 수료하며 웹 애플리케이션 개발 전반을 학습했고, 팀 프로젝트에서 백엔드 기능 설계·구현과 프론트엔드 API 연동을 경험했습니다.

## Tech Stack

**Backend**
- Java, Spring Boot, Spring MVC, Spring Security
- Spring Data JPA, MyBatis

**Frontend**
- JavaScript, React, HTML, CSS

**Database**
- MySQL, Oracle

**Tools & DevOps**
- Git, GitHub, Gradle, Vite, Docker, AWS

## Projects

### SIST TICKET — 공연 티켓 예매 플랫폼
공연 및 뮤지컬 티켓 예매를 주제로 한 팀 프로젝트

- **담당:** 주문·결제 백엔드 기능 및 관련 프론트엔드 페이지
- 주문 생성, 결제 상태 처리, 주문 만료 스케줄러 구현
- 좌석 선점 기능과 연동하고 holdToken 및 요청 좌석을 검증한 뒤 주문 진행
- 모의 결제 방식으로 결제 흐름 구현 (실제 PG사 연동 아님)

**Repositories**
- [Backend – SistTicket](https://github.com/jmirace9/SistTicket)
- [Frontend – sistticket-frontend](https://github.com/jmirace9/sistticket-frontend)

### 오늘의집 — 쇼핑몰 웹 애플리케이션
카테고리 기반 상품 탐색과 회원 기능을 구현한 팀 프로젝트

- **담당:** 카테고리 조회, 상품 목록·정렬, 회원 탈퇴 기능
- 대·중·소 카테고리 계층 조회 및 카테고리별 상품 목록 처리
- 회원 탈퇴 시 상태값 변경과 세션 무효화 처리
- 담당 기능의 Spring Legacy 전환 및 MyBatis Mapper 적용

**Repositories**
- [JSP/Servlet – ohouse](https://github.com/jmirace9/ohouse)
- [Spring Legacy – ohouseSpring](https://github.com/jmirace9/ohouseSpring)

### Convenience Store POS — 편의점 POS 데이터베이스
Oracle 기반 편의점 POS 데이터베이스를 구축한 팀 프로젝트

- **담당:** 환불 처리 및 영수증 출력 PL/SQL 프로시저, PK 생성 함수 구현
- 중복 환불 검증 후 결제·판매 상세 환불 내역 등록
- 환불 수량만큼 재고를 복구하고 재고 입고 이력 기록
- 구매·환불 상태에 따른 영수증 내역을 DBMS_OUTPUT으로 출력
- PK 생성을 위한 함수 4종 구현

**Repositories**
- [ConvenienceStore-POS-DB](https://github.com/jmirace9/ConvenienceStore-POS-DB)

## Contact

- GitHub: [@jmirace9](https://github.com/jmirace9)
