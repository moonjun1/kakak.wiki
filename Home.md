# 멋쟁이 뉴스 배달부 GitHub Wiki 작성 가이드

## 📁 Wiki 페이지 구조

### 1. Home (메인 페이지)
```markdown
# 멋쟁이 뉴스 배달부 🦁📰

KakaoTalk으로 배달하는 나만의 맞춤형 최신 뉴스 배달 서비스

## 🚀 Quick Links
- [서비스 기획](Service-Planning)
- [개발 가이드](Development-Guide)
- [API 문서](API-Documentation)
- [배포 가이드](Deployment-Guide)

## 🎯 프로젝트 개요
유저의 관심 키워드와 설정한 시간에 맞춰 맞춤형 뉴스를 KakaoTalk으로 배달하며,
국내 Hot Topic Top 10을 제공하는 뉴스 추천 서비스입니다.

## 🛠 기술 스택
- **Frontend**: React, TypeScript
- **Backend**: Spring Boot, Spring Security, Spring AI, Spring Batch
- **Database**: MySQL, ElasticSearch, Redis
- **Infrastructure**: AWS, Docker, GitHub Actions
```

### 2. Service-Planning (서비스 기획)
```markdown
# 🎯 서비스 기획

## 핵심 기능

### 메인 서비스 1: 맞춤형 뉴스 KakaoTalk 배달
- 카카오 소셜 로그인
- 관심 키워드 & 배달 시간 설정
- ElasticSearch 기반 뉴스 검색
- KakaoTalk API를 통한 뉴스 전송

### 메인 서비스 2: 어제의 Hot Topic Top 10
- Nori 형태소 분석기를 통한 키워드 집계
- ElasticSearch 집계 기능 활용
- Redis 캐싱을 통한 성능 최적화

### 서브 서비스: AI 요약 & 더보기
- Spring AI를 활용한 뉴스 요약
- 키워드별 상세 뉴스 조회
- 마이페이지 통합 관리

## 서비스 플로우
1. 카카오 로그인 → 2. 키워드/시간 설정 → 3. 뉴스 수집/분석 → 4. 맞춤형 배달

## 데이터 수집 전략
- **출처**: BigKinds 공공 데이터 API
- **수집 시간**: 자정 ~ 새벽 3시 (Spring Batch)
- **저장 정책**: 유저별 뉴스 5개 제한, 3-7일 데이터 보관
```

### 3. Development-Guide (개발 가이드)
```markdown
# 🔧 개발 가이드

## 팀 역할 분담

| 역할 | 담당자 | 주요 업무 |
|------|--------|-----------|
| Frontend | 우찬우 | React 전체 구조 설계, QA 테스트 |
| Backend - Auth | TBD | OAuth2 인증인가, 캘린더 API |
| Backend - HotTopic | TBD | 핫토픽 키워드 API 개발 |
| Backend - Message | TBD | 카카오 전송 서비스 API |
| Planning | 류성열 | 세부 기능 흐름, 키워드/요약 기준 |

## 브랜치 전략 (Git Flow)
```
master (배포 브랜치)
  ↑
develop (개발 통합 브랜치)
  ↑
feature/기능명 (개별 기능 개발)
```

## 코드 컨벤션

### Java/Spring
- **네이밍**: camelCase 사용
- **문서화**: JavaDocs 필수 작성
- **패키지 구조**:
  ```
  src/main/java/
  ├── global/          # 전역 설정, 예외처리
  ├── domain/          # 도메인별 분리
  │   ├── auth/
  │   ├── news/
  │   ├── user/
  │   └── hottopic/
  └── config/          # 설정 클래스
  ```

### JavaScript/React
- **네이밍**: camelCase (변수/함수), PascalCase (컴포넌트)
- **파일명**: kebab-case
- **컴포넌트 구조**: Hooks 기반 함수형 컴포넌트

## 환경 설정
- `application-local.yml`: 로컬 개발 환경
- `application-prod.yml`: 프로덕션 환경
```

### 4. ERD (Entity Relationship Diagram)
```markdown
# 🗄 ERD (Entity Relationship Diagram)

## 주요 테이블 구조

### User (사용자)
- id (PK)
- kakao_id (카카오 고유 ID)
- username
- email
- created_at
- updated_at
- is_active (서비스 활성화 여부)

### UserSettings (사용자 설정)
- id (PK)
- user_id (FK)
- keywords (관심 키워드 JSON)
- delivery_days (배달 요일)
- delivery_time (배달 시간)
- blacklist_words (제외 키워드)
- keyword_expiry (키워드 생존 시간)

### News (뉴스 데이터)
- id (PK)
- title
- content
- summary
- url
- published_at
- source (언론사)
- category
- keywords (추출된 키워드)

### UserNewsHistory (사용자 뉴스 히스토리)
- id (PK)
- user_id (FK)
- news_id (FK)
- sent_at (발송 시간)
- is_read (읽음 여부)

## ERD 다이어그램
```mermaid
erDiagram
    User ||--|| UserSettings : has
    User ||--o{ UserNewsHistory : receives
    News ||--o{ UserNewsHistory : contains
    
    User {
        bigint id PK
        string kakao_id
        string username
        string email
        datetime created_at
        datetime updated_at
        boolean is_active
    }
    
    UserSettings {
        bigint id PK
        bigint user_id FK
        json keywords
        string delivery_days
        time delivery_time
        json blacklist_words
        int keyword_expiry
    }
    
    News {
        bigint id PK
        string title
        text content
        text summary
        string url
        datetime published_at
        string source
        string category
        json keywords
    }
```

### 5. API-Documentation (API 문서)
```markdown
# 📡 API Documentation

## Authentication

### POST /auth/kakao/login
카카오 소셜 로그인

**Request:**
```json
{
  "code": "kakao_authorization_code"
}
```

**Response:**
```json
{
  "accessToken": "jwt_token",
  "user": {
    "id": 1,
    "username": "사용자명",
    "email": "user@example.com"
  }
}
```

## User Settings

### GET /api/users/settings
사용자 설정 조회

### PUT /api/users/settings
사용자 설정 업데이트

**Request:**
```json
{
  "keywords": ["경제", "IT", "스타트업"],
  "deliveryDays": ["MONDAY", "WEDNESDAY", "FRIDAY"],
  "deliveryTime": "09:00",
  "blacklistWords": ["연예", "사건사고"]
}
```

## News

### GET /api/news/hot-topics
어제의 Hot Topic Top 10 조회

**Response:**
```json
{
  "hotTopics": [
    {
      "keyword": "인공지능",
      "count": 156,
      "trend": "up"
    }
  ]
}
```

### GET /api/news/search?keyword={keyword}
키워드별 뉴스 검색

## KakaoTalk Message

### POST /api/kakao/send-news
뉴스 배달 (배치 작업용 내부 API)
```

### 6. Deployment-Guide (배포 가이드)
```markdown
# 🚀 배포 가이드

## AWS 인프라 구성

### EC2 구성
- **인스턴스 타입**: t3.medium (개발), t3.large (운영)
- **OS**: Amazon Linux 2
- **보안 그룹**: HTTP(80), HTTPS(443), SSH(22)

### Docker 컨테이너 구성
```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - mysql
      - redis
      - elasticsearch
  
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: news_delivery
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
  
  redis:
    image: redis:7-alpine
    
  elasticsearch:
    image: elasticsearch:8.11.0
    environment:
      - discovery.type=single-node
```

## CI/CD Pipeline (GitHub Actions)

### .github/workflows/deploy.yml
```yaml
name: Deploy to AWS

on:
  push:
    branches: [ master ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 17
        uses: actions/setup-java@v3
        with:
          java-version: '17'
      - name: Build with Gradle
        run: ./gradlew build
      - name: Deploy to EC2
        # AWS 배포 스크립트
```

## 환경 변수 설정
```bash
# application-prod.yml에서 사용할 환경 변수
export DB_HOST=your-rds-endpoint
export DB_PASSWORD=your-db-password
export KAKAO_CLIENT_ID=your-kakao-client-id
export KAKAO_CLIENT_SECRET=your-kakao-client-secret
export ELASTICSEARCH_HOST=your-es-endpoint
```

## 배치 작업 설정
- **실행 시간**: 매일 자정 ~ 새벽 3시
- **Cron 표현식**: `0 0 0 * * ?`
- **작업 순서**: 데이터 수집 → ElasticSearch 인덱싱 → 사용자별 뉴스 선별 → 카카오톡 발송
```

### 7. Ground-Rules (그라운드 룰)
```markdown
# 📋 그라운드 룰

## 협업 규칙

### 커뮤니케이션
- **일일 스크럼**: 매일 오전 10시 (15분)
- **주간 회의**: 매주 금요일 오후 3시 (1시간)
- **긴급 소통**: Slack 활용
- **문서 공유**: Notion + GitHub Wiki

### 개발 프로세스
1. **이슈 등록**: GitHub Issues에 작업 단위별 등록
2. **브랜치 생성**: `feature/이슈번호-기능명` 형태
3. **개발 완료**: Pull Request 생성
4. **코드 리뷰**: 최소 1명 이상 승인 필요
5. **배포**: master 브랜치 머지 후 자동 배포

### 코드 품질 관리
- **테스트 커버리지**: 최소 70% 유지
- **코드 리뷰**: 기능 구현과 코드 품질 모두 검토
- **문서화**: README, Wiki, JavaDocs 지속 업데이트

### 일정 관리
- **MVP 목표**: 2주 내 핵심 기능 구현
- **알파 테스팅**: 개발팀 내부 테스트 1주
- **베타 테스팅**: 외부 사용자 테스트 1주
- **정식 출시**: 피드백 반영 후 배포

## 위기 관리
- **이슈 발생 시**: 즉시 팀 공유 및 해결 방안 논의
- **일정 지연 시**: 우선순위 재조정 및 MVP 범위 축소 검토
- **기술적 문제**: 팀 내 기술 공유 세션 개최
```

## 📝 Wiki 작성 팁

### 1. 마크다운 활용
- 헤딩 구조 (`#`, `##`, `###`)로 계층 정리
- 표, 코드 블록, 체크리스트 적극 활용
- 이모지로 가독성 향상

### 2. 링크 연결
- Wiki 페이지 간 상호 링크 연결
- 외부 리소스 (Notion, Figma 등) 링크 포함
- GitHub Issues, Pull Requests 연결

### 3. 지속적 업데이트
- 개발 진행에 따라 실시간 업데이트
- 변경사항은 커밋 메시지에 Wiki 업데이트 내용 포함
- 팀원들이 쉽게 기여할 수 있도록 템플릿 제공

### 4. 시각적 요소
- Mermaid 다이어그램 활용 (ERD, 플로우차트)
- 스크린샷, 아키텍처 다이어그램 포함
- 표와 배지를 활용한 정보 정리

이렇게 구성하면 체계적이고 유지보수하기 쉬운 GitHub Wiki를 만들 수 있습니다! 🚀