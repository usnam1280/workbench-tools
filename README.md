# 실무 도구함 · WorkBench

프리랜서·1인 사업자·초기 스타트업을 위한 **무료 실무 계산·진단 도구** 모음입니다. 설치·서버·회원가입 없이 브라우저에서 바로 씁니다.

## 1호 도구 — 30초 숫자 점검 (`index.html`)

연 수입과 경비 두 숫자만 넣으면 5월 예상 환급·추가납부를 계산하고, 예비창업패키지 10쪽 사업계획서 준비도를 30초에 진단합니다.

- **탭 1 · 3.3% 세금 환급 계산기**: 3.3% 기납부세액, 예상 총부담세액, 5월 예상 환급액/추가납부액, 환급 전환까지 부족한 경비, 수입 구간별 환급 전환 표
- **탭 2 · 예비창업패키지 사업계획서 자가진단**: 8개 항목 100점 → 준비도 점수, 가장 먼저 보완할 약점 1·2·3순위

웹: <https://usnam1280.github.io/workbench-tools/>

## 2호 도구 — IR 런웨이·투자유치 역산 (`ir/index.html`)

현금·고정비·인건비·매출·목표 조달액을 넣으면 남은 런웨이와 **투자 미팅 시작 시한**을 역산하고, 목표 기업가치 기준 지분 희석을 계산합니다. 엔젤·시드 IR 준비도는 10문항 30초 진단으로 100점 환산합니다.

- **탭 1 · 런웨이·투자유치 역산 계산기**: 월 순소진, 런웨이 개월, 미팅→텀시트→입금(기본 6개월)을 뺀 미팅 시작 시한, 투자 유치 후 런웨이, 18개월 확보까지 부족액, 희석률·pre/post-money·희망 희석률을 지키는 최소 밸류
- **탭 2 · 엔젤·시드 IR 30초 자가진단**: 1페이지 IR 7칸 + 경쟁·재무·조건 10문항 100점 → 준비도 점수, 보완 1·2·3순위와 바로 할 일

웹: <https://usnam1280.github.io/workbench-tools/ir/>

## 4호 도구 — 실무 AI 프롬프트 1분 생성기 & 자동화 준비도 진단 (`prompt/index.html`)

업무 유형(보고서·회의록·견적·제안서·마케팅 카피·엑셀·데이터)과 직무·말투·분량·출력 형식을 고르면 **역할·상황·출력 구조·품질 기준·금지 사항 10개 항목을 갖춘 프롬프트**가 바로 만들어집니다. 상황·숫자를 붙여 넣으면 그 내용이 반영되고, 복사하거나 .txt로 저장할 수 있습니다.

- **탭 1 · 프롬프트 1분 생성기**: 5개 유형 × 말투 5 · 분량 4 · 형식 6 조합, [확인 필요] 규칙으로 없는 수치 창작 방지, 프롬프트 잘 쓰는 5가지 규칙·유형별 보정법
- **탭 2 · AI 자동화 준비도 30초 진단**: 8문항 100점 → 단계 판정, 항목별 막대, 가장 약한 2곳과 이번 주 할 일, 관련 프롬프트로 바로 이동

웹: <https://usnam1280.github.io/workbench-tools/prompt/>

## 3호 도구 — 플랫폼 수수료 실수령 계산기 (`fee/index.html`)

같은 판매가를 크몽·스마트스토어·부크크·탈잉·프리미엄콘텐츠·Gumroad에 올렸을 때 건당 실수령액과 월 300만 원에 필요한 판매량을 공식 요율로 비교합니다.

웹: <https://usnam1280.github.io/workbench-tools/fee/>

## 6호 도구 — 영문 시급 역산 계산기 (`rate/index.html`)

Medium 4호 *Your $50 Hour Is Really $16*의 워터폴 공식을 그대로 계산하는 영문 인터랙티브 도구입니다. 견적 시급($50)·주당 근무시간(40h)·유료 비율(50%)·연 고정비($3,960)·세금 적립률(30%)을 넣으면 연 청구액 $48,000, 실제 원시 시급 $25.00, 고정비 차감 후 $22.94, **실수령 시급 $16.06**이 나오고, "시간당 $X를 손에 쥐려면 얼마를 견적해야 하나"를 역산합니다($25 net → $75.55 견적).

- 슬라이더 + 숫자 직접 입력, 입력 즉시 카운트업 애니메이션·워터폴 바
- 3줄 원장 표(연간/시간당), 견적 시급 6종 비교표, 계산식 4줄 공개, 결과 복사 버튼
- 단일 HTML(외부 라이브러리·폰트·추적 없음), 다크 네이비 & 골드 테마, 모바일 반응형

웹: <https://usnam1280.github.io/workbench-tools/rate/>

## 영문 판매 허브 — WorkBench Tools Toolkits (`en/index.html`)

글로벌 구매자용 영문 판매 페이지입니다. PDF 툴킷 3종과 번들을 소개하고 **Polar.sh 공식 Checkout Link**로 바로 결제합니다(즉시 다운로드, 계정·구독 없음).

- **1호 · The AI Work Automation Prompt Toolkit** — $19 · 24 프롬프트 + 레시피 5 + 점검 12항목 (22쪽 PDF + prompts.txt)
- **2호 · The Startup IR One-Pager & 30 Investor Q&A Pack** — $24 · 1페이지 7칸·10장 덱·30문항 (18쪽 PDF + templates.md)
- **3호 · The Solo Founder Prompt & Automation Playbook** — $19 · 20 프롬프트 + 플레이북 5 (15쪽 PDF + prompts.txt)
- **번들 · Complete Founder & AI Automation Bundle** — $49 (개별 구매 $62, $13 절약)

웹: <https://usnam1280.github.io/workbench-tools/en/> · 표지 이미지: `en/assets/` · 페이지는 단일 HTML + 로컬 이미지로, 외부 추적·외부 폰트 요청이 없습니다.

## WorkBench Pro — 베타 사전예약 랜딩 (`pro/index.html`)

무료 도구 4종을 하나로 잇는 구독형 워크벤치 **WorkBench Pro(2027-04 출시 예정)** 의 사전예약 페이지입니다. 히어로·무료 도구 대비표·핵심 기능 4가지·요금제 티저(Pro 19,900원/월, 팀 플랜 99,000원/월)·FAQ로 구성되고, 사전예약 CTA는 실제 **Google Forms**(‘WorkBench Pro 베타 사전예약’, usnam1280@gmail.com 계정)로 연결됩니다. 폼 생성일 2026-12-11, 응답은 Forms 응답 탭에 쌓입니다.

- 응답자 링크: <https://docs.google.com/forms/d/e/1FAIpQLSe04GnkKXl2tq4euEBo4GH8Vn-87XBM6S2K7FALob9298tcoQ/viewform>
- 편집 링크: <https://docs.google.com/forms/d/1zsElyysEyo4iQDDIzQ-ga3Z6ywPaoobuiNhBmYUHegI/edit>
- 문항: 이메일(필수) · 사업 형태(필수) · 가장 필요한 기능(필수, 복수) · 바라는 점(선택)

웹: <https://usnam1280.github.io/workbench-tools/pro/>

## 쓰는 방법

- 파일: 각 도구는 HTML 파일 하나로 동작합니다. 내려받아 브라우저로 열어도 됩니다(외부 요청·추적 없음, 입력값은 서버로 전송되지 않습니다).

## 참고

- 계산 결과는 참고용 추정치입니다. 세금 신고 전 실제 공제·경비 처리는 세무 전문가 확인을 권하고, 투자 조건·지분 희석은 계약 전 전문가 확인을 권합니다.
- 문의·제작 요청: 블로그 <https://blog.naver.com/techheallabs> · 카페 <https://cafe.naver.com/techheallabs>

Copyright © 2026 techheallabs
