# 🌿 브랜치 전략

## 브랜치 구조

### 메인 브랜치
* **`main`** - 프로덕션 배포 브랜치
 * 항상 배포 가능한 상태 유지
 * 릴리즈된 코드만 병합
 * 직접 커밋 금지

* **`dev`** - 개발 통합 브랜치
 * 개발 중인 기능들이 통합되는 브랜치
 * feature 브랜치들이 병합되는 곳
 * 개발 서버 배포용

### 보조 브랜치
* **`feature/*`** - 기능 개발 브랜치
 * 새로운 기능 개발 시 생성
 * dev 브랜치에서 분기
 * 개발 완료 후 dev로 병합

* **`hotfix/*`** - 긴급 수정 브랜치
 * 프로덕션 긴급 버그 수정
 * main 브랜치에서 분기
 * 수정 완료 후 main과 dev 모두에 병합

---

## 브랜치 명명 규칙

### Feature 브랜치
feature/이슈번호-기능명
**예시:**
* `feature/23-kakao-login`
* `feature/45-hot-topic-api`
* `feature/67-news-delivery`

### Hotfix 브랜치
hotfix/버그명
**예시:**
* `hotfix/login-error`
* `hotfix/message-send-fail`
* `hotfix/elasticsearch-connection`

---

## 워크플로우

### 1. Feature 개발 플로우

dev 브랜치에서 feature 브랜치 생성
git checkout dev
git pull origin dev
git checkout -b feature/23-kakao-login
기능 개발 및 커밋
git add .
git commit -m "feat: 카카오 로그인 API 구현 (#23)"
원격 저장소에 푸시
git push origin feature/23-kakao-login
Pull Request 생성 (feature → dev)
코드 리뷰 및 승인 후 병합
브랜치 삭제
git branch -d feature/23-kakao-login


### 2. Hotfix 플로우

main 브랜치에서 hotfix 브랜치 생성
git checkout main
git pull origin main
git checkout -b hotfix/login-error
버그 수정 및 커밋
git add .
git commit -m "fix: 로그인 에러 수정"
원격 저장소에 푸시
git push origin hotfix/login-error
Pull Request 생성 (hotfix → main, hotfix → dev)
병합 후 브랜치 삭제


### 3. 릴리즈 플로우

dev → main 병합
main 브랜치에서 릴리즈 태그 생성
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin v1.0.0
프로덕션 배포


---

## 브랜치 보호 규칙

### main 브랜치
* 직접 푸시 금지
* Pull Request를 통해서만 병합 허용
* 최소 1명 이상의 리뷰 필수
* 모든 CI 체크 통과 필수

### dev 브랜치
* 직접 푸시 금지
* Pull Request를 통해서만 병합 허용
* CI 체크 통과 필수

---

## 팀별 브랜치 사용법

### 문준원 (Auth)
feature/이슈번호-auth-기능명
예: feature/23-kakao-oauth
feature/45-jwt-token

### 김원중 (HotTopic)
feature/이슈번호-hottopic-기능명
예: feature/34-elasticsearch-setup
feature/56-keyword-analysis

### 정다음 (Message)
feature/이슈번호-message-기능명
예: feature/78-kakao-api
feature/89-batch-job

### 우찬우 (Frontend)
feature/이슈번호-frontend-기능명
예: feature/12-user-settings-ui
feature/67-hottopic-page

---

## 주의사항

1. **브랜치 생성 전 최신화**
   ```bash
   git checkout dev
   git pull origin dev

작업 완료 후 즉시 PR 생성

코드 충돌 방지
빠른 피드백 받기


브랜치 삭제

병합 완료 후 feature 브랜치 삭제
로컬과 원격 모두 정리


커밋 메시지 규칙 준수

브랜치 전략과 커밋 컨벤션 함께 적용