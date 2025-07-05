#  팀 컨벤션 룰

**Rule: 모든 원칙은 우리의 성장과 공동의 목표 달성을 위해 존재합니다.**  
**어떠한 룰도 팀과 그 팀에 기여하는 팀원보다 우선 되지 않습니다.**  
**룰을 지키는데 어려움이 있다면 팀과 편히 나눠주세요.**

---

### [Commit 컨벤션 바로가기](Commit-Convention) 

### [Issue 컨벤션 바로가기](Issue-Convention)

### [Pull Request 컨벤션 바로가기](Pull-Request-Convention)

### [브랜치 전략 바로가기](Branch-Strategy)

### [코드 리뷰 문화](Code-Review-Culture)

---


##  팀 운영 규칙

### 스크럼
* 매일 Github Wiki에 작성

### 코드리뷰
* 주 2회 (요일 미정) / 개발기간은 백,프론트 파트별로 진행

### 회의시간
| 시간 | 내용 |
|------|------|
| 오전 9:00 ~ 오전 9:50 | 오전 회의 : 프로젝트 작업 전 회의 |
| 오후 5:00 ~ 오후 5:50 | 오후 회의 : 프로젝트 작업 진행 후 회의 |

---

##  10가지 기본규칙
이건 첫번 쨰 레슨
1. 새로운 기술 적용 시, 납득할 수 있는 근거를 토대로 적용한다.
이제 두번 째 레슨
2. 의견이 있다면 때와 상관없이 제시한다.
드디어 세번 째 레슨
3. 의견 충돌 시 상대의 의견을 자신만의 언어로 정리한 후에 자신의 의견을 말한다.
4. 지각하지 않는다.
5. 공격적인 어조를 사용하지 않는다.
6. 정해진 컨벤션을 지킨다.
7. 문서화를 습관화한다.
8. 팀원들 상황 고려하여 대면 미팅이 어려울 경우 온라인 미팅으로 내용을 공유한다.
9. 공식적인 프로젝트 진행시간은 오전 9:00 - 오후 6:00 로 정한다. 이 시간 이후부터는 자유시간이다.
10. 가능하다면 하루에 한 번 이상은 Pull Request를 남긴다.

---

##  Spring Boot 컨벤션

### 네이밍 규칙
* **모든 변수, 메서드, 클래스**: camelCase
 * 클래스: `UserService`, `NewsController`
 * 메서드: `getUserSettings()`, `sendMessage()`
 * 변수: `deliveryTime`, `userKeywords`
### Spring DOC 사용
* **API 문서 자동 생성**: Spring DOC 활용

### Database 컨벤션

### 테이블/컬럼명: PascalCase
* **테이블**: `User`, `UserSettings`, `News`, `UserNewsHistory`
* **컬럼**: `UserId`, `DeliveryTime`, `CreatedAt`, `IsActive`

### 기본 컬럼
* **ID**: `Id` (Primary Key)
* **생성일**: `created_at`
* **수정일**: `updated_at`
* **활성화**: `IsActive`

---

##  Git 컨벤션

### 브랜치 전략
* **main** - 프로덕션 배포 브랜치
* **develop** - 개발 통합 브랜치
* **feature** - 기능 개발 브랜치

