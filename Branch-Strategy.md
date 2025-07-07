<html>
<body>
<!--StartFragment--><h1>🌿 브랜치 전략 (Gitmoji 기반)</h1>
<h2>🏗️ 브랜치 구조</h2>
<h3>🚀 메인 브랜치</h3>
<p><strong>🏷️ <code>main</code></strong> - 프로덕션 배포 브랜치</p>
<ul>
<li>항상 배포 가능한 상태 유지</li>
<li>릴리즈된 코드만 병합</li>
<li>직접 커밋 금지 🚫</li>
<li>커밋 예시:
<pre><code class="language-bash">🔀 merge: release/v1.0.0 브랜치 병합🔖 release: v1.0.0 멋쟁이 뉴스 배달부 첫 번째 릴리즈
</code></pre></li>
</ul>
[branch_strategy_gitmoji.md](https://github.com/user-attachments/files/21095639/branch_strategy_gitmoji.md)

<p><strong>🔧 <code>dev</code></strong> - 개발 통합 브랜치</p>
<ul>
<li>개발 중인 기능들이 통합되는 브랜치</li>
<li>feature 브랜치들이 병합되는 곳</li>
<li>개발 서버 배포용</li>
<li>커밋 예시:
<pre><code class="language-bash">🔀 merge: feature/23-kakao-login 브랜치 병합 (#23)🔀 merge: feature/45-hot-topic-api 브랜치 병합 (#45)
</code></pre></li>
</ul>
<h3>🌱 보조 브랜치</h3>
<p><strong>✨ <code>feature/*</code></strong> - 기능 개발 브랜치</p>
<ul>
<li>새로운 기능 개발 시 생성</li>
<li>dev 브랜치에서 분기</li>
<li>개발 완료 후 dev로 병합</li>
<li>커밋 예시:
<pre><code class="language-bash">✨ feat: 카카오 OAuth2.0 로그인 기능 구현 (#23)💄 design: 뉴스 카드 컴포넌트 디자인 적용 (#45)✅ test: 뉴스 추천 로직 단위 테스트 추가 (#67)
</code></pre></li>
</ul>
<p><strong>🚑 <code>hotfix/*</code></strong> - 긴급 수정 브랜치</p>
<ul>
<li>프로덕션 긴급 버그 수정</li>
<li>main 브랜치에서 분기</li>
<li>수정 완료 후 main과 dev 모두에 병합</li>
<li>커밋 예시:
<pre><code class="language-bash">🚑 hotfix: 카카오 API 인증 토큰 만료 오류 긴급 수정 (#89)🐛 fix: ElasticSearch 연결 타임아웃 오류 해결 (#102)
</code></pre></li>
</ul>
<hr>
<h2>📝 브랜치 명명 규칙</h2>
<h3>✨ Feature 브랜치</h3>
<pre><code>feature/이슈번호-기능명
</code></pre>
<p><strong>🎯 예시:</strong></p>
<ul>
<li><code>feature/23-kakao-login</code> ✨</li>
<li><code>feature/45-hot-topic-api</code> 🔥</li>
<li><code>feature/67-news-delivery</code> 📬</li>
<li><code>feature/89-user-settings-ui</code> 💄</li>
<li><code>feature/101-elasticsearch-setup</code> 🔍</li>
</ul>
<h3>🚑 Hotfix 브랜치</h3>
<pre><code>hotfix/버그명
</code></pre>
<p><strong>🎯 예시:</strong></p>
<ul>
<li><code>hotfix/login-error</code> 🔐</li>
<li><code>hotfix/message-send-fail</code> 📱</li>
<li><code>hotfix/elasticsearch-connection</code> 🔌</li>
<li><code>hotfix/batch-job-failure</code> ⚙️</li>
</ul>
<hr>
<h2>🔄 워크플로우</h2>
<h3>1. ✨ Feature 개발 플로우</h3>
<p><strong>🏁 브랜치 생성</strong></p>
<pre><code class="language-bash"># dev 브랜치에서 최신 코드 받기
git checkout dev
git pull origin dev

# feature 브랜치 생성
git checkout -b feature/23-kakao-login
</code></pre>
<p><strong>💻 기능 개발 및 커밋</strong></p>
<pre><code class="language-bash"># 파일 추가
git add .

# Gitmoji 기반 커밋
git commit -m "✨ feat: 카카오 OAuth2.0 로그인 API 구현 (#23)"
git commit -m "💄 design: 로그인 버튼 UI 컴포넌트 구현 (#23)"
git commit -m "✅ test: 카카오 로그인 통합 테스트 추가 (#23)"
</code></pre>
<p><strong>🚀 원격 저장소에 푸시</strong></p>
<pre><code class="language-bash">git push origin feature/23-kakao-login
</code></pre>
<p><strong>📝 Pull Request 생성</strong></p>
<ul>
<li>feature → dev 브랜치로 PR 생성</li>
<li>제목: <code>✨ feat: 카카오 OAuth2.0 로그인 기능 구현 (#23)</code></li>
<li>코드 리뷰 및 승인 후 병합</li>
</ul>
<p><strong>🧹 브랜치 정리</strong></p>
<pre><code class="language-bash"># 로컬 브랜치 삭제
git branch -d feature/23-kakao-login

# 원격 브랜치 삭제 (옵션)
git push origin --delete feature/23-kakao-login
</code></pre>
<h3>2. 🚑 Hotfix 플로우</h3>
<p><strong>🏁 긴급 수정 브랜치 생성</strong></p>
<pre><code class="language-bash"># main 브랜치에서 분기
git checkout main
git pull origin main
git checkout -b hotfix/login-error
</code></pre>
<p><strong>🔧 버그 수정 및 커밋</strong></p>
<pre><code class="language-bash">git add .
git commit -m "🚑 hotfix: 카카오 API 토큰 만료 오류 긴급 수정 (#89)"
</code></pre>
<p><strong>🔀 양쪽 브랜치에 병합</strong></p>
<pre><code class="language-bash"># main 브랜치에 병합
git checkout main
git merge hotfix/login-error

# dev 브랜치에도 병합
git checkout dev
git merge hotfix/login-error
</code></pre>
<hr>
<h2>🛡️ 브랜치 보호 규칙</h2>
<h3>🏷️ main 브랜치</h3>
<ul>
<li>⛔ <strong>직접 푸시 금지</strong></li>
<li>📝 <strong>Pull Request를 통해서만 병합 허용</strong></li>
<li>👥 <strong>최소 1명 이상의 리뷰 필수</strong></li>
<li>✅ <strong>모든 CI 체크 통과 필수</strong></li>
<li>🔖 <strong>릴리즈 태그만 허용</strong></li>
</ul>
<h3>🔧 dev 브랜치</h3>
<ul>
<li>⛔ <strong>직접 푸시 금지</strong></li>
<li>📝 <strong>Pull Request를 통해서만 병합 허용</strong></li>
<li>✅ <strong>CI 체크 통과 필수</strong></li>
<li>🔀 <strong>feature 브랜치 병합만 허용</strong></li>
</ul>
<hr>
<h2>👥 팀별 브랜치 사용법</h2>
<h3>🔐 문준원 (Auth)</h3>
<pre><code>feature/이슈번호-auth-기능명
</code></pre>
<p><strong>예시:</strong></p>
<ul>
<li><code>feature/23-auth-kakao-oauth</code> 🔑</li>
<li><code>feature/45-auth-jwt-token</code> 🎫</li>
<li><code>feature/67-auth-security-config</code> 🛡️</li>
</ul>
<p><strong>커밋 예시:</strong></p>
<pre><code class="language-bash">✨ feat: 카카오 OAuth2.0 인증 서비스 구현 (#23)
🔧 setting: Spring Security 설정 추가 (#45)
🔒 security: JWT 토큰 보안 강화 (#67)
</code></pre>
<h3>🔥 김원중 (HotTopic)</h3>
<pre><code>feature/이슈번호-hottopic-기능명
</code></pre>
<p><strong>예시:</strong></p>
<ul>
<li><code>feature/34-hottopic-elasticsearch-setup</code> 🔍</li>
<li><code>feature/56-hottopic-keyword-analysis</code> 📊</li>
<li><code>feature/78-hottopic-aggregation</code> 📈</li>
</ul>
<p><strong>커밋 예시:</strong></p>
<pre><code class="language-bash">✨ feat: ElasticSearch 핫토픽 검색 기능 구현 (#34)
⚡️ perform: Nori 형태소 분석기 성능 최적화 (#56)
📊 feat: 키워드 집계 및 랭킹 알고리즘 구현 (#78)
</code></pre>
<h3>📱 정다음 (Message)</h3>
<pre><code>feature/이슈번호-message-기능명
</code></pre>
<p><strong>예시:</strong></p>
<ul>
<li><code>feature/78-message-kakao-api</code> 📬</li>
<li><code>feature/89-message-batch-job</code> ⚙️</li>
<li><code>feature/101-message-scheduler</code> ⏰</li>
</ul>
<p><strong>커밋 예시:</strong></p>
<pre><code class="language-bash">✨ feat: 카카오톡 메시지 전송 API 구현 (#78)
⚙️ feat: Spring Batch 뉴스 배달 스케줄러 구현 (#89)
⏰ feat: 사용자 맞춤 시간 배달 기능 추가 (#101)
</code></pre>
<h3>💻 우찬우 (Frontend)</h3>
<pre><code>feature/이슈번호-frontend-기능명
</code></pre>
<p><strong>예시:</strong></p>
<ul>
<li><code>feature/12-frontend-user-settings-ui</code> 🎨</li>
<li><code>feature/67-frontend-hottopic-page</code> 🔥</li>
<li><code>feature/89-frontend-responsive-design</code> 📱</li>
</ul>
<p><strong>커밋 예시:</strong></p>
<pre><code class="language-bash">💄 design: 사용자 설정 페이지 UI 구현 (#12)
✨ feat: 핫토픽 페이지 인터랙션 기능 추가 (#67)
📱 design: 전체 페이지 반응형 디자인 적용 (#89)
</code></pre>
<hr>
<h2>⚠️ 주의사항</h2>
<h3>1. 🔄 <strong>브랜치 생성 전 최신화</strong></h3>
<pre><code class="language-bash">git checkout dev
git pull origin dev
# 항상 최신 코드에서 브랜치 생성!
</code></pre>
<h3>2. 🚀 <strong>작업 완료 후 즉시 PR 생성</strong></h3>
<ul>
<li>✅ 코드 충돌 방지</li>
<li>💬 빠른 피드백 받기</li>
<li>🔄 지속적인 통합</li>
</ul>
<h3>3. 🧹 <strong>브랜치 삭제</strong></h3>
<ul>
<li>병합 완료 후 feature 브랜치 삭제</li>
<li>로컬과 원격 모두 정리</li>
<li>깔끔한 브랜치 트리 유지</li>
</ul>
<h3>4. 📝 <strong>커밋 메시지 규칙 준수</strong></h3>
<ul>
<li>브랜치 전략과 Gitmoji 커밋 컨벤션 함께 적용</li>
<li>일관성 있는 커밋 히스토리 유지</li>
</ul>
<hr>
<h2>🎯 브랜치별 Gitmoji 가이드</h2>

브랜치 타입 | 주요 Gitmoji | 설명
-- | -- | --
feature | ✨🎨💄⚡️✅ | 기능 개발, 디자인, 성능 개선, 테스트
hotfix | 🚑🐛🔒 | 긴급 수정, 버그 수정, 보안 수정
dev | 🔀 | 브랜치 병합
main | 🔀🔖 | 브랜치 병합, 릴리즈 태그


<hr>
<h2>📊 브랜치 현황 추적</h2>
<h3>📈 추천 도구</h3>
<ul>
<li><strong>GitHub Flow</strong> 시각화</li>
<li><strong>GitKraken</strong> 브랜치 트리 확인</li>
<li><strong>VS Code Git Graph</strong> 확장</li>
</ul>
<h3>📋 브랜치 관리 체크리스트</h3>
<ul>
<li>[ ] 브랜치명 규칙 준수</li>
<li>[ ] 적절한 Gitmoji 사용</li>
<li>[ ] 이슈 번호 연결</li>
<li>[ ] PR 템플릿 작성</li>
<li>[ ] 코드 리뷰 완료</li>
<li>[ ] CI/CD 체크 통과</li>
<li>[ ] 브랜치 정리 완료</li>
</ul>
<hr>
<blockquote>
<p>🎯 <strong>목표</strong>: 체계적인 브랜치 관리로 안정적이고 효율적인 협업 환경 구축!</p>
</blockquote><!--EndFragment-->
</body>
</html>