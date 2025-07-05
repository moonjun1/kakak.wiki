# 멋쟁이 뉴스 배달부 🦁📰

KakaoTalk으로 배달하는 나만의 맞춤형 최신 뉴스 배달 서비스

---

##  Quick Links

- [ 서비스 기획](https://github.com/moonjun1/kakak/wiki/Service%E2%80%90Planning.md) - 핵심 기능, 역할분담, ERD
- [ 개발 가이드](https://github.com/moonjun1/kakak/wiki/Development-Guide) - 코드 컨벤션, API 명세, 브랜치 전략
- [ 기술 스택 & 배포](https://github.com/moonjun1/kakak/wiki/Tech%E2%80%90Stack%E2%80%90Deployment.md) - 인프라 구성, Docker, CI/CD
- [ 협업 룰](https://github.com/moonjun1/kakak/wiki/Ground-Rule) - 팀 규칙, 일정 관리, 품질 기준
- [ 진행 로그](https://github.com/moonjun1/kakak/wiki/Progress-Log)
---

## 프로젝트 개요

유저의 관심 키워드와 설정한 시간에 맞춰 맞춤형 뉴스를 KakaoTalk으로 배달,  
국내 **Hot Topic Top 5** 을 제공하는 뉴스 추천 서비스입니다.

### 핵심 서비스

- 맞춤형 뉴스 배달 : 관심 키워드 기반 뉴스를 원하는 시간에 카카오톡으로 전송
- Hot Topic Top 5 : 어제 가장 많이 언급된 키워드와 관련 뉴스 제공
- AI 요약 : Spring AI를 활용한 뉴스 요약 서비스

---

##  주요 기술 스택

### Frontend
- React 18 + TypeScript

### Backend
- Spring Boot 3.x + Spring Security (OAuth2.0)
- Spring AI (뉴스 요약) + Spring Batch (데이터 수집)
- JPA + MyBatis (데이터 접근)

### Database & Search
- MySQL 8.0 (메인 DB) + ElasticSearch 8.x (검색 엔진)
- Redis 7.x (캐싱) + Nori Analyzer (한국어 형태소 분석)

### Infrastructure
- AWS (EC2, RDS, ElasticSearch Service, ElastiCache)
- Docker + GitHub Actions (CI/CD)

---

##  프로토타입

 배포 링크 : [[Korean News Service MVP](https://merry-crepe-479d93.netlify.app/)](https://merry-crepe-479d93.netlify.app/)

---

##  프로젝트 목표

### 개발 전략

빠른 MVP 구현 → 알파 테스팅 → 베타 테스팅 → 서비스 고도화

---

##  팀 구성

| 역할              | 담당자   | 주요 업무                                  | 세부 기능 |
|-------------------|----------|--------------------------------------------|-----------|
| Frontend Lead     | 우찬우   | React 전체 구조 설계, QA 테스트 전담        | - 사용자 설정 페이지<br>- Hot Topic 조회 페이지<br>- 마이페이지<br>- 전체 UI/UX 일관성 |
| Backend - Auth    | 문준원   | OAuth2 인증인가, 사용자 관리 API            | - 카카오 소셜 로그인<br>- JWT 토큰 관리<br>- 사용자 설정 CRUD<br>- 권한 관리 |
| Backend - HotTopic | 김원중  | 핫토픽 키워드 API, ElasticSearch 집계       | - ElasticSearch 클러스터 구성<br>- Nori 분석기 설정<br>- 키워드 집계 API<br>- 뉴스 검색 API |
| Backend - Message | 정다음   | 카카오 메시지 전송, 배치 작업               | - KakaoTalk API 연동<br>- Spring Batch 작업<br>- 뉴스 데이터 수집<br>- 스케줄러 관리 |
| Project Manager   | 류성열   | 기획, 세부 기능 흐름, 키워드 정책           | - 전체 기획 및 요구사항 정의<br>- 키워드 필터링 정책<br>- 사용자 경험 설계<br>- 프로젝트 일정 관리 |

---

##  서비스 플로우

```mermaid
graph LR
    A[카카오 로그인] --> B[키워드/시간 설정]
    B --> C[뉴스 데이터 수집]
    C --> D[ElasticSearch 검색]
    D --> E[맞춤형 뉴스 선별]
    E --> F[카카오톡 배달]

    C --> G[Hot Topic 분석]
    G --> H[Top 10 키워드 제공]
```
---
## 주요 링크

### 외부 API
- Kakao Developers: [[카카오 개발자 문서](https://developers.kakao.com/)](https://developers.kakao.com/)
---

## 최근 업데이트

- 2025.07.05 : 프로젝트 킥오프, Wiki 초기 구성 완료
  - 🔹 초기 프로젝트 생성 및 GitHub 업로드
  - 🔹 `application.properties` 프로필(dev/prod) 분리
  - 🔹 예외 처리 시스템 구축 (GlobalExceptionHandler 등)
  - 🔹 공통 응답 객체 클래스(Global Response) 구현
  - 🔹 DB 연결 임시 해제로 초기 버그 대응
  - 🔹 `.env` 파일 구현 (보안상 비공개, 공유 예정)
- 2025.07.03 : 팀 구성 및 역할 분담 회의 진행  
- 2025.07.01 : 프로젝트 기획 시작

---