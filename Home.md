<html>
<body>
<!--StartFragment--><h1>멋쟁이 뉴스 배달부 🦁📰</h1>
<p><strong>KakaoTalk으로 배달하는 나만의 맞춤형 최신 뉴스 배달 서비스</strong></p>
<hr>
<h2>🚀 Quick Links</h2>
<ul>
<li><strong><a href="">서비스 기획</a></strong> - 핵심 기능, 역할분담, ERD</li>
<li><strong><a href="">개발 가이드</a></strong> - 코드 컨벤션, API 명세, 브랜치 전략</li>
<li><strong><a href="">기술 스택 &amp; 배포</a></strong> - 인프라 구성, Docker, CI/CD</li>
<li><strong><a href="">협업 룰</a></strong> - 팀 규칙, 일정 관리, 품질 기준</li>
</ul>
<hr>
<h2>🎯 프로젝트 개요</h2>
<p>유저의 관심 키워드와 설정한 시간에 맞춰 <strong>맞춤형 뉴스를 KakaoTalk으로 배달</strong>하며, 국내 <strong>Hot Topic Top 10</strong>을 제공하는 뉴스 추천 서비스입니다.</p>
<h3>핵심 서비스</h3>
<ul>
<li><strong>📱 맞춤형 뉴스 배달</strong>: 관심 키워드 기반 뉴스를 원하는 시간에 카카오톡으로 전송</li>
<li><strong>🔥 Hot Topic Top 10</strong>: 어제 가장 많이 언급된 키워드와 관련 뉴스 제공</li>
<li><strong>🤖 AI 요약</strong>: Spring AI를 활용한 뉴스 요약 서비스</li>
</ul>
<hr>
<h2>🛠 주요 기술 스택</h2>
<h3>Frontend</h3>
<ul>
<li><strong>React 18</strong> + <strong>TypeScript</strong></li>
</ul>
<h3>Backend</h3>
<ul>
<li><strong>Spring Boot 3.x</strong> + <strong>Spring Security</strong> (OAuth2.0)</li>
<li><strong>Spring AI</strong> (뉴스 요약) + <strong>Spring Batch</strong> (데이터 수집)</li>
<li><strong>JPA + MyBatis</strong> (데이터 접근)</li>
</ul>
<h3>Database &amp; Search</h3>
<ul>
<li><strong>MySQL 8.0</strong> (메인 DB) + <strong>ElasticSearch 8.x</strong> (검색 엔진)</li>
<li><strong>Redis 7.x</strong> (캐싱) + <strong>Nori Analyzer</strong> (한국어 형태소 분석)</li>
</ul>
<h3>Infrastructure</h3>
<ul>
<li><strong>AWS</strong> (EC2, RDS, ElasticSearch Service, ElastiCache)</li>
<li><strong>Docker</strong> + <strong>GitHub Actions</strong> (CI/CD)</li>
</ul>
<hr>
<h2>📋 프로토타입</h2>
<p><strong>🌐 배포 링크</strong>: <a href="https://merry-crepe-479d93.netlify.app/">Korean News Service MVP</a></p>
<hr>
<h2>🎯 프로젝트 목표</h2>
<h3>개발 전략</h3>
<p><strong>빠른 MVP 구현</strong> → <strong>알파 테스팅</strong> → <strong>베타 테스팅</strong> → <strong>서비스 고도화</strong></p>
<hr>
<h2>👥 팀 구성</h2>

역할 | 담당자 | 주요 업무
-- | -- | --
Frontend Lead | 우찬우 | React 전체 구조 설계, QA 테스트 전담
Backend - Auth | 문준원 | OAuth2 인증인가, 사용자 관리 API
Backend - HotTopic | 김원중 | 핫토픽 키워드 API, ElasticSearch 집계
Backend - Message | 정다음 | 카카오 메시지 전송, 배치 작업
Project Manager | 류성열 | 기획, 세부 기능 흐름, 키워드 정책


<hr>
<h2>📊 서비스 플로우</h2>
<pre><code class="language-mermaid">graph LR
    A[카카오 로그인] --&gt; B[키워드/시간 설정]
    B --&gt; C[뉴스 데이터 수집]
    C --&gt; D[ElasticSearch 검색]
    D --&gt; E[맞춤형 뉴스 선별]
    E --&gt; F[카카오톡 배달]
    
    C --&gt; G[Hot Topic 분석]
    G --&gt; H[Top 10 키워드 제공]
</code></pre>
<hr>
<h2>🔗 주요 링크</h2>
<h3>외부 API</h3>
<ul>
<li><strong>Kakao Developers</strong>: <a href="https://developers.kakao.com/">카카오 개발자 문서</a></li>
</ul>
<hr>
<h2>📈 최근 업데이트</h2>
<ul>
<li><strong>2025.07.05</strong>: 프로젝트 킥오프, Wiki 초기 구성 완료</li>
<li><strong>2025.07.03</strong>: 팀 구성 및 역할 분담 회의 진행</li>
<li><strong>2025.07.01</strong>: 프로젝트 기획 시작</li>
</ul>
<hr>
<p><em>이 프로젝트는 지속적으로 발전하고 있습니다. 변경사항이나 제안사항이 있으시면 언제든 팀에 공유해 주세요! 🚀</em></p><!--EndFragment-->
<hr>
  <h2>🔧 개발 가이드</h2>

  <h3>1. 팀 역할 분담</h3>
  <table border="1" cellspacing="0" cellpadding="8">
    <thead>
      <tr>
        <th>역할</th>
        <th>담당자</th>
        <th>주요 업무</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Planning</td>
        <td>류성열</td>
        <td>세부 기능 흐름, 키워드/요약 기준, Sub 요약 기능 포함</td>
      </tr>
      <tr>
        <td>Backend - Auth</td>
        <td>문준원</td>
        <td>OAuth2 인증/인가, JWT, 캘린더 API</td>
      </tr>
      <tr>
        <td>Backend - HotTopic</td>
        <td>김원중</td>
        <td>핫토픽 키워드 API 개발</td>
      </tr>
      <tr>
        <td>Backend - Message</td>
        <td>정다음</td>
        <td>카카오 전송 서비스 API</td>
      </tr>
      <tr>
        <td>Backend - MyPage</td>
        <td>우찬우</td>
        <td>설정 페이지 API (저장/수정), 스케줄러 포함</td>
      </tr>
      <tr>
        <td>Frontend</td>
        <td>우찬우</td>
        <td>React 전체 구조 설계</td>
      </tr>
    </tbody>
  </table>

  <h3>2. 브랜치 전략 (Git Flow)</h3>
  <p>
    <strong>master</strong> (배포 브랜치) ↑ <strong>develop</strong> (개발 통합 브랜치) ↑ <strong>feature/기능명</strong> (개별 기능 개발 브랜치)
  </p>

  <h3>3. 코드 컨벤션</h3>

  <h3>Java / Spring</h3>
  <ul>
    <li><strong>네이밍:</strong> camelCase 사용</li>
    <li><strong>문서화:</strong> JavaDocs 필수 작성</li>
    <li><strong>패키지 구조:</strong>
      <pre>
src/main/java/
├── global/         # 전역 설정, 예외처리
├── domain/         # 도메인별 분리
│   ├── auth/
│   ├── news/
│   ├── user/
│   └── hottopic/
└── config/         # 설정 클래스
      </pre>
    </li>
  </ul>

  <h3>4. 환경 설정</h3>
  <ul>
    <li><code>application-dev.yml</code>: 로컬 개발 환경</li>
    <li><code>application-prod.yml</code>: 프로덕션 환경</li>
  </ul>
</body>
</html># 멋쟁이 뉴스 배달부 🦁📰

**KakaoTalk으로 배달하는 나만의 맞춤형 최신 뉴스 배달 서비스**

---

## 🚀 Quick Links

- **[[서비스 기획](https://github.com/moonjun1/kakak/wiki/Home/_edit)](Service-Planning)** - 핵심 기능, 역할분담, ERD
- **[[개발 가이드](https://github.com/moonjun1/kakak/wiki/Home/_edit)](Development-Guide)** - 코드 컨벤션, API 명세, 브랜치 전략  
- **[[기술 스택 & 배포](https://github.com/moonjun1/kakak/wiki/Home/_edit)](Tech-Stack-Deployment)** - 인프라 구성, Docker, CI/CD
- **[[협업 룰](https://github.com/moonjun1/kakak/wiki/Home/_edit)](Collaboration-Rules)** - 팀 규칙, 일정 관리, 품질 기준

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
- **React 18** + **TypeScript**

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

## 📈 최근 업데이트

- **2025.07.05**: 프로젝트 킥오프, Wiki 초기 구성 완료
- **2025.07.03**: 팀 구성 및 역할 분담 회의 진행  
- **2025.07.01**: 프로젝트 기획 시작

---

