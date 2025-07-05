# 🦁 멋쟁이 뉴스 배달부

**KakaoTalk으로 배달하는 나만의 맞춤형 최신 뉴스 추천 서비스**

---

## 🚀 Quick Links

- [📌 서비스 기획](https://github.com/moonjun1/kakak/wiki/Service-Planning) - 핵심 기능, 역할분담, ERD
- [🛠 개발 가이드](https://github.com/moonjun1/kakak/wiki/Development-Guide) - 코드 컨벤션, API 명세, 브랜치 전략
- [⚙️ 기술 스택 & 배포](https://github.com/moonjun1/kakak/wiki/Tech-Stack-Deployment) - 인프라 구성, Docker, CI/CD
- [🤝 협업 룰](https://github.com/moonjun1/kakak/wiki/Collaboration-Rules) - 팀 규칙, 일정 관리, 품질 기준

---

## 🎯 프로젝트 개요

유저의 관심 키워드와 설정한 시간에 맞춰 **맞춤형 뉴스를 KakaoTalk으로 배달**하고,  
국내 **Hot Topic Top 10** 키워드를 함께 제공하는 AI 기반 뉴스 추천 서비스입니다.

### ✅ 핵심 기능

- **📱 맞춤형 뉴스 배달**: 관심 키워드 기반 뉴스를 원하는 시간에 카카오톡으로 전송
- **🔥 Hot Topic Top 10**: 어제 가장 많이 언급된 키워드 및 관련 뉴스 제공
- **🤖 AI 요약**: Spring AI 기반 5문장 뉴스 요약 기능

---

## 👥 팀 구성

| 역할 | 담당자 | 주요 업무 |
|------|--------|-----------|
| **Frontend** | 우찬우 | React 구조 설계, 설정페이지 개발 |
| **Backend - Auth** | 문준원 | OAuth2 로그인, 사용자 인증 |
| **Backend - HotTopic** | 김원중 | 엘라스틱 기반 핫토픽 분석 및 키워드 API |
| **Backend - Message** | 정다음 | 카카오톡 전송 API, 배치 관리 |
| **Backend - Sub 요약** | 류성열 | 기사 수집, AI 요약 처리 |
| **Project Manager** | 류성열 | 전체 기획, 서비스 흐름 정리 |

---

## 🛠 주요 기술 스택

### Frontend
- React 18 + TypeScript

### Backend
- Spring Boot 3.x, Spring Security (OAuth2.0)
- Spring AI (요약), Spring Batch (수집)
- JPA + MyBatis

### Database & Search
- MySQL 8.0 (RDS)
- ElasticSearch 8.x + Nori Analyzer
- Redis 7.x (ElastiCache)

### Infrastructure
- AWS EC2 / RDS / ElasticSearch Service / ElastiCache
- Docker + GitHub Actions (CI/CD)

---

## 📋 프로토타입

**🌐 배포 링크**: [https://merry-crepe-479d93.netlify.app](https://merry-crepe-479d93.netlify.app)

---

#
