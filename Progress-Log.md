## 진행 로그

### 🗓️ 2025.07.05 (1차 세팅 완료)

참여자 : 류성열

1. **프로젝트 초기화 및 GitHub 업로드**
   - Organization에 메인 레포지토리 생성 및 공유 완료

2. **application.properties 환경 설정 분리**
   - `dev`와 `prod` 설정 파일 분할
   - 단, 현재는 세부 내용 미구현 (추후 보완 예정)

3. **예외 처리 시스템 구축**
   - `ErrorCode` Enum 클래스 정의
   - `GlobalExceptionHandler` 구현
   - 도메인별 개별 Exception 클래스 구성

4. **공통 응답 객체 정의**
   - 전역 응답 포맷 구성: `{data, message}` 형식으로 임시 설정
   - 팀원 회의를 통해 추후 구조 확정 예정

5. **DB 미완성으로 인한 대응**
   - `application.properties`에서 DB 연결 임시 해제하여 실행 오류 방지

6. **보안 설정 관련 대응**
   - `.env` 파일 별도 구성 완료 (GitHub에 업로드하지 않음)
   - 파일 위치 및 내용은 추후 공유 예정