<html>
<body>
<!--StartFragment--><h1>🎯 서비스 기획</h1>
<hr>
<h2>핵심 기능</h2>
<h3>메인 서비스 1: 맞춤형 뉴스 KakaoTalk 배달</h3>
<ul>
<li><strong>카카오 소셜 로그인</strong>: OAuth2.0 기반 인증, 카카오톡 메시지 전송 권한 획득</li>
<li><strong>사용자 설정</strong>: 관심 키워드 &amp; 배달 요일/시간 설정</li>
<li><strong>뉴스 검색</strong>: ElasticSearch + Nori 형태소 분석기로 맞춤형 뉴스 추출</li>
<li><strong>자동 배달</strong>: KakaoTalk API를 통한 스케줄 기반 뉴스 전송</li>
</ul>
<h3>메인 서비스 2: 어제의 Hot Topic Top 10</h3>
<ul>
<li><strong>키워드 집계</strong>: 수천 개 뉴스에서 최다 언급 키워드 추출</li>
<li><strong>상세 조회</strong>: 키워드 클릭 시 관련 뉴스 리스트 제공</li>
<li><strong>캐싱</strong>: Redis를 통한 응답 속도 최적화</li>
</ul>
<h3>서브 서비스: AI 요약 &amp; 더보기 기능</h3>
<ul>
<li><strong>AI 요약</strong>: Spring AI를 활용한 뉴스 요약</li>
<li><strong>마이페이지</strong>: 키워드별 상세 뉴스 조회</li>
<li><strong>피드백 시스템</strong>: 사용자 만족도 수집</li>
</ul>
<hr>
<h2>📊 서비스 플로우</h2>
<h3>전체 서비스 흐름</h3>
<pre><code>1. 카카오 로그인 → 2. 키워드/시간 설정 → 3. 뉴스 수집/분석 → 4. 맞춤형 배달
</code></pre>
<h3>상세 프로세스</h3>
<ol>
<li>
<p><strong>사용자 온보딩</strong></p>
<ul>
<li>카카오 소셜 로그인</li>
<li>관심 키워드 입력 (초기 1개, 추후 3개까지 확장)</li>
<li>배달 요일 및 시간 설정</li>
<li>블랙리스트 키워드 설정 (선택사항)</li>
</ul>
</li>
<li>
<p><strong>뉴스 데이터 처리</strong></p>
<ul>
<li>자정~새벽 3시: BigKinds API를 통한 데이터 수집</li>
<li>ElasticSearch 인덱싱 및 Nori 분석기 적용</li>
<li>사용자별 키워드 매칭 및 뉴스 선별 (5개 제한)</li>
</ul>
</li>
<li>
<p><strong>배달 및 서비스</strong></p>
<ul>
<li>설정된 시간에 KakaoTalk 메시지 발송</li>
<li>Hot Topic Top 10 업데이트 (매시간)</li>
<li>마이페이지에서 추가 뉴스 및 AI 요약 제공</li>
</ul>
</li>
</ol>
<hr>
<h2>📊 데이터 수집 및 처리 전략</h2>
<h3>데이터 출처</h3>
<ul>
<li><strong>네이버 뉴스 API</strong>: 주요 언론사 뉴스 데이터</li>
<li><strong>수집량</strong>: 하루 수천~수만 건의 뉴스</li>
<li><strong>갱신 주기</strong>: 일 1회 (자정~새벽 3시)</li>
</ul>
<h3>데이터 저장 정책</h3>
<ul>
<li><strong>보관 기간</strong>: 3-7일 (키워드 생존 시간 고려)</li>
<li><strong>사용자별 제한</strong>: 뉴스 5개까지 DB 저장</li>
<li><strong>필터링</strong>: 블랙리스트 키워드 제거 (연예, 사건사고 등)</li>
</ul>
<h3>검색 및 분석</h3>
<ul>
<li><strong>ElasticSearch</strong>: 대용량 뉴스 데이터 검색 엔진</li>
<li><strong>Nori 분석기</strong>: 한국어 형태소 분석을 통한 정확한 키워드 매칭</li>
<li><strong>집계 기능</strong>: Hot Topic 키워드 실시간 집계</li>
</ul>
<hr>
<h2>👥 팀 역할 분담</h2>

역할 | 담당자 | 주요 업무 | 세부 기능
-- | -- | -- | --
Frontend Lead | 우찬우 | React 전체 구조 설계, QA 테스트 전담 | - 사용자 설정 페이지<br>- Hot Topic 조회 페이지<br>- 마이페이지<br>- 전체 UI/UX 일관성
Backend - Auth | 문준원 | OAuth2 인증인가, 사용자 관리 API | - 카카오 소셜 로그인<br>- JWT 토큰 관리<br>- 사용자 설정 CRUD<br>- 권한 관리
Backend - HotTopic | 김원중 | 핫토픽 키워드 API, ElasticSearch 집계 | - ElasticSearch 클러스터 구성<br>- Nori 분석기 설정<br>- 키워드 집계 API<br>- 뉴스 검색 API
Backend - Message | 정다음 | 카카오 메시지 전송, 배치 작업 | - KakaoTalk API 연동<br>- Spring Batch 작업<br>- 뉴스 데이터 수집<br>- 스케줄러 관리
Project Manager | 류성열 | 기획, 세부 기능 흐름, 키워드 정책 | - 전체 기획 및 요구사항 정의<br>- 키워드 필터링 정책<br>- 사용자 경험 설계<br>- 프로젝트 일정 관리


<hr>
<h2>🔍 기능 요구사항 상세</h2>
<h3>1. 사용자 인증 및 설정</h3>
<ul>
<li><strong>로그인</strong>: 카카오 소셜 로그인만 지원 (메시지 전송 권한 필요)</li>
<li><strong>초기 설정</strong>: 키워드 1개부터 시작, 추후 3개까지 확장</li>
<li><strong>시간 설정</strong>: 요일별 배달 시간 개별 설정 가능</li>
<li><strong>블랙리스트</strong>: 불원하는 키워드 제외 기능</li>
</ul>
<h3>2. 뉴스 배달 서비스</h3>
<ul>
<li><strong>배달 형태</strong>: 카카오톡 메시지 (제목 + 요약 + 링크)</li>
<li><strong>배달 개수</strong>: 1회당 최대 5개 뉴스</li>
<li><strong>배달 시간</strong>: 사용자 설정 시간 정확히 준수</li>
<li><strong>재배달</strong>: 실패시 30분 후 재시도 (최대 3회)</li>
</ul>
<h3>3. Hot Topic 서비스</h3>
<ul>
<li><strong>갱신 주기</strong>: 매시간 Top 10 업데이트</li>
<li><strong>표시 정보</strong>: 키워드, 언급 횟수, 트렌드 방향</li>
<li><strong>상세 조회</strong>: 키워드 클릭시 관련 뉴스 리스트</li>
<li><strong>캐싱</strong>: Redis로 1시간 캐싱</li>
</ul>
<h3>4. AI 요약 기능</h3>
<ul>
<li><strong>1차 구현</strong>: 첫 문장 요약 또는 단순 요약</li>
<li><strong>2차 확장</strong>: Spring AI 기반 문단 요약</li>
<li><strong>적용 범위</strong>: 개별 기사 요약 + 5개 기사 통합 요약</li>
<li><strong>요약 길이</strong>: 2-3문장 내외</li>
</ul>
<hr>


</body>
</html>