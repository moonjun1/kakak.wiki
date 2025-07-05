
</html># 멋쟁이 뉴스 배달부 🦁📰

**KakaoTalk으로 배달하는 나만의 맞춤형 최신 뉴스 배달 서비스**

---

## 🚀 Quick Links
- **[[서비스 기획](https://github.com/moonjun1/kakak/wiki/_new)](Service-Planning)** - 핵심 기능, 역할분담, ERD
- **[[개발 가이드](https://github.com/moonjun1/kakak/wiki/_new)](Development-Guide)** - 코드 컨벤션, API 명세, 브랜치 전략  
- **[[기술 스택 & 배포](https://github.com/moonjun1/kakak/wiki/_new)](Tech-Stack-Deployment)** - 인프라 구성, Docker, CI/CD
- **[[협업 룰](https://github.com/moonjun1/kakak/wiki/_new)](Collaboration-Rules)** - 팀 규칙, 일정 관리, 품질 기준

---

## 🎯 프로젝트 개요

유저의 관심 키워드와 설정한 시간에 맞춰 **맞춤형 뉴스를 KakaoTalk으로 배달**하며, 국내 **Hot Topic Top 10**을 제공하는 뉴스 추천 서비스입니다.

### 핵심 서비스
- **📱 맞춤형 뉴스 배달**: 관심 키워드 기반 뉴스를 원하는 시간에 카카오톡으로 전송
- **🔥 Hot Topic Top 10**: 어제 가장 많이 언급된 키워드와 관련 뉴스 제공
- **🤖 AI 요약**: Spring AI를 활용한 뉴스 요약 서비스

---

## 🛠 주요 기술 스택

### Frontend
- **React ** 

### Backend  
- **Spring Boot 3.x** + **Spring Security** (OAuth2.0)
- **Spring AI** (뉴스 요약) + **Spring Batch** (데이터 수집)
- **JPA + MyBatis** (데이터 접근)

### Database & Search
- **MySQL 8.0** (메인 DB) + **ElasticSearch 8.x** (검색 엔진)
- **Redis 7.x** (캐싱) + **Nori Analyzer** (한국어 형태소 분석)

### Infrastructure
- **AWS** (EC2, RDS, ElasticSearch Service, ElastiCache)
- **Docker** + **GitHub Actions** (CI/CD)

---

## 📋 프로토타입

**🌐 배포 링크**: [[Korean News Service MVP](https://merry-crepe-479d93.netlify.app/)](https://merry-crepe-479d93.netlify.app/)

---

## 🎯 프로젝트 목표

### 개발 전략
**빠른 MVP 구현** → **알파 테스팅** → **베타 테스팅** → **서비스 고도화**

---

## 👥 팀 구성

| 역할 | 담당자 | 주요 업무 |
|------|--------|-----------|
| **Frontend Lead** | 우찬우 | React 전체 구조 설계, QA 테스트 전담 |
| **Backend - Auth** | 문준원 | OAuth2 인증인가, 사용자 관리 API |
| **Backend - HotTopic** | 김원중 | 핫토픽 키워드 API, ElasticSearch 집계 |  
| **Backend - Message** | 정다음 | 카카오 메시지 전송, 배치 작업 |
| **Project Manager** | 류성열 | 기획, 세부 기능 흐름, 키워드 정책 |

---

## 📊 서비스 플로우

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

## 🔗 주요 링크

### 외부 API

- **Kakao Developers**: [[카카오 개발자 문서](https://developers.kakao.com/)](https://developers.kakao.com/)

---

---

## 📈 최근 업데이트

- **2025.07.05**: 프로젝트 킥오프, Wiki 초기 구성 완료
- **2025.07.03**: 팀 구성 및 역할 분담 회의 진행  
- **2025.07.01**: 프로젝트 기획 시작

---

