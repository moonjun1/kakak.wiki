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
        <td>Backend - Sub </td>
        <td>류성열</td>
        <td>더보기 & AI 요약 기능 API</td>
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

<!-- Git Flow 이미지 -->
<img src="
![image](https://github.com/user-attachments/assets/b88700e5-42a6-4397-982c-a63c4a82f597)
" alt="Git Flow Diagram" width="600" />
<p style="font-size: 0.9em; color: gray;">
  출처: <a href="https://nvie.com/posts/a-successful-git-branching-model/" target="_blank">nvie.com Git branching model</a>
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