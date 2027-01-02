# Smart Dock NPI — 무선 추출 기획·논의 저장소

Smart Dock(DKPX-2 / DKPY-2)을 **LiveHub 없이 Dock 혼자 무선으로 추출·업로드하는 제품**으로 만드는 NPI 기획을 모으고 이어서 논의하는 곳입니다.
공식 기록(게이트 통과·증거)은 사내 시스템 Fitstack 의 NPI 게이트에 남기고, 이 저장소는 그 앞단의 **작업장**입니다.
GitHub · Fitstack · Claude 를 함께 쓰는 방법은 [`docs/working-model.md`](docs/working-model.md) 에 있습니다.

## 지금 어디까지 왔나 (2026-10-13 기준)

| 항목 | 상태 |
|---|---|
| NPI 단계 | 1 · Concept 진행 중 (통과 조건 4건 중 1건 충족) |
| 기획 덱 | v1 (16쪽) — [`exports/SmartDock_기획_2026-09-30.pdf`](exports/SmartDock_기획_2026-09-30.pdf) |
| 1차 미팅 | 2026-09-30 — [`meetings/2026-09-30.md`](meetings/2026-09-30.md) |
| 다음 미팅 | 미정 |
| 결정 기록 | [`decisions.md`](decisions.md) |
| GitHub NPI 운영 | Fitstack 등급별 태스크(A 34 · B 16 · C 5)로 옮김, 시험·미리 보기 통과. GitHub 에 깔기 대기 (10/16) — [로드맵](docs/roadmap.md) · [사용 가이드](docs/how-to-work.md) |

## 열린 안건 (다음 미팅에서 논의)

GitHub 이슈 하나가 안건 하나입니다. 의견은 이슈 댓글로 남겨 주세요.

1. [#2](../../issues/2) 업로드 경로 A안(Wi-Fi 모듈이 핫스팟 접속) vs B안(SBC가 직접 접속) — 덱 5-A~5-C쪽
2. [#3](../../issues/3) 업로드 결과 알림 방식 (4개 안의 조합) — 덱 7쪽
3. [#4](../../issues/4) 사용 환경 1안(실내 한정) / 2안(야외 포함) — 덱 12쪽
4. [#5](../../issues/5) 배터리 방식 (18650 권고 vs 셀 배터리 공용) — 덱 10쪽
5. [#6](../../issues/6) Dock Wi-Fi 이름 체계 (모든 Dock 공통 vs Dock별 고유, 예외 E1·E2) — 덱 12쪽·참고쪽
6. [#7](../../issues/7) 사용자 플로우 세부 (연결 즉시 Dock 화면 자동 표시 · 핫스팟 정보 저장 대수 · Android 대응) — 덱 6쪽
7. [#8](../../issues/8) 성공 기준 v3 승인 — 덱 12쪽

## 📚 포함된 스킬

`.claude/skills/` 에 들어 있는 스킬입니다. 폴더를 추가하면 이 표에도 한 줄 추가해야 `README 스킬 표 검사` 가 통과합니다.

| 스킬 | 한 줄 설명 |
|---|---|
| `agent-memory` | 세션 작업 내용을 로컬 기억 DB에 저장하고, 새 세션 시작 때 관련 맥락을 불러옴 |
| `andrepathy` | Karpathy식 코딩 지침 — 묻지 않고 가정 · 과한 구현 · 무관한 코드 수정 · 기준 없는 코딩 방지 |
| `ceo-brief` | 의사결정자 보고를 5장 두괄식 HTML 브리프로 작성 (결론 먼저 · As-Is/To-Be · 결정 카드) |
| `claude-video` | 영상(YouTube·로컬 파일)을 보고 요약·화면 설명·시각별 핵심 장면·질의응답 |
| `claude-video-learning` | 영상을 단계별 학습 자료(가로 A4 PDF + 인터랙티브 HTML)로 변환 |
| `design-taste-frontend` | 랜딩·포트폴리오·리디자인에서 틀에 박힌 느낌 없는 프런트엔드 화면 설계 |
| `drbfm-qa` | 하드웨어 설계 변경(기준→변경 회로도)을 변경점·DRBFM-QA 목록으로 정리 |
| `find-skill` | 작업에 맞는 Claude Code 스킬을 카탈로그에서 찾아 추천 |
| `firmware-map` | 펌웨어·임베디드 C 코드를 지식 그래프 기반 인터랙티브 탐색기로 정리 |
| `frontend-design` | 새 UI 제작·개편 시 AI 티 나는 평범한 디자인을 피하는 시각 설계 지침 |
| `grill-me` | 계획·설계를 집요한 인터뷰로 다듬기 |
| `grilling` | 계획·결정·아이디어를 사용자에게 끈질기게 캐물어 검증 |
| `hardware-map` | 회로도 PDF를 비전문가용 블록 관계도와 DRBFM 회로 검토용 인터랙티브 그래프로 변환 |
| `humanizer` | AI 글쓰기 티를 걷어내고 자연스러운 사람 문체로 다듬기 |
| `integration-board` | 여러 팀 작업이 한 제품으로 맞물리는지 보여 주는 통합 현황 HTML 보드 생성 |
| `ponytail` | 실제로 되는 가장 단순하고 짧은 해법을 우선하는 코딩 지침 |
| `progress-dashboard` | 프로젝트 진행을 FITogether Director Dashboard(스윔레인·4칩 요약)로 표시 |
| `qa-swarm` | 역할별 가상 사용자 군단으로 웹앱의 엣지 케이스·막다른 길·다중 사용자 마찰 탐색 |
| `remotion` | Remotion(React 기반)으로 프로그래밍 방식 영상 제작 시 애니메이션·오디오·구성 지침 |
| `skill-creator` | 새 Claude Code 스킬을 반복적으로 만들고 시험·개선 |
| `superpower` | 명세 → 구현 계획 → 시험 코드 순서를 강제하는 시니어 개발 워크플로 |
| `understand` | 대형 코드베이스를 지식 그래프로 스캔하고 구조 대시보드로 시각화 |
| `webapp-testing` | Playwright로 로컬 웹앱 기능 검증·UI 디버깅·스크린샷·브라우저 로그 확인 |
| `workflow-designer` | 도메인·시스템 이름만 주면 질문 → 조사 → 층별 워크플로 지도 작성 |

## 폴더

```
README.md        지금 상태 · 열린 안건 (이 파일)
decisions.md     결정 기록 — 언제 · 무엇을 · 왜. 뒤집을 때는 고치지 않고 새 줄로 추가
meetings/        미팅별 기록 (안건 · 정리된 방향 · 결정 · 할 일)
exports/         미팅에 쓴 PDF (Fitstack 게이트 증거로도 올림)
deck/            기획 덱 HTML 과 다시 만드는 스크립트 (deck/src)
mockups/         Dock 웹 화면 목업 (DataManager 스타일)
reference/       9/29 사전 검토 자료 (성공 기준 v2, CEO 브리프, 무선 추출 검토, KEE 감수)
assets/cell/     셀 X 외곽선 SVG (덱·목업에서 셀을 그릴 때 사용)
tests/           실기 시험 계획과 결과
npi/             Fitstack NPI 기준(단계 · 등급별 태스크 34개 · 83개 라이브러리)과 그것을 GitHub 로 옮기는 스크립트
docs/            운영 틀(working-model.md) · GitHub NPI 로드맵(roadmap.md) · 사용 가이드(how-to-work.md)
```

`.claude/`, `.github/workflows/`, `docs/system-layer/`, `templates/`, `tools/` 등은 회사 공용 템플릿(Template-repository)에서 따라온 것입니다. Claude 가 일할 때 쓰는 규칙·도구이니 지우지 마세요.

## 미팅 한 번의 흐름

1. **미팅 전** — 열린 이슈 목록이 곧 안건입니다. 실기 시험 결과는 해당 이슈에 댓글로 남깁니다.
2. **미팅 중** — `meetings/날짜.md` 에 결정과 할 일을 적습니다.
3. **미팅 후** — 결정된 이슈를 닫고 `decisions.md` 에 한 줄 추가 → 덱 수정 → PDF 를 `exports/` 에 → 같은 PDF 를 Fitstack 게이트 증거로 올림 → 슬랙에 요약 공유.

## 덱·목업 다시 만들기

```bash
cd deck/src && sh build.sh                                     # deck/smart-dock-slide-asis-tobe.html
python3 make_pdf.py ../../exports/SmartDock_기획_YYYY-MM-DD.pdf  # PDF (Playwright 필요)
cd mockups/web-mock && python3 build_mock.py                    # mockups/smart-dock-web-mock.html
```
