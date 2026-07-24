---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Spec"
category_path: "AI-Governance/Harness/Spec"
tags:
  - "human/korean"
  - "human/warning"
  - "human/decision"
  - "harness"
  - "sync"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/spec"
created_at: "2026-05-29"
updated_at: "2026-07-24"
project: "harness"
type: "spec"
tool: "gemini"
status: "active"

source_path: ""
related:
  - ".harness_engineering/harness-engineering-index.md"
  - ".harness_engineering/harness-change-history.md"
  - ".obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md"
  - ".obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md"
  - ".harness_engineering/agent-security-policy.md"
---
# <span style="color:#d97706">파일 운영 규칙 (File Operations Rules)</span>
# Harness Engineering v1

Tags: #human/korean #human/warning #human/decision #harness #sync
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/agent-security-policy.md]]

Vault 및 D:\ 드라이브 내 모든 파일 작업의 표준을 정의한다.




## 1. Markdown 파일명 규칙

**표준 형식:** `descriptive-title.md`

**예외 형식:** `descriptive-title.excalidraw.md`

| 규칙 | 내용 | 예시 |
|------|------|------|
| 파일명 | 문서 내용을 설명하는 소문자 kebab-case | `ai-master-constitution.md` |
| 날짜 | 파일명이 아니라 `created_at`, `updated_at` frontmatter에 기록 | `created_at: "2026-05-29"` |
| project | 파일명이 아니라 `project` frontmatter에 기록 | `project: "harness"` |
| type | 파일명이 아니라 `type` frontmatter에 기록 | `type: "spec"` |
| 구분자 | 단어 사이는 하이픈(`-`)만 사용하고 이중 언더스코어(`__`)는 금지 | `task-execution-protocol.md` |

**허용 확장자:**
- `.md`: 일반 문서, 로그, 명세
- `.excalidraw.md`: 다이어그램, 아키텍처, 시각적 요약

**고정 이름 예외:**
- AI 도구가 파일명을 고정해서 읽는 루트 설정 파일: `AGENTS.md`, `GEMINI.md`, `CLAUDE.md`, `RESUME.md`
- Obsidian 또는 플러그인이 고정 경로를 요구하는 템플릿·설정 파일
- Daily Note: `.obsidian/03_ai_notes/daily-views/YYYY-MM-DD.md`

**금지:**
- 날짜 prefix가 들어간 신규 Markdown 파일
- project·type을 파일명 prefix로 넣는 방식
- 이중 언더스코어(`__`)를 사용하는 파일명
- 스페이스, 한국어, 대문자, 괄호, 특수문자
- 같은 의미의 짧은 파일명과 표준 파일명을 동시에 유지하는 중복 문서

---

## 2. PDF 파일명 규칙

형식: `descriptive-title.pdf`  
Markdown 파일명 규칙과 동일. 최종 보고서·공유 문서에 사용.

---

## 3. 저장 위치 규칙

```
PJ_Harness/
├── .harness_engineering/    이 하네스 시스템 (AI 운영 지침)
└── .obsidian/               옵시디언 노트 및 설정 관리 폴더
    ├── 00_inbox/            임시 보관, 분류 전 항목
    ├── .obsidian/01_projects/         프로젝트별 작업 문서
    │   └── <project-name>/  예: sample-project, ai-workspace
    ├── 02_documents/        프로젝트 무관 기술 스택별 지식 보관소
    │   ├── csharp-notes/    C# & .NET 학습 노트 및 실무 솔루션 분석
    │   ├── ai-agent-notes/  Gemini, Antigravity, 하네스 엔지니어링, 프롬프팅
    │   ├── web-dev-notes/   Next.js, React, TypeScript, TailwindCSS, Vercel
    │   └── python-notes/    Python, FastAPI, Pandas, 데이터 분석, RAG
    ├── 03_ai_notes/         AI 작업 기록
    │   └── work-logs/
    │       ├── claude/
    │       ├── gemini/
    │       ├── codex/
    │       └── antigravity/
    ├── 04_attachments/      PDF, 이미지
    │   └── <project-name>/
    ├── 90_references/       외부 참조, 리서치 자료
    │   └── <topic>/
    └── 99_archive/          완료·비활성 문서
```

**코드·실험 파일:** Vault 내 `01_projects\<project_id>\` 작업 폴더에 저장.  
**최종 산출물 Markdown/PDF만** Vault에 저장.

**외부 형식/시각화 열람 산출물:** 새로 생성하는 단독 HTML, PPT/PPTX, Google Slides, PDF, `.excalidraw.md`는 사용자 열람과 보관을 위해 Google Drive `AI_Workspace_Viewer`의 `HTML`, `PPT`, `Google_Slides`, `PDF_Exports`, `Excalidraw_MD` 폴더에 생성·업로드·연결한다. 단, 특정 프로젝트 폴더의 중요한 문서, 대시보드, 소스, 테스트 fixture, 빌드 산출물, 프로젝트 종속 `.excalidraw.md` 원본은 프로젝트 폴더 밖으로 이동하지 않는다. 프로젝트 종속 파일은 원본을 보존하고 필요 시 Drive Viewer Hub에 복사본 또는 링크만 둔다. 소속이 불명확하면 `[확인필요]`로 분류한다.

---

## 4. YAML Frontmatter 필수 필드

모든 신규 Markdown 파일에 포함:

```yaml
---
created_at: "YYYY-MM-DD"
updated_at: "YYYY-MM-DD"
project: "project-name"
type: "spec"
tool: "gemini"
status: "draft"
visibility: "internal"
source_path: ""
related:
  - ""
---
```

**type 허용값:** `readme` `plan` `spec` `log` `research` `troubleshoot` `meeting` `summary` `index` `archive` `handoff` `guide` `report` `checklist` `template` `note`  
**tool 허용값:** `gemini` `claude` `chatgpt` `codex` `manual` `auto-generated`  
**status 허용값:** `draft` `active` `done` `archived`  
**visibility 허용값:** `public` `internal` `pii` — Quartz 4.0 공개 사이트 발행 및 그래프 뷰 게이트. **미지정(기본값)은 `internal`로 간주한다.**

| 값 | 의미 | 발행 및 RAG 처리 |
|------|------|------|
| `public` | Quartz 4.0 공개 사이트로 발행 대상 | `draft: false`와 함께 Quartz Graph View 네트워크 노드로 공개 발행 |
| `internal` | Vault 내부 전용 (기본값) | Vault 내부 및 RAG 지식 검색 전용. 절대 외부 웹으로 공개되지 않는다 |
| `pii` | 개인정보·기밀 | 발행 및 외부 RAG 전송 절대 금지. `23_Core-Project` 기밀 파일 등 |

> **Quartz 4.0 & RAG 최적화 규칙:**
> 1. **그래프 뷰(Graph View) 연동:** 문서 간 관계가 명확한 경우 내부 링크(`[[filename]]`)를 촘촘히 연결하여 지식 그래프 네트워크를 강화한다.
> 2. **RAG 임베딩 최적화:** 헤딩 구조(`#`, `##`, `###`)를 명확히 하고 1개 문서당 Context Budget(`12,000자` 이하)을 준수하여 Vector Chunking 및 Semantic Search 정합성을 극대화한다.

> **게이트는 소스에서 강제한다.** 발행 시점 수동 판정이 아니라 이 필드가 진실의 원천이다. 발행 대장은 [[.obsidian/01_projects/geunseong-ai-hub/publish-map.md]].
> **성격상 기계 생성물·데이터·로그(예: `agent-office`, `video-script-rag`, `03_ai_notes/work-logs`, `99_archive`)는 항상 `internal`이며 공개 승격 대상이 아니다.**
> 기존 노트는 미지정 상태이므로 안전측 기본값 `internal`이 적용된다. 공개할 노트에만 `visibility: public`을 명시적으로 부여한다(백필은 점진적).

---

## 5. AI Context Size Budget

AI가 읽고 요약하고 검증할 수 있도록 Markdown과 코드 파일은 아래 크기 기준을 따른다.

| 대상 | 목표 기준 | 분할/조치 기준 |
|------|-----------|----------------|
| 일반 Markdown | `12,000`자 이하 또는 `20 KB` 이하 | `25,000`자 또는 `40 KB` 초과 시 index + child notes로 분리 |
| 부팅/설정/인덱스/인수인계 문서 | `8,000`자 이하 또는 `15 KB` 이하 | 초과 시 핵심 규칙만 남기고 세부 내용은 별도 spec/log로 분리 |
| work diary 항목 1개 | `2,000`자 이하 | 상세 근거는 별도 report/log에 쓰고 diary에는 링크와 요약만 기록 |
| active work diary 파일 | `60,000`자 이하 또는 `100 KB` 이하 | 초과 전 월별/주제별 rollover 또는 요약본 작성 |
| Markdown 표 | `100`행 이하 | 초과 시 CSV, JSONL, SQLite, 또는 프로젝트-local data 파일 사용 |
| Markdown 내부 코드블록 | `120`줄 이하 | 초과 시 Vault 밖 코드 파일로 저장하고 문서에는 경로와 요약만 기록 |
| AI 작성/대규모 수정 코드 파일 | `600`줄 이하 또는 `40 KB` 이하 | `800`줄/`60 KB` 초과 시 모듈 분리 검토, `1,000`줄/`80 KB` 초과 시 분리 계획 필수 |

운영 규칙:

1. 새 Markdown이 목표 기준을 넘을 것으로 보이면 처음부터 index note와 child note로 나눈다.
2. 기존 대형 파일을 읽을 때는 전체를 한 번에 읽지 말고 headings, symbol search, `rg`, line window로 필요한 부분만 읽는다.
3. 기존 대형 Markdown을 임의로 분할, 이동, 삭제하지 않는다. 먼저 분할 정리안을 제시한다.
4. `.excalidraw.md`는 drawing JSON 때문에 예외로 허용한다. 단, 중요한 다이어그램은 `4,000`자 이하의 요약 Markdown 또는 본문 요약 섹션을 함께 둔다.
5. source corpus, 대량 로그, RAG chunk, 테스트 fixture는 단일 Markdown에 누적하지 않는다. CSV/JSONL/SQLite 또는 Vault 밖 프로젝트 data 파일을 사용한다.

---

## 6. 파일 수정 규칙

| 작업 | 규칙 |
|------|------|
| 내용 수정 | `updated_at` 날짜 업데이트 |
| 이름 변경 | 백업 먼저, 전/후 경로 보고, Obsidian 링크 확인 |
| 이동 | 목적지 폴더가 규칙에 맞는지 확인 후 이동 |
| 삭제 | 사용자 확인 필수, 되돌릴 수 없음 명시 |
| 대량 작업 | 50개 이상은 에스컬레이션 |
| 크기 초과 | 위 AI Context Size Budget을 확인하고 분할/요약/정리안을 우선 적용 |

---

## 7. Obsidian 내부 링크 규칙

```
✅ 링크: 근거 관계가 명확한 경우 (A 문서가 B 문서를 직접 참조)
❌ 링크: 같은 폴더에 있다는 이유만
❌ 링크: 비슷한 주제라는 이유만
❌ 링크: 링크 수를 늘리기 위한 목적
```

링크 형식: `[[vault-relative-path/filename]]` 또는 `[[filename]]`  
파일이 존재하는지 확인 후 링크 추가.

---

## 9. 폴더 명명 규칙

```
✅ 소문자, 숫자, 하이픈(-), 언더스코어(_)
❌ 스페이스, 한국어, 대문자 (단, .harness_engineering 등 명시된 예외 제외)
```

루트 폴더 고정 구조:
`00_inbox` `.harness_engineering` `00_imported_from_d` `01_projects` `02_documents` `03_ai_notes` `04_attachments` `90_references` `99_archive`

---

## 10. 외부 노하우 및 학습 폴더 동기화 수칙

- **C# 학습 노트 원본 디렉터리:** `C:\Users\kilak\Desktop\현우_md`
- **블로그 & Vault 동기화 스크립트:** `python C:\Users\kilak\Desktop\PJ_Harness\scripts\sync_csharp_notes.py`
- **동기화 수칙:**
---

## 9. Google Drive 동기화 및 백업 정책

Google Drive 루트 구조:

```text
Google Drive/
├── obsidian_remote_sync/   Obsidian 원격 동기화 대상
├── AI_Workspace_Viewer/    HTML/PPT/Slides/PDF/Excalidraw_MD 열람 허브
└── 99_archive/             기존 Drive 항목 보존 아카이브
```

운영 원칙:

- `D:\ObsidianVault` 로컬 Vault를 기준 원본(canonical source)으로 본다.
- `obsidian_remote_sync`는 동기화 대상이지 임시 작업 폴더가 아니다.
- `AI_Workspace_Viewer`는 단독 외부 형식 산출물 열람 허브다. 프로젝트-bound 원본 저장소가 아니다.
- 사용자 요청으로 생성되는 단독 HTML/PPT/PDF/Slides/`.excalidraw.md`는 `AI_Workspace_Viewer` 하위 `HTML`, `PPT`, `Google_Slides`, `PDF_Exports`, `Excalidraw_MD` 중 맞는 폴더에 둔다.
- `.excalidraw.md`는 Obsidian 편집 가능한 원본 성격이 강하므로 프로젝트 종속 원본은 로컬/Vault에 유지하고, Drive `Excalidraw_MD`에는 보관 copy를 둔다.
- AI는 사용자 승인 없이 Google Drive 업로드, 삭제, 이동, 권한 변경, 공유 링크 생성을 하지 않는다.
- 단, 사용자가 승인한 이 정책 범위 안에서 새 단독 열람 산출물을 `AI_Workspace_Viewer`에 생성·업로드·연결하는 것은 허용된다. 삭제, 권한 변경, 공유 설정 변경은 여전히 별도 승인이 필요하다.
- Drive의 `99_archive`는 과거 파일 보존용이며, 로컬 Vault의 `99_archive`와 자동 병합하지 않는다.

동기화 트리거:

- 기본 원본은 로컬 `D:\ObsidianVault`이며, `G:\내 드라이브\obsidian_remote_sync`는 Markdown 미러다.
- 사용자가 동기화 자동화를 승인한 세션에서는 `Start-ObsidianDriveSyncWatcher.ps1`가 Markdown 변경을 감지해 Drive 미러로 복사할 수 있다.
- 구조 변경, 대량 이름 변경, 충돌 정리 전에는 timestamp 백업을 먼저 만든다.
- 삭제·권한 변경·공유 링크 생성·비Markdown 업로드는 자동 watcher가 수행하지 않는다.
- destructive 옵션 또는 mirror delete 옵션을 도입할 때는 먼저 dry-run으로 변경 예정 경로, 파일 수, 충돌 후보를 출력한다.

백업 주기:

- 이름 변경, 대량 수정, 동기화 전에는 `D:\Projects\obsidian-vault-backups\` 아래에 timestamp 백업을 만든다.
- 백업 폴더명은 `작업명-YYYYMMDD-HHMMSS` 형식을 사용한다.
- `.obsidian\plugins\obsidian-local-rest-api\data.json`처럼 credential이 포함될 수 있는 파일은 일반 백업·동기화 대상에서 제외하고, 암호화 백업 또는 재발급으로 처리한다.

충돌 해결:

- 로컬과 Drive 양쪽에 다른 버전이 있으면 덮어쓰지 않는다.
- 충돌 파일은 원본 둘 다 보존하고 `_conflict_YYYYMMDD-HHMMSS` 접미사를 붙여 별도 보관한다.
- 어느 버전을 기준으로 통합할지 불명확하면 사용자에게 확인한다.
- Drive 쪽 파일이 더 최신이어도 로컬 Vault 규칙과 frontmatter 검증을 통과하기 전에는 기준 문서로 승격하지 않는다.

---

## 10. D:\ 드라이브 외부 파일 가져오기

`D:\` 드라이브의 파일을 Vault로 가져올 때:
- 원본을 이동하지 않는다
- `D:\ObsidianVault\00_imported_from_d\` 아래에 원본 디렉터리 구조를 유지하며 복사
- 예: `D:\01_Projects\sample-project\spec.md` → `D:\ObsidianVault\00_imported_from_d\01_Projects\sample-project\spec.md`

---

## 11. Daily Note 자동 생성 규칙

Calendar 플러그인 연동을 위해 AI는 파일 생성 작업이 있는 날 Daily Note를 생성해야 한다.

**Daily Note 경로:** `03_ai_notes/daily-views/YYYY-MM-DD.md`  
**템플릿:** `03_ai_notes/daily-views/_template-daily.md`

| 상황 | 행동 |
|------|------|
| 세션 중 새 파일 생성 시 | 당일 Daily Note 존재 여부 확인 |
| Daily Note 없음 | 템플릿 복사 후 `{{date:YYYY-MM-DD}}` → 실제 날짜로 치환하여 생성 |
| Daily Note 이미 존재 | 아무것도 하지 않음 (Dataview가 자동으로 파일 목록 갱신) |
| 세션 완료 보고 전 | Daily Note가 생성되었는지 확인 |

**주의:** Daily Note 자체는 Dataview 쿼리 컨테이너이다. 내용을 직접 편집하거나 파일 목록을 수동으로 추가하지 않는다. 쿼리는 `created_at` frontmatter 기준으로 자동 집계된다.

---

*최초 작성: 2026-05-29*


