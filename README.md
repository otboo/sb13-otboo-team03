# 옷장을 부탁해 (OTBOO)


[팀 협업 문서 (Notion)](https://app.notion.com/p/Home-6a473b9ff1d58232bf5001d6dee45e12)

[![Codecov](https://codecov.io/gh/otboo/sb13-otboo-team03/graph/badge.svg?token=VWKJJ5DL3P)](https://codecov.io/gh/otboo/sb13-otboo-team03)

## 프로젝트 링크

| 항목 | 링크                                                    |
| --- |-------------------------------------------------------|
| Swagger | [Swagger UI](https://d1urpq66rj5swu.cloudfront.net/swagger-ui/index.html) |
| 배포 주소 | [otboo 배포 주소](https://d1urpq66rj5swu.cloudfront.net/) |
| 발표 자료 | [OTBOO 발표 자료 (PDF)](https://drive.google.com/drive/folders/14o30h-g72DOiXJpoQrLZ9K7wTXkSqaYy)  |

## 팀원 구성

| 이름 | 담당                          |
| --- |-----------------------------|
| 강다연 | 의상, 의상 속성, 자료·문서 정리         |
| 김도형 | 피드, 팔로우                     |
| 김정현 | 알림, DM, SSE, WebSocket, 이벤트 |
| 박민재 | 사용자, 관리자, 인증, 로컬 분산 환경      |
| 이소정 | 프로필, 날씨                     |
| 이예은 | 의상 추천, ci/cd, 배포, 자료·문서 정리  |

## 프로젝트 소개

**옷장을 부탁해**는 내 옷장에 등록한 의상으로 현재 위치의 날씨와 개인의 온도 민감도에 맞는 코디를 추천하는 서비스입니다. 지원하는 쇼핑몰의 구매 링크에서 상품 정보를 가져와 옷을 등록할 수 있고, 완성한 코디를 OOTD 피드에 공유하거나 다른 사용자와 DM을 주고받을 수 있습니다.

**프로젝트 기간** 2026.10.20 ~ 2026.11.30

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Backend | Spring Boot, Spring Security, Spring Data JPA, QueryDSL, Spring Batch, Spring WebSocket |
| Authentication | JWT, OAuth2 (Google, Kakao) |
| Database & Cache | PostgreSQL, Redis, Flyway |
| Messaging & Real-time | Apache Kafka, Redis Pub/Sub, SSE, WebSocket (STOMP) |
| Recommendation | Groq, Ollama, pgvector |
| Infrastructure | AWS ECS, ECR, S3, CloudFront, ALB, Docker, Docker Compose, Nginx |
| CI/CD | GitHub Actions |
| API | Swagger |
| Test | JUnit 5, Mockito, AssertJ, Testcontainers, JaCoCo, Codecov |
| Collaboration | GitHub, Notion, Discord |

## 시스템 아키텍처

<img width="3072" height="1648" alt="image" src="https://github.com/user-attachments/assets/d16069ea-6dba-4015-b90c-05ea910f9810" />


## ERD

<img width="2480" height="1572" alt="image" src="https://github.com/user-attachments/assets/889d1b3a-b874-4a29-93a5-965aa03931c6" />


## 로컬 분산 환경 실행

1. Docker와 Docker Compose를 준비합니다.
2. [`.env.example`](.env.example)을 참고해 프로젝트 루트에 `.env`를 만들고 JWT, 관리자 계정, OAuth 및 사용할 외부 서비스의 설정을 채웁니다. 기본 의상 추천을 사용하려면 `RECOMMENDATION_LLM_ENABLED=false`로 설정합니다.
3. 아래 명령으로 Nginx, Spring Boot 인스턴스 2개, PostgreSQL, Redis를 실행합니다.

```bash
docker compose up -d --build nginx
docker compose ps
```

브라우저에서 [http://localhost:3000](http://localhost:3000)에 접속합니다. 알림 이벤트를 확인하려면 별도 Kafka 브로커 연결을 설정합니다. LLM 추천을 실행하려면 [LLM·RAG 설정 가이드](docs/recommendation-rag.md)를 참고합니다.

실행을 종료하려면 `docker compose down`을 실행합니다. 테스트는 Java 17을 설치하고 Docker를 실행한 상태에서 `./gradlew test`로 실행할 수 있습니다.

## 개발 문서

- [구매 링크 의상 정보 추출](docs/clothes-extraction.md)
- [의상 이미지·피드 연동 검증 및 S3 정리 실패 재처리](docs/clothes-image-verification.md)
- [기본 의상 추천 알고리즘](docs/recommendation-design.md)
- [LLM·RAG 의상 추천](docs/recommendation-rag.md)
- [추천 다양성과 RAG 검증 결과](docs/recommendation-quality-evaluation.md)
- [Redis 공통 캐시 사용 가이드](docs/redis-cache-guide.md)
