---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Log"
category_path: "AI-Governance/Harness/Log"
tags:
  - "human/korean"
  - "human/decision"
  - "harness"
  - "changelog"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/log"
created_at: "2026-05-29"
updated_at: "2026-07-24"
project: "harness"
type: "log"
tool: "gemini"
status: "active"
source_path: ""
related:
  - ".harness_engineering/harness-engineering-index.md"
  - ".harness_engineering/file-operations-rules.md"
---

# Harness Change History

Tags: #human/korean #human/decision #harness #changelog
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/file-operations-rules.md]]

## TL;DR

이 문서는 `.harness_engineering` 규칙 자체의 변경 이력을 기록한다. 세부 작업 로그는 Gemini work diary에 남기고, 하네스 규칙의 구조·정책 변경만 이 문서에 요약한다.


## 2026-07-24 하네스 전역 경로 표준화 (D: 드라이브 하드코딩 제거 및 C:\Users\kilak\Desktop\PJ_Harness 통합)

- 실행 주체: Gemini (Antigravity Agent)
- 변경 배경: 기존 외부 하네스 템플릿에 남아있던 `D:\ObsidianVault` 및 `D:\01_Projects` 하드코딩 경로로 인한 AI 오동작 방지.
- 보완 내용:
  - `.harness_engineering/` 내 모든 20개 규칙 문서의 예시 경로를 현재 사용자의 고유 루트인 `C:\Users\kilak\Desktop\PJ_Harness\` 및 상대 경로로 일괄 수정.
  - 모든 프로젝트 소스 코드 및 Vault 문서를 최상위 루트 하위 폴더(`01_projects/<project_id>/`)로 통합 기준 일원화.


## 2026-07-24 Quartz 4.0 그래프 뷰 연동 및 RAG 지식 검색 정합성 보완

- 실행 주체: Gemini (Antigravity Agent)
- 변경 배경: 사용자의 향후 Quartz 4.0 기반 Obsidian 그래프 뷰(Graph View) 웹 발행 및 RAG(Vector Search) 지식 검색 시스템 도입 로드맵 반영.
- 보완 내용:
  - [[.harness_engineering/file-operations-rules.md]]: `visibility: public / internal / pii` 게이트 정책 명확화.
  - 내부 링크(`[[filename]]`)의 촘촘한 연결 규칙을 보완하여 Quartz Interactive Graph View 지식 노드 네트워크 강화.
  - 헤딩 구조(`#`, `##`, `###`) 및 Context Budget(`12,000자` 이하) 준수를 강제하여 RAG Vector Chunking / Semantic Embedding 정합성 극대화.


## 2026-07-24 Gemini 단일 모델 활용 체제 전면 전환

- 실행 주체: Gemini (Antigravity Agent)
- 변경 배경: 사용자의 Gemini 단일 모델 전용 활용 방침에 맞춰 다중 LLM(Claude/Gemini/Codex) 협업 세팅을 Gemini 단일 에이전트 운영 체제로 개정.
- 변경 범위:
  - `.harness_engineering/` 내 모든 20개 명세 문서의 `tool` frontmatter를 `gemini`로 전환.
  - [[.harness_engineering/agent-role-definitions.md]]: Gemini를 기획, 리서치, 문서 작성, 코드 구현, 검증, Obsidian Vault 연동 및 하네스 관리를 총괄하는 단일 에이전트로 역할 재정의.
  - [[.harness_engineering/agent-workflow-diagram.md]]: 세션 및 개발 워크플로우를 Gemini 단일 에이전트의 단계별(기획 → 설계 → 구현/테스트 → 검증 → 기록) 실행 구조로 전환.
  - [[.harness_engineering/agent-handoff-protocol.md]] & [[.harness_engineering/session-continuity-protocol.md]]: 에이전트 간 위임 방식에서 Gemini의 세션 간 컨텍스트 전달 및 연속성 확보 프로토콜로 수정.
  - [[.harness_engineering/agent-memory-rules.md]]: `GEMINI.md` 및 `03_ai_notes/work-logs/gemini/gemini-work-diary.md` 기준의 메모리 및 컨텍스트 관리로 단일화.
  - [[.harness_engineering/ai-master-constitution.md]], [[.harness_engineering/project-mission-context.md]], [[.harness_engineering/harness-engineering-index.md]] 등 관련 문서의 표현을 Gemini 단일 모델 체제에 맞게 개정.


## 2026-05-29 하네스 엔지니어링 v1 생성

- 생성 주체: Claude
- 생성 위치: `D:\ObsidianVault\.harness_engineering`
- 생성 범위: 15개 운영 규칙 문서
- 목적: Claude, Gemini, Codex가 동일한 Vault 운영 기준을 참조하도록 분리된 하네스 구성

## 2026-05-29 표준 형식 정렬

- 실행 주체: Codex
- 변경 범위:
  - 하네스 전체 index 추가
  - 하네스 변경 이력 log 추가
  - 15개 기존 하네스 문서에 YAML frontmatter와 표준 tags 추가
  - 주요 문서 간 Obsidian 내부 링크 추가
  - Google Drive `obsidian_remote_sync`와 `99_archive` 운영 정책을 파일 운영 규칙에 반영
  - 표준 파일명 규칙에 맞게 하네스 파일명 정리
- 백업 위치: `D:\Projects\obsidian-vault-backups\harness-standardization-20260529-215626`

## 2026-05-30 하네스 형식·동기화·RAG 검색 정합성 보정

- 실행 주체: Codex
- 변경 범위:
  - `.harness_engineering` 로컬과 Google Drive `obsidian_remote_sync`의 하네스 파일을 표준 파일명 17개로 통일
  - 하네스 문서 17개에 frontmatter `tags`, 본문 `Tags:`, 본문 `관련 문서:` wiki-link 추가
  - 파일 운영 규칙의 Markdown 파일명 규칙을 `descriptive-title.md` 표준으로 정정
  - Google Drive watcher 기반 Markdown 미러 정책과 충돌 보존 기준을 파일 운영 규칙에 반영
  - Claude/Gemini work diary를 표준 파일명으로 정리하고 하네스 역할 정의·메모리·인수인계 경로를 실제 파일과 일치시킴
  - Local SQLite RAG Hub 검색 ranking을 보정해 work-log 과밀 노출과 mirror duplicate를 낮춤
  - Shared AI Settings Hub에 한국어 title/alias를 추가해 `공통 AI 설정 허브` 검색이 원문 hub 문서를 1순위로 반환하도록 보정
- 백업 위치:
  - `D:\Projects\obsidian-vault-backups\harness-step1-standardize-20260530-015754`
  - `D:\Projects\obsidian-vault-backups\work-diary-standardize-20260530-021816`
- 검증:
  - `.harness_engineering` 로컬/Drive 모두 표준 파일명 17개, 비표준 파일 0개
  - 하네스 frontmatter 필수 필드 누락 0건, 본문 human tag 누락 0건, 본문 wiki-link 누락 0건
  - SQLite RAG 인덱스에서 `.harness_engineering/%`는 Obsidian 17개, Drive mirror 17개
  - `공통 AI 설정 허브` 검색 1위: `.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md`
  - 브라우저 UI Search/Health/Clear/Reindex 및 `/docs` smoke 통과, console/page error 0건

## 2026-05-30 날짜 없는 Markdown 파일명 기준 정정

- 실행 주체: Codex
- 변경 이유: 사용자의 최신 지시가 날짜, project, type을 파일명에 넣는 옛 형식을 폐기하고, 파일명에는 날짜와 이중 언더스코어를 넣지 않는 기준이었음을 재확인했다.
- 확정 기준:
  - Markdown 파일명은 `descriptive-title.md`를 사용한다.
  - Excalidraw 문서는 `descriptive-title.excalidraw.md`를 사용한다.
  - 날짜, project, type, tool, status는 YAML frontmatter에 기록한다.
  - Markdown/PDF 파일명에는 날짜 prefix, project/type prefix, 이중 언더스코어 `__`를 사용하지 않는다.
- 변경 범위:
  - 활성 Vault Markdown 파일의 날짜 prefix 파일명을 날짜 없는 kebab-case 파일명으로 정리
  - Google Drive `obsidian_remote_sync` 활성 mirror에서 날짜 prefix 파일 제거 및 short filename mirror 생성
  - `file-operations-rules.md`, `unified-agent-boot-protocol.md`, `VAULT_RULES.md`, `AI_CLASSIFICATION_RULES.md`, RAG archive 문서와 관련 스크립트 규칙 정정
  - `D:\AGENTS.md`, `%USERPROFILE%\.codex\AGENTS.md`, `D:\GEMINI.md`, `%USERPROFILE%\.gemini\GEMINI.md`의 예전 날짜 파일명 규칙 제거
  - Local SQLite RAG Hub에서 `99_archive`를 활성 인덱싱 대상에서 제외하고, 날짜 prefix stale row 제거
- 검증:
  - 활성 로컬 Vault 날짜 prefix Markdown 파일 0개
  - Google Drive 활성 mirror 날짜 prefix Markdown 파일 0개
  - 주요 전역 설정/하네스/ai-workspace 문서에서 옛 날짜 prefix 규칙 잔존 0건
  - SQLite RAG `documents.relative_path` 날짜 prefix row 0건
  - `공통 AI 설정 허브` RAG 검색 1위: `.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md`
- 보존:
  - `99_archive`와 `_sync_conflicts`는 과거 기록과 충돌 보존 영역이므로 활성 규칙 검증 대상에서 제외한다.

## 2026-05-30 하네스 구조 개편 v1.1 (파일 통합 + 버그 수정)

- 실행 주체: Claude
- 변경 이유: 과도한 파편화(17개) → 중복 제거 및 의미 단위 통합, Codex가 도입한 버그 수정
- 통합 내용:
  - `completion-acceptance-criteria.md` + `task-review-checklist.md` + `quality-control-protocol.md` → `task-completion-standards.md` (3→1)
  - `agent-memory-rules.md` + `agent-handoff-protocol.md` → `session-continuity-protocol.md` (2→1)
- 버그 수정:
  - `file-operations-rules.md` Section 4: 파손된 YAML frontmatter 템플릿 복구 (tags 필드 고아 항목 제거, updated_at 하드코딩 날짜 → YYYY-MM-DD)
  - `agent-prompt-standards.md`: 중복된 Section 3 해소 — 기존 섹션 3→8 번호 재정렬
  - `shared-ai-settings-hub.md`: Sample-Project를 종료 프로젝트로 명시 (공통 방향 항목 2번)
  - `agent-role-definitions.md`: Gemini 역할에서 Sample-Project 특정 언급 제거
  - `agent-workflow-diagram.md`: Section 4 Sample-Project 전용 워크플로우 → 일반 멀티 AI 개발 워크플로우로 전환
  - `agent-security-policy.md`: Section 6 Sample-Project 의료 보안 → 일반 의료 프로젝트 보안으로 범위 조정
- 결과: 17개 파일 → 14개 파일
- 검증: `.harness_engineering/` 파일 목록 정상 (14개 확인)

## 2026-06-05 Drive Viewer 산출물 정책 추가

- 실행 주체: Codex
- 변경 이유: HTML, PPT/PPTX, Google Slides, PDF처럼 Obsidian 안에서 직접 보기 불편한 외부 형식 산출물을 Google Drive `AI_Workspace_Viewer`에서 일관되게 열람하기 위한 기준이 필요했다.
- 확정 기준:
  - 새로 생성하는 단독 열람용 HTML/PPT/PPTX/Google Slides/PDF는 `AI_Workspace_Viewer`의 `HTML`, `PPT`, `Google_Slides`, `PDF_Exports` 폴더에 둔다.
  - 특정 프로젝트의 중요한 문서, 대시보드, 소스, 테스트 fixture, 빌드 산출물은 프로젝트 폴더 밖으로 이동하지 않는다.
  - 프로젝트 종속 파일은 원본을 보존하고 필요 시 Drive Viewer Hub에 복사본 또는 링크만 둔다.
  - 소속이 불명확한 파일은 `[확인필요]`로 분류한다.
- 변경 범위:
  - `.harness_engineering/file-operations-rules.md`
  - `.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md`
  - `.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md`
  - Codex/Gemini/Claude 전역 및 초기 설정 문서
- 검증:
  - `rg`로 `Drive Viewer`, `AI_Workspace_Viewer`, `Google_Slides`, `PDF_Exports`, `project-bound`, `프로젝트 종속` 문구가 설정 파일 전체에서 검색됨을 확인했다.

## 2026-06-05 Drive Viewer Excalidraw_MD 정책 추가

- 변경 이유: 사용자가 AI가 생성하는 `.excalidraw.md`도 Google Drive `AI_Workspace_Viewer` 안에서 함께 보관·열람할 수 있게 요청했다.
- 변경 내용:
  - `AI_Workspace_Viewer/Excalidraw_MD` 폴더를 추가했다.
  - 새로 생성하는 단독 `.excalidraw.md`는 `Excalidraw_MD`에 생성·업로드·연결한다.
  - 프로젝트 종속 `.excalidraw.md` 원본은 Obsidian/Vault 또는 프로젝트 폴더에 유지하고, Drive에는 보관 copy 또는 링크를 둔다.
  - 기존 `D:\` 아래 `.excalidraw.md`는 로컬 원본을 보존한 채 Drive `Excalidraw_MD`로 copy 업로드한다.

## 2026-06-05 AI Context Size Policy 추가

- 실행 주체: Codex
- 변경 이유: 생성형 AI가 Obsidian Markdown과 코드 파일을 읽을 때 context 낭비와 누락을 줄이기 위해 글자수, 파일 크기, 줄 수 기준이 필요했다.
- 확정 기준:
  - 일반 Markdown 목표: `12,000`자 / `20 KB`
  - Markdown 분할 기준: `25,000`자 / `40 KB`
  - 부팅/설정/인덱스/인수인계 문서 목표: `8,000`자 / `15 KB`
  - work diary 항목 목표: `2,000`자
  - active work diary rollover 검토 기준: `60,000`자 / `100 KB`
  - AI 작성/대규모 수정 코드 목표: `600`줄 / `40 KB`
  - 코드 모듈 분리 검토: `800`줄 / `60 KB`
  - 코드 분리 계획 필수: `1,000`줄 / `80 KB`
- 변경 범위:
  - `.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md`
  - `.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md`
  - `.harness_engineering/file-operations-rules.md`
  - `.harness_engineering/task-execution-protocol.md`
  - `.harness_engineering/task-review-checklist.md`
  - `.harness_engineering/task-completion-standards.md`
  - `.harness_engineering/agent-memory-rules.md`
  - `.harness_engineering/session-continuity-protocol.md`
  - `03_ai_notes/dataview-dashboards/vault-quality-dashboard.md`
  - Codex/Gemini/Claude 전역 진입 설정
- 보존 기준:
  - 기존 초대형 파일은 legacy debt로 분류한다.
  - 기존 파일의 분할, 이동, 삭제, 대량 rewrite는 별도 정리안 또는 사용자 명시 범위 없이 실행하지 않는다.

## 변경 기록 원칙

- 하네스 규칙의 의미가 바뀌면 이 문서에 날짜, 변경 주체, 변경 범위, 이유를 기록한다.
- 단순 오탈자 수정은 work diary에만 기록할 수 있다.
- 보안, 동기화, 파일명, frontmatter, 역할 분담 변경은 반드시 이 문서에 남긴다.

## 변경 요약

- 하네스 자체의 추적 가능한 changelog를 추가했다.
