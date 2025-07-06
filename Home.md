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

 배포 링크 : [Korean News Service MVP](https://merry-crepe-479d93.netlify.app/)

---

##  프로젝트 목표

### 개발 전략

빠른 MVP 구현 → 알파 테스팅 → 베타 테스팅 → 서비스 고도화

---

##  팀원별 역할 요약

| 역할                     | 이름     | 주요 담당 기능 |
|--------------------------|----------|----------------|
| Frontend + Backend - Setting | 우찬우   | 설정 페이지, 스케줄러 구현, 전체 UI/UX |
| Backend - Auth           | 문준원   | 소셜 로그인, 사용자 인증/인가, 설정 API 일부 |
| Backend - HotTopic       | 김원중   | 키워드 분석, 뉴스 검색 API, ElasticSearch 기반 집계 |
| Backend - Message        | 정다음   | 카카오 메시지 전송 API 및 발송 이력 관리 |
| Backend - Sub Feature    | 류성열   | 뉴스 필터링 및 정제 로직, 키워드 정책 구현 |
| PM (기획/정책/일정 총괄) | 류성열   | 서비스 기획, 키워드 정책 수립, 전체 일정 및 흐름 관리 |

##  핵심 참고 사항

- 사용자 설정은 최대 3개까지 등록 가능
- Hot Topic 키워드 5개 선정 - 각 topic 별 20개 기사 추출
..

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