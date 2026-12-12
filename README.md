# alpacaV2

초기 JSP 게시판 프로젝트를 Servlet 기반 MVC 구조로 개선한 후속 개발 프로젝트입니다.

## 개발 배경

첫 프로젝트 [alpaca](https://github.com/testkkj/alpaca)는 기능 동작을 우선한 Model 1 방식의 습작이었습니다.
화면과 요청 처리 코드가 JSP에 함께 있어 읽기 어렵고 개선할 부분이 많았습니다.

MVC를 공부한 뒤 화면에 있던 처리 코드를 Servlet으로 옮기고, 데이터 접근과 화면 표시를 구분하는 것을 목표로 개발했습니다.
완전한 MVC 구조나 운영 서비스 수준의 구현을 달성한 것은 아닙니다.

## 주요 구현 범위

| 기능 | 소스에서 확인한 범위 |
|---|---|
| 회원 | 가입, 로그인, 로그아웃, 정보 수정, 탈퇴 |
| 세션 | 로그인 상태 관리 관련 처리 |
| 게시판 | 목록, 상세 보기, 작성, 수정, 삭제, 조회수, 페이징 |
| 댓글 | 작성, 수정, 삭제, 답글 |
| 오류 화면 | 일부 회원·게시판·댓글 요청 실패 시 안내 |

기존 개발 과정에서는 SQL 조건에 의존하지 않는 JSP 페이징을 시도하고,
한글 저장 문제, 게시글 번호 음수 표시, 존재하지 않는 페이지 이동 문제를 수정한 기록이 있습니다.
이 내용은 당시 README의 기록이며 이번에 동작을 재검증한 결과는 아닙니다.

## 기술 구조

```text
브라우저 요청
    → Servlet 컨트롤러
    → Java DAO / VO → JDBC → 데이터베이스
    → JSP 화면
```

| 경로 | 역할 |
|---|---|
| [alpacav2/WebContent/](alpacav2/WebContent/) | JSP 화면 및 오류 화면 |
| [boardControl/](alpacav2/src/com/alpaca/boardControl/) | 게시판 Servlet |
| [commentControl/](alpacav2/src/com/alpaca/commentControl/) | 댓글 Servlet |
| [memberControl/](alpacav2/src/com/alpaca/memberControl/) | 회원 Servlet |
| [board/](alpacav2/src/com/alpaca/board/) | 게시판 DAO 및 VO |
| [comment/](alpacav2/src/com/alpaca/comment/) | 댓글 DAO 및 VO |
| [member/](alpacav2/src/com/alpaca/member/) | 회원 DAO 및 VO |
| [DatabaseConnection.java](alpacav2/src/com/alpaca/database/DatabaseConnection.java) | DB 연결 및 자원 해제 |
| [database.sql](alpacav2/WebContent/database.sql) | member, board, comment 테이블 정의 |
| [backup/](backup/) | 기존 백업 자료 |

Eclipse 웹 프로젝트 형식이며 Java, Servlet, JSP, JDBC를 사용합니다.
초기 버전과 달리 회원·게시판·댓글 요청별 Servlet 클래스가 존재합니다.
별도의 서비스 계층이나 완전한 화면·로직 분리가 달성되었다고 보지는 않습니다.

## 개발 및 배포 기록

당시 기능 구현을 점검하기 위해 GCP 배포를 시도했으나 데이터베이스 설정 관련 문제를 해결하지 못했습니다.
그 결과 alpacaV2 개발을 중단했습니다.
기존 README에는 Spring Boot 실습 이후 재개발 및 SQL 중심의 차기 버전을 검토한 기록이 있습니다.
이 계획을 구현 완료로 표현하지 않습니다.

## 실행 환경과 한계

호환되는 Java·Servlet/JSP 컨테이너와 데이터베이스 환경이 필요합니다.
정확한 실행 버전과 재현 절차는 확인되지 않았습니다.
2026-12-12 문서 정리에서는 정적 구조를 확인했으며 빌드, DB 연결, 웹 실행은 수행하지 않았습니다.
`memberControl/Test.java`는 Servlet이며 자동화 테스트 통과 근거가 아닙니다.
인증, 비밀번호 처리, 입력 검증 및 배포 보안은 별도 검토가 필요합니다.
보관된 ZIP의 내부 자료는 이번 정적 분석 범위에 포함하지 않았습니다.
운영 서비스 배포는 권장하지 않습니다.

## 개발 과정

| 프로젝트 | 개발 내용 |
|---|---|
| [alpaca](https://github.com/testkkj/alpaca) | JSP 중심의 초기 Model 1 구현 |
| **alpacaV2 (현재)** | Servlet 기반 MVC 구조 개선 시도 |
| [alpacaV2.1](https://github.com/testkkj/alpacaV2.1) | Spring Boot 기반 후속 실험 |

## 라이선스

기존 [GPL-3.0 라이선스 문서](LICENSE)를 유지합니다.
