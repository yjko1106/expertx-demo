# 클릭형 프로토타입 버전

| 버전 | 링크 | 파일 | 상태 |
|---|---|---|---|
| V1.0 | https://yjko1106.github.io/expertx-demo/proto/ (기존 링크 유지) · https://yjko1106.github.io/expertx-demo/proto/v1/ | `proto/index.html`, `proto/v1/index.html` | 보존 · Tag `proto-v1.0` |
| V2.0 | https://yjko1106.github.io/expertx-demo/proto/v2/ | `proto/v2/index.html` | 보존 · Tag `proto-v2.0` |
| V3.0 | https://yjko1106.github.io/expertx-demo/proto/v3/ | `proto/v3/index.html` | 보존 · Tag `proto-v3.0` |
| V4.0 | https://yjko1106.github.io/expertx-demo/proto/v4/ | `proto/v4/index.html` | 개발 중 |
| V5.0 (관리자 전용) | https://yjko1106.github.io/expertx-demo/proto/v5/ | `proto/v5/index.html` | V1.0 기준 · 관리자 화면만 · 보존 · Tag `proto-v5.0` |
| V6.0 (관리자 전용) | https://yjko1106.github.io/expertx-demo/proto/v6/ | `proto/v6/index.html` | V5 기준 · 관리자 메뉴 개편 · 보존 · Tag `proto-v6.0` |
| V7.0 (관리자 전용) | https://yjko1106.github.io/expertx-demo/proto/v7/ | `proto/v7/index.html` | V6 기준 · 관리자 효율(필터·일괄·옆 패널·검색·사진) · 보존 · Tag `proto-v7.0` |
| V8.0 (관리자 전용) | https://yjko1106.github.io/expertx-demo/proto/v8/ | `proto/v8/index.html` | V7 기준 · 정산 고도화 (정산 대시보드 · AR · AP · 조정/환불 · 정산 설정) + 모바일 · 보존 · Tag `proto-v8.0` |

- 버전마다 브라우저 저장소 키가 다릅니다 (V1.0 `xproto`, V2.0 `xproto_v2`, V3.0 `xproto_v3` …) → 한 버전에서 누른 내용이 다른 버전에 섞이지 않습니다.
- 새 버전: 직전 버전에 Tag `proto-v<N>` → `proto/v<N+1>/index.html`로 복사 → 저장소 키와 `<title>`만 바꿈.
- `proto/index.html`, `proto/v1/`, `proto/v2/`, `proto/v3/`는 더 이상 고치지 않습니다.
| V9.0 (관리자 + 고객 결제 + Insight) | https://yjko1106.github.io/expertx-demo/proto/v9/ | `proto/v9/index.html` | Flex식 심플 UX: 탭 5개(홈·프로젝트·전문가·결재·정산), 결재함 통합, 정산 단계 카드, 고객 결제 페이지(/pay), 기고 Insight(/insight) · 보존 · Tag `proto-v9.0` |
| V10.0 (관리자 9개 메뉴) | https://yjko1106.github.io/expertx-demo/proto/v10/ | `proto/v10/index.html` | 메뉴 9개(대시보드·프로젝트·전문가·고객사·지식·정산·성과 분석·컴플라이언스·시스템 설정) 아코디언 + 하위 칩, 신규: 검증·심사, 고객사 4종, 성과 분석 5종, 보안·개인정보, 감사 이력, 알림 설정 · 보존 · Tag `proto-v10.0` |
| V11.0 (관리자 + 고객사 + 전문가) | https://yjko1106.github.io/expertx-demo/proto/v11/ | `proto/v11/index.html` | V10 관리자 + 고객·전문가 화면을 같은 심플 UX로 재연결(12/08 미팅 누락분): 인터뷰 룸 준비 자료, 고객 인터뷰별 보기·청구/결제, 고객 화면 실명 숨김·풀 비공개, 전문가 수익·정산·커리어 · 보존 · Tag `proto-v11.0` |
| V12.0 (벤치마킹 반영) | https://yjko1106.github.io/expertx-demo/proto/v12/ | `proto/v12/index.html` | Linear(⌘K·단축키·촘촘한 표) · Notion(프로젝트 카드/표/보드/캘린더) · Attio(전문가 Pool·고객사 데이터 표 + 기록 페이지) · Ramp(확인 필요·예산) · Stripe(이벤트 타임라인·실패/예외) · Airbnb/Upwork(고객 전문가 검색·상세·자문 신청) · Calendly(시간 선택·시간대·일정 변경) · Slack(알림 센터·프로젝트별 메시지) · Mixpanel(퍼널) · 이후 일정 탭 · 기고 카드 · 엑셀식 데이터 시트 · 활동 지표 · 유료 지식 라이브러리 · 흑백 아이콘 · 보존 · Tag `proto-v12.0` |
| V13.0 (인터뷰 화면 구조 D안 원본 반영) | https://yjko1106.github.io/expertx-demo/proto/v13/ | `proto/v13/index.html` + `proto/v13/d.html` | 고객 홈 = 소진님 D안 원본 그대로(검색 · 다음 인터뷰 바로 입장 · 진행 중/종료 · 프로젝트 룸 · 요약문/스크립트/질문지/녹음 · 질문지 만들기 · 리포트 · 미팅 입장 · D안 데이터 23개 프로젝트) · 패키지 기본/프로를 데모 바와 연동 · 이후: 본문 흑백 아이콘 · 인터뷰 화면 1.html 최신본 · 고객 홈 현황 대시보드 · 메뉴 드롭다운 · 청구 내용 · Insight 6형식 · 데이터 시트를 프로젝트 안으로 · 첫 시도는 Tag `proto-v13.0-draft1` · 보존 · Tag `proto-v13.0` |
| V14.0 (실사 도구 · 세 화면 연결) | https://yjko1106.github.io/expertx-demo/proto/v14/ | `proto/v14/index.html` + `proto/v14/d.html` | 가설 검증표(인터뷰 답변에서 지지 · 반대 근거 자동 수집 · 직접 수정 · 다음 질문지에 넣기) · 숫자 교차 확인(범위 · 중앙값 · 일치/엇갈림 · 추가 요청 · 데이터 시트로 보내기) · 고객 추가 요청 → 관리자 전달 → 전문가 회신 → 고객 요약문 · 프로젝트 이름 D안으로 통일 · 지급 예정 금액 통일 · 영어 라벨 · 게시 전 글 차단 · 이후: 관리자 홈 · 프로젝트(1열 · 보드 · 앵글 · 요청 범위 · 일정 · 버전 · 정산) · Quick Ask 관리 · 서비스 지정 · Trusted · Insight 요청 · 현장 자문 · 사업 성과 · 메시지 알림 · 모바일 카드 표 · 보존 · Tag `proto-v14.0` |
| V15.0 | https://yjko1106.github.io/expertx-demo/proto/v15/ | `proto/v15/index.html` + `proto/v15/d.html` | V14 그대로 + Trusted 체크 아이콘 · 상단 하부 메뉴 줄 삭제 · 서비스·과금 정책 정리 · 캘린더 일정 목록 · 전문가 관리 메뉴 3개 · 섭외 앵글 카드(배경) · 추천 네트워크(산업×직무) · 보존 · Tag `proto-v15.0` |
| V16.0 | https://yjko1106.github.io/expertx-demo/proto/v16/ | `proto/v16/index.html` + `proto/v16/d.html` | V15 그대로 + 인터뷰 노트 · 리포트(진행 4단계 · 핵심 숫자 · 질문별 답 · 핵심 발견+근거 · 승인 후 전달 · 고객 미리보기) · 보존 · Tag `proto-v16.0` |
| V17.0 | https://yjko1106.github.io/expertx-demo/proto/v17/ | `proto/v17/index.html` + `proto/v17/d.html` | V16 그대로 + 고객 활동 이력 삭제 · 추천 네트워크 메뉴 · 커버리지 → 전문가 목록 · 인터뷰 노트·리포트 페이지 · 미팅 룸 승인 · 프로젝트 번호 · 답변 가능 주제 · 고객사 리뷰 · 홈 1순위 디자인 · 현장 미팅 승인 · 프로젝트 보기 목록만 · 캘린더 디자인 + 프로젝트·전문가 필터 · 전문가 경력 연수 · 정산 메뉴 3개 · 캘린더 월 달력 새 디자인 · 전문가 Pool 이름 · 전문가 등급 → 서비스·과금 정책 · 프로젝트별 진행 상황 · 노트 골라 AI 리포트 묶기 → 확인 → 공개 · 전체 프로젝트 할 일 중심 목록 · 보존 · Tag `proto-v17.0` |
| V18.0 | https://yjko1106.github.io/expertx-demo/proto/v18/ | `proto/v18/index.html` + `proto/v18/d.html` | V17 그대로 + 서비스 목록 탭(홈페이지 서비스 5개 · 공개/비공개 · 순서 · 과금 표 연결) · 시스템 설정 > 홈페이지 관리(첫 화면 · 서비스 · 진행 6단계 · 숫자 · 인사이트 · 하단 정보 + 미리보기) | 보존 · Tag `proto-v18.0` |
| V19.0 | https://yjko1106.github.io/expertx-demo/proto/v19/ | `proto/v19/index.html` + `proto/v19/d.html` | V18 그대로 + 관리자 · 전문가 화면만(홈페이지 · 고객사 · Insight 분리) · 캘린더 시트 마감 · 리서치 납품 제거 · 메시지 읽음 1 · 전체 프로젝트 고객사별 + 마감일 · 전문가 Pool 경력/산업 MECE + Trusted 설명 · 추천 네트워크 마인드맵 · 전문가 Growth · 산업 분류 | 보존 · Tag `proto-v19.0` |
| V20.0 | https://yjko1106.github.io/expertx-demo/proto/v20/ | `proto/v20/index.html` + `proto/v20/d.html` | V19 그대로 + 고객 결제 화면 링크 복원 · 프로젝트 보드 5단계(추천 › 섭외 현황 › 일정 확정 › 인터뷰 완료 › 산출물, 확인 필요만 빨강) · 섭외 앵글 단순화(배경 · 현황 단계 · 섭외된 전문가 · AI 추천 · + 후보 추가) · 진행 상세를 섭외 앵글 안으로 | 보존 · Tag `proto-v20.0` |
| V21.0 | https://yjko1106.github.io/expertx-demo/proto/v21/ | `proto/v21/index.html` + `proto/v21/d.html` | V20 그대로 + 홈페이지(ExpertX_Demo) 디자인 포맷(각진 카드 · #1a7fcb 파랑 · 영문 키커 · 관리자 홈 어두운 띠) · 전문가 등급 Member → Professional → Senior → Principal | 보존 · Tag `proto-v21.0` |
| V22.0 | https://yjko1106.github.io/expertx-demo/proto/v22/ | `proto/v22/index.html` + `proto/v22/d.html` | V21 그대로 + 홈페이지(ExpertX_Demo) 기준 맞춤: 서비스 이름(X Q&A (서면 자문) · 프로젝트 자문위원) · 등록 즉시 완료 → 검증·심사 대신 이해상충 · 교육 확인(약관 · 10분 교육 · 이해상충) · 프로젝트 진행 6단계(니즈 정의 → 전문가 매칭 → 질문 설계 → 전문가 자문 → 인사이트 정리 → 후속 자문) · 산업 16개 · 직무 8개 | 보존 · Tag `proto-v22.0` |
| V23.0 | https://yjko1106.github.io/expertx-demo/proto/v23/ | `proto/v23/index.html` + `proto/v23/d.html` | V22 그대로 + 정산 홈(받을 돈 · 줄 돈 · 매출총이익 한 줄 · 지금 처리할 일(고객사/전문가 구분) · 12월 월 마감 3단계 · 고객사별 / 전문가별 요약 · 바로 가기) | 개발 중 |
