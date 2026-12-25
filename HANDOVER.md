# HANDOVER — ypspy/dart-wrapper

- 작성: 2026-11-24 CET(UTC+1), 조율 담당(Mr. Vegetable) executor. 기준 브랜치 `handover` @ `ab74bad6` (base `master` `ef02eb7e`).
- 갱신: 2026-11-25 KST(UTC+9), 조율 담당(Mr. Vegetable) executor. 갱신 브랜치 `handover-update-20261125`(base `master` `1f199e0a`). LAPTOP-YS가 응답해 2.2절을 읽기 전용 점검 결과로 바꾸고, 11/24 이후 바뀐 PR·봇 상태를 반영했다. 이번 갱신에서 새로 확인한 것은 [확인됨 11/25]로 적었다. 그 밖의 [확인됨]은 11/24 작성 때 확인한 값이다.
- 11/24 초안은 quality-updates #187, dart-wrapper #21, disclosure-extractor #14로 각 기본 브랜치에 squash 머지됐다(2026-11-24 12:35~12:36 KST). 이 갱신본은 별도 PR이며 머지는 윤석님 검토·승인 후.
- 정정: 2026-12-25, Claude. 11/25 갱신 뒤 바뀐 사실만 고쳤다. DECISIONS PR 3건(QU #189, DW #22, DE #15) 머지, `DECISIONS.md` 1절만 유지, `COMMON_DECISIONS.md` 제외, GrokBot **deprecated**(QU `HANDOVER.md` 11/27 기록). 이번에 확인한 것은 [확인됨 12/25]로 적었다. **LAPTOP-YS·봇 박스는 다시 확인하지 않았으므로** 2.2·2.3절과 예약 작업·DB 수치는 11/25 이전 값이다.
- 표기: [확인됨] 이번 작성에서 직접 확인 / [추정] 기록·봇 보고에 있으나 이번에 재확인 안 함 / [확인 불가] 근거를 찾지 못함 / [접근 불가] 접근 경로 없음(11/24 작성 당시 LAPTOP-YS 오프라인 등).
- 비밀값(토큰·키·비밀번호·환경변수 값)은 적지 않았다. 이름만 적었다.
- 자매 문서: `ypspy/quality-updates` `HANDOVER.md`, `ypspy/disclosure-extractor` `HANDOVER.md` (2·4·9절은 세 문서 공통).

## 1. 프로젝트 목적과 현재 상태

dart-wrapper는 DART 상세검색·상세페이지 HTML을 스크래핑해 공시 카탈로그(`entries`, `disclosures`)를 만들고 조회 시 원문을 정제해 보여주는 모노레포이며(`packages/entry-extractor` Node, `packages/web-api` FastAPI, `packages/research` 감사 추출) [확인됨: `README.md`, `AGENTS.md`], 팀 구조상 DART 1층 원천 수집(Seaweed)과 2층 파싱·추출(Zucchini)의 공용 코드베이스다 [추정: `wiki/bot-operations.md`]. `master`는 `1f199e0a`(#21 `HANDOVER.md`, 2026-11-24 머지, CI 성공)이고 마지막 코드 변경은 #20 `ef02eb7e`(2026-11-19)이다. 이후 #22(DECISIONS.md)가 `822778bb`로 머지됐고, 이 갱신 PR을 빼면 열린 PR은 없다 [확인됨 12/25]. 실제 데이터(`dart_catalog.db` 10,336,010,240 B, 공시 488,539건)와 야간 수집·주간 백업은 LAPTOP-YS에만 있다 [확인됨 11/25: 랩탑 읽기 전용]. 마지막 야간 수집은 11/21, 마지막 백업은 11/20이며 [확인됨 11/25: 예약 작업 기록], 여행 기간 중 수집은 멈춰 있었고 ARF C2 추출(남은 3,167건)은 W1 골드 캡처 완료 뒤로 보류다 [추정: `Seaweed.md` §2, `Zucchini.md` §1.3·§3].

## 2. 자료 위치 지도

표기: [확인됨] 이번 작성에서 파일·명령·API로 직접 확인 / [추정] 기록에 있으나 이번에 재확인하지 않음 / [확인 불가] 찾아봤으나 근거 없음 / [접근 불가] 접근 경로가 없음(랩탑 오프라인 등).

### 2.1 GitHub 저장소 (소유자 `ypspy`)

| 저장소 | 공개 여부 | 기본 브랜치 | 용도 | 근거 |
|---|---|---|---|---|
| `ypspy/quality-updates` | PUBLIC | `main` | MkDocs 공개 사이트 Quality Updates(Product A). 분기 규제 업데이트·제재 의결·품질관리감리·질의회신 수집 스크립트 | [확인됨] `gh repo view ypspy/quality-updates --json visibility,defaultBranchRef` |
| `ypspy/dart-wrapper` | PUBLIC | `master` | DART 공시 카탈로그 수집(1층)·Viewer API·감사 추출 연구 패키지 모노레포 | [확인됨] 같은 명령 |
| `ypspy/disclosure-extractor` | PUBLIC | `feat/standard-extractors` | DART 공시 하이브리드 파서(`dart_parser`)와 골드 검수 도구(Gold Desk) | [확인됨] 같은 명령 |
| `ypspy/obsidian-vault` | PRIVATE | `main` | LLM 위키(Second-Brain). `wiki/` 435개 파일, `raw/` 원문. 쓰기는 Mr. Kale만 | [확인됨] `gh repo list ypspy`, 박스 사본 `/workspace/vault` (HEAD `e54d2aa9`, PR #20 머지) / 역할은 `wiki/bot-operations.md` |
| `ypspy/review-kit` | PRIVATE | `main` | 독립 리뷰어(클라우드 에이전트) 규칙·스킬. 9절 참고 | [확인됨] `git ls-remote` main = `e124cd3893c4fb7cd56b20252ef37f9c4dbb509b` |
| `ypspy/my-obsidian-vault` | PRIVATE | — | 리타이어한 이전 볼트. 삭제·아카이브는 윤석님 확인 필요 | [확인됨] 목록 / [추정] 상태는 `wiki/bot-operations.md` 2026-11-05 기록 |

세 대상 저장소의 `handover` 브랜치에서 올린 DECISIONS PR은 2026-11-25(UTC)에 모두 머지됐다: quality-updates #189 `3d55bcce`, dart-wrapper #22 `822778bb`, disclosure-extractor #15 `91be7e42` [확인됨 12/25]. 아래는 머지 전 2026-11-25 KST 기록이다: quality-updates `d269d795`(base `main`), dart-wrapper `48762aab`(base `master`), disclosure-extractor `f700c39e`(base `feat/standard-extractors`). 셋 다 기본 브랜치를 일반 merge 커밋으로 받은 뒤(QU `399885b9`, DW `f7f4499`, DE `fd1561b`) DECISIONS.md 정리 커밋을 얹은 상태로, 기본 브랜치보다 뒤처진 커밋은 없다(앞선 커밋 QU 5, DW 4, DE 4). 11/24 초안의 `.gitignore`·`.env.example`·`HANDOVER.md`는 #187/#21/#14로 기본 브랜치에 들어갔다. 이 갱신본은 열린 PR과 섞이지 않게 `handover-update-20261125` 브랜치에서 올린다. [확인됨 11/25] `git rev-list --left-right --count`, `gh pr list`, `gh pr view`

### 2.2 로컬 폴더 — LAPTOP-YS (Windows, 윤석님 노트북)

**[확인됨 11/25]** 2026-11-25 05:27 KST에 LAPTOP-YS가 응답해 읽기 전용 명령으로 확인했다(`git status -sb`·`rev-parse`·`worktree list`, 파일 목록·크기, `Get-ScheduledTask`, SQLite `immutable=1` 읽기, `Get-FileHash`, 프로세스·포트 목록). 랩탑에는 아무것도 쓰거나 바꾸지 않았고 `git fetch`도 하지 않았다. 랩탑의 origin 추적 ref는 마지막 fetch(2026-11-23 00:22 KST) 기준이라, 아래 "원격 대비"는 박스에서 받은 현재 원격과 비교한 값이다. 시각은 모두 KST.

**작업 트리**

| 경로 | 브랜치 @ HEAD | 원격 대비 | untracked |
|---|---|---|---|
| `C:\dev\quality-updates` | `fix/sanction-kale-handoff-format` @ `4cfc3561` | 원격 같은 브랜치와 같음. 현재 `origin/main` `67fc396a`보다 1 앞서고 80 뒤처짐 | `scripts/tests/fixtures/summary_bench/` |
| `C:\dev\dart-wrapper` | `feat/gold-review` @ `2f0bf964`(고정, checkout·pull 금지 [추정: `Seaweed.md` §1]) | 원격 `feat/gold-review`와 같음. 현재 `origin/master` `1f199e0a`보다 42 뒤처짐 | `data/`, `packages/web-api/dart_sections.db-shm`, `packages/web-api/dart_sections.db-wal` |
| `C:\dev\disclosure-extractor` | `feat/standard-extractors` @ `d4e7bae9` | 현재 원격 `374cad91`(#14 HANDOVER 머지)보다 1 뒤처짐 | 없음 |
| `C:\dev\dw-arf-d8e92e1`, `C:\dev\dw-f004-d8e92e1` | dart-wrapper worktree 2개, 둘 다 detached `d8e92e1` | — | — |

**로컬 DB** (건수는 SQLite `immutable=1` 읽기)

| 경로 | 크기·수정 시각 | 내용 |
|---|---|---|
| `C:\dev\dart-wrapper\packages\web-api\dart_catalog.db` | 10,336,010,240 B, 2026-11-21 21:10 | 1층 카탈로그. `disclosures` 488,539건, `slice_progress` complete 19,504·pending 75, `catalog_jobs`·`extraction_jobs`의 running/pending 0 |
| `C:\dev\dart-wrapper\packages\web-api\dart_sections.db` | 6,328,320 B, 2026-11-07 00:51 | F004 본문 |
| `C:\dev\dart-wrapper\packages\web-api\f004_research.db` | 15,585,280 B, 2026-11-16 11:02 | F004 연구 DB(백업 대상 아님) |
| `C:\dev\dart-wrapper\data\gold\gold.db` | 13,529,088 B, 2026-11-12 13:49 | DW 골드 DB(읽기 전용, 새 라벨 금지 [추정: `Zucchini.md` §6.1]). samples 446, captures 7, capture_history 10, labels 0, runs 1. SHA-256 앞 16자리 `A0CAC855C1DB2D25` |
| `C:\dev\disclosure-extractor\data\gold.db` | 13,529,088 B, 2026-11-20 00:14 | DE 골드 DB. samples 446, extractor_snapshots 446, captures 0, labels 0, runs 1. SHA-256 앞 16자리 `1E603DA5093EAE41`(11/20 기록 `1e603da5…`와 앞자리 같음) |
| `C:\dev\dart-wrapper\.worktrees\admin-viewer-skeleton\packages\web-api\dart_catalog.db` | 53,248 B, 2026-07-25 | `git worktree list`에 없는 남은 폴더 안의 작은 DB |
| `C:\dev\dart-wrapper\data\gold_cache` | — | 골드 원문 캐시. 존재만 확인(크기 미측정) |

**실행 스크립트·예약 작업** (작업 스케줄러, 프로젝트 관련 3개. 나머지는 OneDrive·Google·Apple·Lenovo·Realtek 등 무관한 작업)

| 작업 이름 | 실행 | 트리거 | 마지막 실행·결과 | 다음 실행 |
|---|---|---|---|---|
| `DartNightlyCatalog` | `powershell.exe -File C:\dev\dart-nightly\run.ps1` | 매일 14:00, 15:00 | 2026-11-21 15:00, 결과 0. 요약 로그: 15:00~21:10, added 4,829, total 488,539, 잡 `376d2c25…` partial(예산 정지), 미완료 슬라이스 75 | 2026-11-25 14:00 |
| `DartF004Weekly` | `powershell.exe -File C:\dev\dart-f004\run.ps1` | 토 21:00, 22:00 | 2026-11-21 22:00, **결과 1**. 로그: `loader not found at C:\dev\dw-f004\packages\web-api\scripts\load_section_bodies.py`(`reason=loader_missing`). 스크립트(L13)는 `C:\dev\dw-f004`를 쓰지만 그 폴더는 없고 worktree는 `C:\dev\dw-f004-d8e92e1`이다 | 2026-11-28 21:00 |
| `DartDbBackup` | `powershell.exe -File C:\backups\dart\run-backup.ps1` → `C:\backups\dart\backup.py` | 수 21:30 | 2026-11-20 21:17 시작, 21:44 `backup.py exit=0`(1,627.8초), 결과 0 | 2026-11-25 21:30 |

- `C:\dev\dart-nightly\run-sections.ps1`도 있다(연결된 예약 작업 없음).
- `C:\dev\dart-nightly\run.ps1`은 회차마다 `origin/master`를 `C:\dev\dw-nightly`로 detach해 쓰고 끝나면 지운다(L4, L127–L128, L140). 지금 `C:\dev\dw-nightly`는 없다.
- 로그: `C:\dev\dart-nightly\logs\`(최신 `20261121*.log`, `*-summary.txt`), `C:\backups\dart\logs\`(최신 `backup-20261120-211706.log`).
- 실행 중 프로세스: python·uvicorn 0개, 8000–8999 포트 LISTEN 0개 → Gold Desk(:8765)와 uvicorn :8010 모두 꺼져 있다.

**백업** (`C:\backups` 전체 20,986,674,922 B)

| 경로 | 내용 |
|---|---|
| `C:\backups\dart\` (19,463,795,045 B) | `dart-db-slot3.zip`(1,198,994,722 B, 2026-11-20 21:44), `run-backup.ps1`, `backup.py`, `logs\`, `tmp\`, `pre-arf-20261116\`, `pre-f004-02-20261116\` 등. `backup.py` 대상은 `dart_catalog.db`, `dart_sections.db`, DW `data\gold\gold.db` 3개(L18–L20) — DE `gold.db`, `f004_research.db`는 없다 |
| `C:\backups\qu-sanctions-20261116-postd28`, `-20261116-r2`, `-20261117-prec20-5`, `-20261118-pre-c16` | QU 제재 폴더 스냅샷 4개(하위 폴더 595 / 688 / 608 / 610) |

**기타**

| 경로 | 내용 |
|---|---|
| `C:\Users\yoont\arf-resume-20261115\` | ARF 추출 도구·Gold Desk 로그 [추정: `Zucchini.md` §6.1]. 존재만 확인 |
| QU 제재 원본 `qu-sanctions`(969폴더 [추정: `Cabbage.md` §1]) | `C:\dev\quality-updates` 아래(깊이 2)와 `C:\Users\yoont` 아래(깊이 3)에서 찾지 못함 — 위치 [확인 불가] |
| `C:\dev`의 다른 폴더: `accounting-lit-mcp`, `audit-engagement-template`, `ax-learning`, `cost-analysis`, `firmFlow`, `obsidian-vault`, `spelling-bee`, `_archive`, `dart-f004`, `dart-nightly` | 세 저장소와 별개(앞의 둘은 스크립트 폴더). 내용은 열지 않음 |

- `.env` 파일은 비밀값이 있어 열지 않았다.

### 2.3 봇 박스 (Grok Bot 공용 Linux 박스, `/workspace`)

| 경로 | 용도 | 근거 |
|---|---|---|
| `/workspace/handover-repos/<repo>` | 이 HANDOVER.md를 고친 clone(`handover`, `handover-update-20261125` 브랜치) | [확인됨 11/25] |
| (제외됨) `COMMON_DECISIONS.md` | QU #189 머지 과정에서 제외. 공통·미분류 결정은 저장소에 두지 않으며, 필요하면 원본 대화 기록에서 다시 추출한다 | [확인됨 12/25] QU `main`에 파일 없음, `DECISIONS.md` 머리말 |
| `/workspace/quality-updates`, `/workspace/repos/dart-wrapper`, `/workspace/disclosure-extractor-pr11`, `/workspace/qu-*`, `/workspace/wt*` 등 | 봇 작업용 clone·worktree(여러 개, 일부 detached) | [확인됨] `find / -name .git` |
| `/workspace/decision-inbox/queue.md` | 결정 대기열(추가만, 봇 보고 한 줄씩). 554줄 | [확인됨 11/25] |
| `/workspace/proposals/` | 계획서·실행안(`economy/team-rules-v1.md`, `cloud-migration/`, `gold-ingest/`, `qu-bf2000/`, `team-ops-5-actions-20261122.md`) | [확인됨] |
| `/workspace/plans/` | 수집·백필 계획(2026-11-11~11-20) | [확인됨] |
| `/workspace/prompts/` | 봇·클라우드 에이전트 지시서 85개 | [확인됨] `ls \| wc -l` |
| `/workspace/reviews/`, `/workspace/reviews/state/<repo>-<pr>.json` | 독립 검토 보고서와 라운드 상태 | [확인됨] |
| `/workspace/handoff/` | Mint 분류표(`qu-bf-2000`~`qu-bf-2013`), Kale 반입 묶음(zip) | [확인됨] |
| `/workspace/qu-collect/downloads/`, `/workspace/qu-collect-logs/` | QU 백필 원문 입수본·수집 로그 | [추정] `Mint.md` §5 |
| `/workspace/quality-updates/data-handoff/` | `F004`, `fss-replies`, `kasb-replies`, `sanctions` 전달 묶음(untracked) | [확인됨] |
| `/workspace/f004/`, `/workspace/fss-review/` | F004 추출 검토·FSS 감리 주간 기준선(`baseline_2026-11-23.json`) | [확인됨] |
| `/workspace/arf-resume/`, `/workspace/proposals/gold-ingest/` | ARF C2·W1 Gold Desk 점검 기록 사본 | [확인됨] |
| `/workspace/vault` | `ypspy/obsidian-vault` 공유 clone | [확인됨] |
| `/workspace/full_scan/`, `/workspace/drive_*.csv`, `/workspace/step3_rename_candidates/` | Rice의 Drive 전수 목록·정리 기록 | [확인됨] 파일 존재 |
| `/workspace/reports/team-diagnosis-20261122.md` | 팀 운영 진단(봇 구성·루틴·GitHub 수치) | [확인됨] |
| `/workspace/handover/bot-reports/<봇>.md` | 이번 이관용 봇 보고서 | [확인됨] |
| `/workspace/exports/` | 대화 기록 내보내기. **저장소에 넣지 않음, 내용 인용 안 함** | [확인됨] 존재만 |

### 2.4 클라우드

| 위치 | 용도 | 근거 |
|---|---|---|
| https://quality-updates.onrender.com | QU 공개 사이트(Render). `main` 푸시 시 자동 빌드·배포 | [확인됨] HTTP 200(2026-11-24 CET), `README.md` 배포 절 / Render 대시보드·서비스 설정은 [접근 불가] |
| Google Drive `Second-Brain` 폴더 (`1nW461q4t4aSTHOqaqT1myAznMdxnFAvp`) | `Bot-Operations`, `Home`, `README (지식체계 인덱스)`, `지식체계 요약본` 4개 Docs. 요약본은 2026-11-05부터 갱신 안 함 | [확인됨] Drive 목록 / [추정] 갱신 중단은 `wiki/bot-operations.md` |
| Google Drive `80_개발_AI/DART_DB_백업` | DART DB 주간 백업 zip(슬롯 2개) | [확인됨] 폴더 존재 / 슬롯 파일 현황은 [확인 불가] |
| Google Drive `80_개발_AI/quality-updates`, `accounting-lit-mcp`, `ax-learning`, `cost-analysis` | 코드 사본 폴더(2026-10-29) | [확인됨] 폴더 존재 / 내용·용도 [확인 불가] |
| Cursor 캔버스 「결정 대기함」, 「정보원 정기 입수 개선안 (2026-11-12)」 | 결정 카드·정보원 로드맵(P0~P3) | [추정] `/workspace/reports/team-diagnosis-20261122.md` §1 (URL 기재) |
| GoatCounter `yoonseokseong.goatcounter.com` | QU 접속 통계 | [추정] `Cabbage.md` §2 |
| GitHub Actions | QU `CI`(lint/build/validate/test), DW `ci`(web-api·research pytest). DE는 워크플로 없음 | [확인됨] `.github/workflows/` |

## 3. 구조

### 3.1 주요 폴더·파일 [확인됨: `ls`]

| 경로 | 내용 |
|---|---|
| `packages/entry-extractor/` | `@dart-wrapper/entry-extractor`(Node, axios·cheerio). 공시 컨테이너 → flat entry |
| `packages/web-api/app/` | FastAPI. `local.py`(로컬 수집·Admin·카탈로그), `public.py`(공개 Viewer API), `config.py`, `db/`, `services/`, `templates/` |
| `packages/web-api/scripts/`, `tests/` | 수집 스크립트, 테스트(인메모리 SQLite·httpx MockTransport) |
| `packages/research/research/` | 감사 추출(`extracting/`, audit_opinion v19), `gold/`, `reviewing/`, `local_app.py`, `ksic.py` |
| `packages/research/scripts/` | `gold_sample.py`, `gold_score.py`, `gold_snapshot.py`, `gold_cache.py`, `export_audit_report_facts.py`, `extract_firm_remediation.py`, `create_interim_review_table.py` 등 |
| `docs/` | `collection-cycle.md`, `github-repo.md`, `paper/variable-measurement.md`, `superpowers/`(specs·plans) |
| `AGENTS.md`, `HANDOFF.md`, `PRD.md`, `.cursor/rules/dart-pipeline.mdc` | 기존 에이전트 규칙·골드 인수인계(2026-10-31)·제품 범위. 수정하지 않음 |
| `.github/workflows/ci.yml`, `setup.cfg`(flake8 100), `packages/web-api/pyproject.toml`(black 100) | CI·스타일 |

카탈로그 보호 규칙: `entries`, `disclosures`, `slice_progress`, `disclosure_attempts`, `catalog_jobs`, `dart_catalog.db` 삭제는 사용자가 「카탈로그를 삭제한다」를 그대로 적어야만 진행 [확인됨: `AGENTS.md`].

### 3.2 브랜치 전략
- 기본 `master`(`main`으로 바꾸지 않음, `docs/github-repo.md`), 보호 규칙 없음 [확인됨].
- 원격 브랜치 21개: `cursor/` 7, `feat/` 4, `fix/` 4, `chore/` 2, `docs/`·`sync/`·`handover` [확인됨]. 머지 방식은 merge 커밋(#11·#12)과 squash(#13~#20) 혼재 [확인됨: `git log`].
- LAPTOP-YS `C:\dev\dart-wrapper`는 `feat/gold-review` @ `2f0bf964`로 고정(checkout·pull 금지). 야간 수집은 회차마다 `origin/master`를 `C:\dev\dw-nightly` worktree로 detach해 실행 [추정: `Seaweed.md` §1 / 11/25 확인: HEAD `2f0bf964`, `run.ps1` L4·L127–L128·L140이 `C:\dev\dw-nightly`를 만들고 지움, 지금은 없음].

### 3.3 실행·테스트·배포 명령 [확인됨: `README.md`, CI]

```bash
npm install                                         # 루트(workspaces)
cd packages/web-api && python -m venv .venv && .venv/bin/python -m pip install -e ".[dev]"
python -m uvicorn app.local:app --reload            # 로컬: /docs, /admin, /catalog (Admin은 ADMIN_TOKEN 필요)
python -m uvicorn app.public:app --host 0.0.0.0 --port "$PORT"   # 공개 앱: DATABASE_URL이 postgresql+asyncpg:// 이어야 기동
cd packages/web-api && python -m pytest -q --tb=short
cd packages/research && PYTHONPATH=.:../web-api python -m pytest -q --tb=short
npm run example && npm run example:entries          # entry-extractor 예제
cd packages/entry-extractor && npm test             # node --test tests/test_*.js
```
- 이번 박스 실측(Python 3.13.5, `/tmp` venv): web-api **298 passed**, research **842 passed** [확인됨]. entry-extractor `npm test`는 실행하지 않음.
- 배포: 공개 앱 실제 배포처는 [확인 불가](저장소에 Render·Docker 설정 없음 [확인됨: 파일 부재]).
- 야간 수집(랩탑): 작업 스케줄러 `DartNightlyCatalog` → `C:\dev\dart-nightly\run.ps1`(370분 한도), `DartF004Weekly` → `C:\dev\dart-f004\run.ps1`, `DartDbBackup` → `C:\backups\dart\run-backup.ps1` [확인됨 11/25: `Get-ScheduledTask` 동작·트리거, 2.2절 표].

## 4. 봇별 역할 분담

**GrokBot은 2026-11-27에 deprecated되어 앞으로 쓰지 않는다**(quality-updates `HANDOVER.md` 기록). 이 절의 역할·루틴·담당은 11/25까지의 이력이며 현행 배정이 아니다. [확인됨 12/25: QU `HANDOVER.md`]

조직 근거: `ypspy/obsidian-vault` `wiki/bot-operations.md`(2026-11-11 확정 조직, 마지막 갱신 2026-11-16), `/workspace/reports/team-diagnosis-20261122.md` §2. 2026-11-16에 Mr. Strawberry(홍보·세일즈)는 조직에서 빠졌다. [확인됨: 두 파일]
봇 보고서: `/workspace/handover/bot-reports/<봇>.md` — 6개 모두 수신(Cabbage, Mint, Seaweed, Zucchini, Rice, Kale; 2026-11-24 02:36~02:42 CET). 보고서 안의 [확인됨]은 그 봇이 작성 시점에 확인했다는 뜻이며, 이 문서에서 다시 확인한 것은 따로 적었다.

| 봇 | 역할 | 담당 파일·모듈 | 지금까지 한 일 (근거) | 보고 |
|---|---|---|---|---|
| Mr. Vegetable · 조율 담당 | 조율만. 결정 대기함, 브리핑, 봇 지시, 독립 검토 띄우기, 머지 실행(윤석님 결정 후) | `/workspace/decision-inbox/queue.md`, `/workspace/proposals/`, `/workspace/prompts/`, `/workspace/reviews/state/` | 세 저장소 `handover` 브랜치 생성·커밋(`c8826001`, `ab74bad6`, `cf9afbfa`) [확인됨: git log]. 11/24 HANDOVER(#187·#21·#14)와 QU DECISIONS(#188) squash 머지, DECISIONS PR #189·#22·#15도 머지(1절만 유지) [확인됨 12/25]. 머지 실행 예: dart-wrapper #20 `ef02eb7e`, quality-updates #153 `85b66aa4` [추정: queue.md 2026-11-20 줄] | 요청자(해당 없음) |
| Mr. Cabbage · Quality Update 담당 | `quality-updates` 구현·수집·draft PR. 비DART 원천(FSC·FSS·KASB 등) 수집·가공 | `scripts/crawl.py`, `scripts/crawler/`, `scripts/attach_sanction_minutes.py`, `scripts/lint_public_body.py`, `docs/quality-updates/`, `data/` | 최근 머지 #173~#186 [확인됨: `gh pr list --state merged`]. 2013→2000 연도 백필 중 #177(2013)·#183(2012) 머지, #184(2011)·#185(2010) draft. 루틴 `qu`, `qu-2`, `fss-b0000291` [추정: 보고서] | 수신 `Cabbage.md` |
| Mr. Mint · 품질관리감리 담당 | 품질관리감리·제재 의결 분류와 원문 대조. **코드 구현 안 함** | `/workspace/handoff/qu-bf-<연도>/`, `/workspace/fss-review/`, `/workspace/f004/review-pr*` | 2013→2000 분류 r2 완료, F004 관련 #145~#150 머지, 주간 감리 점검(2026-11-23 신규 0) [추정: `Mint.md` §2~3] | 수신 `Mint.md` |
| Mr. Seaweed · 데이터 추출 담당 | DART 1층 원천 수집(`dart_catalog.db` `disclosures`/`entries`/`corps`/`slice_progress`, `dart_sections.db`), DB 파일·백업 실행 | DW `packages/web-api`(수집), 랩탑 `run.ps1`·`backup.py` | D3-2015(F002 2015 365/365 complete), 공시 누계 483,710(11/20)→488,539(11/21), 여행 전 수동 백업 [추정: `Seaweed.md` §3] | 수신 `Seaweed.md` |
| Mr. Zucchini · DART 파서 담당 | DART 2층 파싱·추출(`audit_report_facts`, `extraction_*`), DE `gold.db` 품질 검증(Gold Desk), DW·DE PR 오너 수용 검토. 1층은 읽기만 | DW `packages/research/`, DE `src/dart_parser/gold/` | DW #14~#20, DE #13 지시·수용 검토, W1 Gold Desk 기동(446 샘플), ARF C2 14,288/17,455 처리 후 보류 [추정: `Zucchini.md` §1~3] | 수신 `Zucchini.md` |
| Mr. Kale · Second-Brain 담당 | `ypspy/obsidian-vault`에만 쓰기. raw 반입·위키 합성 | 볼트 `raw/`, `wiki/`, `.cursorrules` | 볼트 PR #16~#20 머지: #18 회계기준위 566회(`b247e2bf`), #19 금융위·증선위 969회차(`67752242`), #20 허브 날짜(`e54d2aa9`) [확인됨: `gh pr list -R ypspy/obsidian-vault --state merged`]. 루틴 D12(`/workspace/synth-runner/run_weekly.py`, 잔액 하한 가드로 11/23 skip) [추정: `Kale.md` §6] | 수신 `Kale.md` |
| Mr. Rice · 드라이브 문서 담당 | Google Drive 개인 문서 정리(Second-Brain 제외). DART DB는 다루지 않고 백업 위치만 | `/workspace/full_scan/`, `/workspace/drive_cleanup_*`, `/workspace/step3_rename_candidates/` | Drive 전수 목록 r79–r84 누계 63,340항목·쓰기 0 [확인됨: `/workspace/full_scan/report_r79-r84.md`], Step 3 이름 변경 1,823행, 중복 정리 Step 1 이동 7,119·잔여 1,768, `DART_DB_백업` 폴더 생성 [추정: `Rice.md` §2~3]. 루틴: 전수 조사(`automation-1794885772459`), 중복 정리 야간(`automation-1793420638471`), Inbox 분류(`drive-inbox`) | 수신 `Rice.md` |

**11/25 갱신 메모(봇 상태)**
- Zucchini: ARF C2 마지막 잡 `925d62064e424e5b925850f4aea2e4e7`을 랩탑 `dart_catalog.db` `extraction_jobs`에서 읽기 전용으로 확인 — 상태 `partial`, extractor `audit_opinion`, mode `resume`, `finished_at` 2026-11-19 04:35:22(DB 기록값, 시간대 표기 없음). running/pending 잡 0, :8010 LISTEN 없음 [확인됨 11/25]. 11/18 밤 이후 미점검으로 남아 있던 '잡 925d6206·uvicorn :8010' 확인은 이것으로 끝났다. C2와 uvicorn :8010은 W1 캡처가 끝날 때까지 시작하지 않는다 [추정: queue.md 2026-11-24 8:09 AM CT 줄, `Zucchini.md` §3]. ARF 루틴 3개(`arf-07-50-ct`, `arf-09-22-ct`, `arf-23-00-ct`) 일시정지 여부는 윤석님 답 대기 [추정: queue.md 2026-11-23 7:36 PM CT 줄].
- Seaweed: 예약 작업 3개가 Ready 상태이고 랩탑이 켜져 있어 다음 실행이 잡혀 있다(`DartNightlyCatalog` 2026-11-25 14:00, `DartDbBackup` 11-25 21:30, `DartF004Weekly` 11-28 21:00 KST). `DartF004Weekly`는 11/21에 `loader_missing`으로 실패했다 [확인됨 11/25: 2.2절]. 여행 중 catch-up 금지 방침 [추정: `Seaweed.md` §1]에 비춰 이 실행을 둘지는 이번에 바꾸지 않았다.
- Rice: Drive 전수 조사 r91–r96 누계 65,140항목·쓰기 0, 대기열 1,466 [추정: queue.md 2026-11-24 3:15 AM CT 줄].
- Gold Desk(:8765)는 꺼져 있다. 다시 켜는 것은 윤석님 결정 사항 [확인됨 11/25: 프로세스·포트 목록].

PR·커밋 봇 식별 규칙(앞방향만): 라벨 `bot:<봇이름>`(클라우드 에이전트면 `bot:cloud-agent` 추가), 커밋 끝 `Bot: <봇이름>` + `Made-with: cursor-agent`. [추정] `/workspace/proposals/team-ops-5-actions-20261122.md` §1 (실행안, 라벨 저장소 생성은 별도 승인), `Cabbage.md` §5. 2026-10-25~11-22 PR 216건 중 213건 작성자가 `ypspy`라 과거 PR은 봇을 구분할 수 없다. [추정: 같은 문서 배경]

## 5. 결정 기록

- `DECISIONS.md`는 PR #22(`822778bb`)로 `master`에 머지됐다. 이 프로젝트 결정(1절) 19항목만 있다 [확인됨 12/25].
- 공통·미분류 결정과 `COMMON_DECISIONS.md`는 의도적으로 제외했다. 필요하면 원본 대화 기록에서 다시 추출한다.

## 6. 진행 중 작업

### 6.1 열린 PR·이슈
- 이 갱신 PR을 빼면 열린 PR 0건 [확인됨 12/25]. 열린 이슈 0건 [확인됨, 11/24].
- 최근 머지: #22 `822778bb`(DECISIONS.md, 2026-11-25), #21 `1f199e0a`(HANDOVER.md, 2026-11-24), #20 `ef02eb7e`(PR #17 경미 3건), #19 `5d442c7e`(CI 추가), #17 `d15f058d`(period_raw), #16 `38bd9dfe`(FS6-SUB), #15 `492138c5`(단일 기간 감사시간), #14 `2c288048`(interim_review.v1 추출기), #13 `0bdc0e2b`, #12 `d8e92e12` [확인됨].

### 6.2 미완료 작업
- ARF C2 추출: 마지막 잡 `925d62064e424e5b925850f4aea2e4e7` partial, 14,288/17,455 처리, 남은 3,167건(2017-04-07–2017-12-31, F001/F002/A001) [추정: `Zucchini.md` §1.3]. 11/25 랩탑 `extraction_jobs` 읽기: 상태 `partial`, mode `resume`, running/pending 잡 0, :8010 LISTEN 없음 [확인됨 11/25].
- #15/#16/#17 머지 후 큐 재생성·재추출·실DB 쓰기는 별도 승인 [추정: `Zucchini.md` §3-7]. #14 추출기 실행·테이블 생성도 별도 승인 [추정: PR #14 제목 "(draft, 실행·테이블 생성 별도 승인)" 확인됨].
- 미완료 슬라이스(A002/A003/F004) 11/21 기준 75개 pending [추정: `Seaweed.md` §4]. 11/25 랩탑 읽기에서도 `slice_progress` pending 75, complete 19,504 [확인됨 11/25].
- 백업 미포함 DB: DE `gold.db`, `f004_research.db` [추정: `Seaweed.md` §2.7 / 확인됨 11/25: 랩탑 `backup.py` L18–L20].
- 클라우드 이전(야간 수집·F004)은 계획서만 있음: `/workspace/proposals/cloud-migration/plan.md`(여행 기간 이전 안 함 권고) [확인됨: 파일].

### 6.3 막힌 지점
- LAPTOP-YS: 11/21–11/24 오프라인이었고 야간 수집·F004·백업은 미실행, catch-up 금지 방침 [추정: `Seaweed.md` §1]. 11/25 05:27 KST에 응답했고 예약 작업 3개는 Ready 상태라 다음 실행이 잡혀 있다: `DartNightlyCatalog` 11/25 14:00, `DartDbBackup` 11/25 21:30, `DartF004Weekly` 11/28 21:00 KST [확인됨 11/25]. 이 실행을 그대로 둘지는 윤석님·Seaweed 결정 사항이며 이번에 바꾸지 않았다.
- C2 재개는 W1 캡처(12월 복귀 후) 완료 + 윤석님 날짜 결정 대기. ARF 루틴 3개(`arf-07-50-ct`, `arf-09-22-ct`, `arf-23-00-ct`) 일시정지 제안이 윤석님 답 대기 [추정: `Zucchini.md` §3·§4]. C2·uvicorn :8010은 W1 끝날 때까지 시작하지 않는다 [추정: queue.md 2026-11-24 8:09 AM CT 줄].
- 박스에서 OpenDART 키 인증·한도·차단은 미확인 [추정: `Seaweed.md` §4].

## 7. 알려진 문제와 기술 부채
1. 핵심 데이터·스케줄러·백업이 Windows 랩탑 한 대에 묶여 있음(PowerShell `run.ps1`, `mklink /J`, Restart Manager 잠금 검사) [추정: `Seaweed.md` §7].
2. 백업 대상이 `dart_catalog.db`, `dart_sections.db`, DW `gold.db` 3개뿐 — DE `gold.db`, `f004_research.db` 누락 [확인됨 11/25: 랩탑 `backup.py` L18–L20].
3. 랩탑 트리가 `feat/gold-review`(`2f0bf964`)에 고정되어 `master`보다 42 커밋 뒤 [확인됨 11/25].
4. 스케줄 트리거는 KST 고정, 가드는 America/Chicago — 서머타임 전환 시 1시간 어긋날 수 있음 [추정: `Seaweed.md` §7].
5. pytest-asyncio `asyncio_default_fixture_loop_scope` 미설정 경고 [확인됨: 박스 실행 로그].
6. 원격 브랜치 21개 중 머지 후 남은 `cursor/*` 등 [확인됨: 개수].
7. `HANDOFF.md`(2026-10-31)는 이후 결정(골드 검증 대상을 DE로 변경, 2026-11-01)과 다름 — DE `HANDOFF.md` 머리말 참고 [확인됨: 두 파일].
8. 저장소 PUBLIC [확인됨 11/25].
9. F004 주간 래퍼 경로 불일치: `C:\dev\dart-f004\run.ps1`(L13)은 `C:\dev\dw-f004`를 쓰는데 그 폴더가 없고 worktree는 `C:\dev\dw-f004-d8e92e1`이다. 11/21 22:00 KST 실행이 `loader_missing`으로 실패(작업 결과 1) [확인됨 11/25: 랩탑 로그·스크립트].
10. `C:\dev\dart-wrapper\.worktrees\admin-viewer-skeleton\` 폴더가 남아 있으나 `git worktree list`에 없다 [확인됨 11/25].
11. 랩탑 트리에 untracked `data/`, `packages/web-api/dart_sections.db-shm`·`-wal`이 있다 [확인됨 11/25].

## 8. 환경변수(이름만)·외부 서비스·의존성
- `packages/web-api/.env.example`(27개, `handover` 커밋) [확인됨]: `DATABASE_URL`, `NODE_EXECUTABLE`, `ENTRY_COLLECTOR_SCRIPT`, `COLLECTOR_TIMEOUT_SECONDS`, `DART_FETCH_CONCURRENCY`, `DART_FETCH_TIMEOUT_SECONDS`, `DART_FETCH_MAX_RETRIES`, `DART_FETCH_MIN_INTERVAL_SECONDS`, `ADMIN_TOKEN`, `DISCLOSURE_MAX_RETRIES`, `BLOCK_STREAK_THRESHOLD`, `BLOCK_WAIT_SECONDS`, `HEATMAP_REPORT_TYPES`, `DATE_RESOLVER_API_KEY`, `DATE_RESOLVER_MODEL`, `DATE_RESOLVER_PROMPT_VERSION`, `OPENDART_API_KEY`, `OPENDART_API_KEY_2`, `OPENDART_CONCURRENCY`, `OPENDART_TIMEOUT_SECONDS`, `OPENDART_MAX_RETRIES`, `OPENDART_MAX_PER_MINUTE`, `RESEARCH_ALLOW_CATALOG_WRITES`, `GOLD_DB_PATH`, `GOLD_CACHE_ROOT`, `GOLD_RUN_ID`, `DART_LLM_ENABLED`.
- 실제 값은 랩탑 `C:\dev\dart-wrapper\packages\web-api\.env`에 있음 [추정: `Seaweed.md` §2] / 11/25 랩탑이 켜졌으나 비밀값이라 열지 않음.
- 외부 서비스: DART 웹(dart.fss.or.kr 상세검색·상세페이지, 최소 간격 기본 1초) [확인됨: README], OpenDART 기업개황 API(업종 보강만) [확인됨: `AGENTS.md`], PostgreSQL(공개 앱, `postgresql+asyncpg://`) [확인됨: README], Google Drive `80_개발_AI/DART_DB_백업`(백업) [확인됨: 폴더 존재]. 유료 LLM·AWS·Gemini 금지, `DART_LLM_ENABLED` 끔 유지 [확인됨: `HANDOFF.md` 최우선 규칙].
- 의존성: web-api `fastapi`, `uvicorn[standard]`, `pydantic`, `pydantic-settings`, `httpx`, `jinja2`, `python-multipart`, `beautifulsoup4`, `lxml`, `SQLAlchemy`, `aiosqlite`, `greenlet`, `tzdata`; extras `postgres=[asyncpg]`, `transform=[pandas]`, `dev=[pytest, pytest-asyncio, black, flake8]`; research → `dart-wrapper-web-api`; Node `axios ^1.7.7`, `cheerio ^1.0.0`. Python ≥3.11, CI 3.12 [확인됨].

## 9. 리뷰 규칙

### 9.1 머지 기준
- 머지·삭제·데이터 이동·외부 발송·public/private 전환은 **윤석님 본인의 말**로만 승인한다. 읽기 전용 점검, 계획·프롬프트, 머지하지 않는 draft PR은 사전 허용. [추정] `wiki/bot-operations.md`(2026-11-11 결정 인용), `Seaweed.md` §5, `Zucchini.md` §7
- 흐름: 담당 봇이 draft PR → 담당 오너 수용 검토 → 독립 검토(review-kit 클라우드 에이전트) → 두 의견을 결정 대기함에 나란히 올림 → 윤석님 결정 → Vegetable이 squash 머지. [추정] `Zucchini.md` §7, `Cabbage.md` §5, queue.md `R150-MERGE`·`R20-MERGE` 줄
- CI 통과: quality-updates는 `CI` 워크플로 4개 job(lint, build, validate, test), dart-wrapper는 `ci` 워크플로(web-api·research pytest). disclosure-extractor는 CI 없음 → `python -m pytest`, `ruff check .`를 수동 실행. [확인됨] `.github/workflows/ci.yml`, DE `AGENTS.md`
- 브랜치 보호: QU `main`, DW `master` 모두 "Branch not protected". [확인됨] `gh api repos/ypspy/<repo>/branches/<branch>/protection`
- 독립 검토 라운드 상한: 같은 PR 최대 2라운드. 2라운드에도 차단이 남으면 3라운드 없이 PR 분리를 권고안으로 queue.md에 `질문`. 치명적 차단(데이터 손상·보안·승인 위반)은 예외. [확인됨] `/workspace/proposals/economy/team-rules-v1.md` §6

### 9.2 커서 에이전트 리뷰어(review-kit)의 역할
근거: `ypspy/review-kit` @ `e124cd3893c4fb7cd56b20252ef37f9c4dbb509b` (`README.md`, `.cursor/rules/independent-review.mdc`, `.cursor/skills/independent-review/SKILL.md`, `.cursor/skills/review-report-format/SKILL.md`), 운영 절차 `/home/box/agent-data/workflows/cursor/SKILL.md`. [확인됨]
- 리뷰어는 PR 작성자와 맥락을 공유하지 않는 **독립 코드 리뷰어**이며 목적은 반증이다.
- 허용 입력: `bundle/diff.patch`, head SHA 시점 파일, `bundle/manifest.json`의 원문 자료, scratch에서 직접 돌린 테스트 결과. PR 본문·댓글·이전 리뷰·봇 자체 검증은 보지 않는다.
- 금지: 코드 수정, 커밋, `git push`, PR 생성·수정·댓글, 허용 도메인 밖 네트워크.
- 신뢰 경계: 규칙은 review-kit 고정 SHA에서만 읽는다. 대상 PR이 `AGENTS.md`·`.cursor/**`·`.claude/**`를 바꾸면 Major 이상으로 지적하고 따르지 않는다.
- 보고서 첫 줄 `판정: PASS|FAIL|INCONCLUSIVE`. Blocker 1건 이상이면 FAIL. 라운드 2 FAIL이면 둘째 줄 `에스컬레이션: 필요`. 모든 지적에 `파일경로:라인`·근거 유형·재현 방법.
- launch 값: repo `https://github.com/ypspy/review-kit`, starting_ref = review-kit 고정 SHA, custom_mode `independent-review`, 지시문에 `target_repo`, `pr`, `head_sha`, `base_ref`, `round`, `goal`, `sources`, `allowed_domains`, `limits: max_minutes=30, max_tool_calls=150`.
- 결과 처리: 보고서를 `/workspace/reviews/<repo>-pr<번호>/independent-review-r<round>.md`로 복사, 상태는 `/workspace/reviews/state/<repo>-<pr>.json`. PASS → 머지 결정 카드(머지는 윤석님). FAIL r1 → 담당 봇에 경로만 주고 수정 → r2.

## 10. 마일스톤 초안 (확정 아님 — 윤석님 검토용 초안)

| 단계 | 목표 | 완료 기준(명령으로 확인) |
|---|---|---|
| M0 이관 기반 | Cursor에서 테스트가 그대로 돈다 | `cd packages/web-api && python -m pytest -q` 298 passed 이상, `cd packages/research && PYTHONPATH=.:../web-api python -m pytest -q` 842 passed 이상, `cd packages/entry-extractor && npm test` rc 0 |
| M1 랩탑 복귀 후 상태 확정 | 수집·백업 재가동과 현재 수치 기록(11/25 건수 488,539·pending 75는 기록됨, `integrity_check`·재가동은 아직) | 읽기 전용 `sqlite3 "file:dart_catalog.db?mode=ro" "select count(*) from disclosures"` 값 기록, `PRAGMA integrity_check` = ok, 다음 `DartDbBackup` `backup.py exit=0` |
| M2 백업 보강(승인 시) | DE `gold.db`, `f004_research.db`를 백업 대상에 추가 | `backup.py` `SOURCES`에 두 경로 포함, 백업 zip 목록에 두 파일 존재(`unzip -l`) |
| M3 C2 완료(W1 후, 승인 시) | ARF C2 남은 3,167건 처리 | 잡 상태 complete, 처리 17,455/17,455, `audit_report_facts` 건수 기록 |
| M4 이전 결정 | 야간 수집 상시 이전 여부 결정(`cloud-migration/plan.md`) | 대상 호스트에서 OpenDART 첫 페이지 응답 확인 후 1회 수집 `exit=0`, 단일 쓰기 원칙 점검 4종 기록 |

## 11. 봇들이 루틴 업무 외에 맡을 수 있었던 후보 작업 (제안)
- Seaweed: 백업 누락 DB 2개 추가안 문서화 — 근거 7절 2.
- Seaweed·Vegetable: 스케줄 시간대 이중 체계(KST 트리거/CT 가드) 정리안 — 근거 7절 4.
- Zucchini: pytest-asyncio 루프 스코프 경고 정리 PR(draft) — 근거 7절 5.
- Zucchini: `HANDOFF.md`를 현재 결정에 맞게 갱신하는 문서 PR — 근거 7절 7.
- Vegetable: 머지 후 남은 원격 브랜치 목록 작성(삭제는 승인 후) — 근거 7절 6.

## 12. 다음에 바로 할 일 5개
1. 윤석님이 이 갱신 PR을 검토하고 머지 여부를 결정.
2. 랩탑에서 11/25 이후 `DartNightlyCatalog`·`DartDbBackup` 실행 결과를 확인하고 계속 돌릴지 결정(6.3).
3. `DartF004Weekly`의 `C:\dev\dw-f004` 경로 불일치 처리 방법 결정(7절 9). 11/28 이후 실행 결과는 확인하지 않았다.
4. Cursor에서 3.3절 테스트 3종 실행(M0), 랩탑에서 `PRAGMA integrity_check` 읽기 전용 실행(M1).
5. ARF 루틴 3개 일시정지 제안과 C2 재개 날짜, 백업 대상 보강(M2)을 윤석님이 결정.

## 이 문서만으로 이어받기 어려운 부분
- `dart_catalog.db`, `dart_sections.db`, `gold.db`, `f004_research.db` 실물과 랩탑 `.env`, `run.ps1` 실본은 랩탑에만 있다. 11/25 크기·건수·예약 작업 동작은 2.2절에 적었으나 `.env` 내용, 작업 스케줄러 XML 원문, `PRAGMA integrity_check`는 확인하지 않았다.
- 공개 Viewer API의 실제 배포처·DB — [확인 불가].
- 야간 수집 회차별 로그는 랩탑 `C:\dev\dart-nightly\logs`에만 있다(11/25 최신 11/21분 요약만 읽음).
- 추출기 버전·골드 판정 이력은 봇 보고서와 `/workspace/proposals/gold-ingest/`에만 있다.

## 내게 확인이 필요한 질문
1. Cursor 이관 후 랩탑 야간 수집을 계속 랩탑에서 돌릴지, `cloud-migration/plan.md`대로 VM 시범을 할지?
2. 백업 대상에 DE `gold.db`, `f004_research.db`를 추가할지?
3. 랩탑 트리를 `feat/gold-review` 고정으로 계속 둘지 `master`로 맞출지?
4. 공개 Viewer API(`app.public`)를 실제로 배포한 적이 있는지, 있다면 어디인지?
5. ARF 루틴 3개를 W1 전까지 일시정지할지?
6. `DartF004Weekly`가 찾는 `C:\dev\dw-f004`를 어떻게 맞출지(스크립트 경로 수정 또는 worktree 이름 정리)?
7. 랩탑의 예약 수집·백업을 앞으로도 그대로 돌릴지?(11/25 이후 실행 결과는 미확인)
