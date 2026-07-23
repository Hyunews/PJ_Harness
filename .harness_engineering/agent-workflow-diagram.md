---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Workflow"
category_path: "AI-Governance/Harness/Workflow"
tags:
  - "human/korean"
  - "harness"
  - "workflow"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/workflow"
created_at: "2026-05-29"
updated_at: "2026-05-30"
project: "harness"
type: "spec"
tool: "claude"
status: "active"
source_path: ""
related:
  - ".harness_engineering/harness-engineering-index.md"
  - ".harness_engineering/harness-change-history.md"
  - ".obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md"
  - ".obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md"
  - ".harness_engineering/task-execution-protocol.md"
  - ".harness_engineering/session-continuity-protocol.md"
---
# 워크플로우 다이어그램 (Workflow Diagram)
# Harness Engineering v1

Tags: #human/korean #harness #workflow
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/task-execution-protocol.md]]

AI 에이전트의 주요 작업 흐름을 다이어그램으로 표현한다.




## 1. 세션 전체 흐름

```
┌─────────────────────────────────────────────────────────────┐
│                     세션 시작                                │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  전역 설정 로드 │  ← CLAUDE.md / GEMINI.md / AGENTS.md
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  Shared Hub   │  ← shared-ai-settings-hub.md
                    │  확인         │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  하네스 참조   │  ← .harness_engineering/ (필요 파일)
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  Vault 검색   │  ← 관련 문서 탐색
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  작업 실행    │
                    └───────┬───────┘
                            │
                    ┌───────┴───────┐
                    │               │
                    ▼               ▼
            ┌──────────┐    ┌──────────────┐
            │  성공     │    │  실패/오류    │
            └────┬─────┘    └──────┬───────┘
                 │                 │
                 │                 ▼
                 │          ┌─────────────────┐
                 │          │ FAILURE_RECOVERY │
                 │          │  _PROTOCOL.md   │
                 │          └──────┬──────────┘
                 │                 │
                 └────────┬────────┘
                          │
                          ▼
                  ┌───────────────┐
                  │  품질 검증    │  ← task-completion-standards.md
                  │  체크리스트   │
                  └───────┬───────┘
                          │
                    ┌─────┴──────┐
                    │            │
                    ▼            ▼
             ┌──────────┐  ┌──────────────┐
             │  통과     │  │  미통과       │
             └────┬─────┘  │  → 수정 후   │
                  │        │    재검증     │
                  │        └──────────────┘
                  ▼
          ┌────────────────┐
          │  완료 보고      │  ← task-completion-standards.md 형식
          └───────┬────────┘
                  │
                  ▼
          ┌────────────────┐
          │  Work Diary    │  ← 03_ai_notes/work-logs/
          │  업데이트       │
          └────────────────┘
```

---

## 2. 에스컬레이션 결정 트리

```
작업 요청 수신
      │
      ▼
 파괴적 작업인가?
 (삭제, push, 외부전송)
      │
   ┌──┴──┐
  Yes    No
   │      │
   ▼      ▼
사용자  보안 위반인가?
확인    (시크릿, PII)
필수      │
        ┌─┴─┐
       Yes  No
        │    │
        ▼    ▼
     즉시   50개 이상
     중단   파일 수정?
     보고      │
            ┌──┴──┐
           Yes    No
            │      │
            ▼      ▼
          사용자  자율 진행
          확인    가능
```

---

## 3. AI 협업 흐름

```
사용자 요청
     │
     ▼
 ┌─────────┐     기획·리서치      ┌─────────┐
 │ Claude  │ ──────────────────▶ │ Gemini  │
 │         │ ◀────────────────── │         │
 │ 문서·   │    초안·조사 결과    │ 리서치· │
 │ 자동화  │                     │ 기획    │
 └────┬────┘                     └─────────┘
      │
      │  코드 구현 위임
      ▼
 ┌─────────┐
 │ Codex   │
 │         │
 │ 코드·   │
 │ 테스트  │
 └────┬────┘
      │
      │ 결과물 반환
      ▼
 ┌─────────┐
 │ Claude  │
 │         │  ──▶  Vault 저장
 │ 통합·   │  ──▶  Work Diary
 │ 정리    │  ──▶  사용자 보고
 └─────────┘

[공통]
각 AI는 작업 후 자신의 Work Diary에 기록
인수인계: session-continuity-protocol.md 형식
```

---

## 4. 멀티 AI 개발 프로젝트 워크플로우 (일반)

> 과거 Sample-Project 프로젝트(종료) 기준으로 만들어진 템플릿. 신규 개발 프로젝트에 그대로 적용한다.

```
요구사항 정의 (사용자)
       │
       ▼
  리서치·기획 (Gemini)
  - 기술 옵션 조사
  - 아키텍처 검토
       │
       ▼
  설계 문서 (Claude)
  - spec 문서 → Vault
  - API 설계 문서
       │
       ▼
  코드 구현 (Codex)
  - Python / FastAPI / React
  - 테스트 작성
       │
       ▼
  코드 리뷰 (Claude + 사용자)
       │
       ▼
  통합·배포 준비 (Codex)
       │
       ▼
  최종 문서화 (Claude)
  - 완료 보고 → Vault
```

---

## 5. Vault 파일 생명주기

```
생성 (draft)
  └─▶ 작업 중 (active)
        └─▶ 완료 (done)
              └─▶ 보관 (archived) → 99_archive/
```

```
00_inbox/ (미분류)
    │
    ▼ 분류
.obsidian/01_projects/<project>/
    │
    ▼ 완료
99_archive/
```

---

## 6. 보안 처리 흐름

```
시크릿 감지
     │
     ▼
 즉시 중단 ──▶ 사용자 알림 (P0)
                    │
                    ▼
             파일에서 제거
                    │
              ┌─────┴──────┐
              │            │
              ▼            ▼
        git에 없음    git history에 있음
              │            │
              ▼            ▼
          완료 처리   git-filter-repo
                      사용 안내
```

---

*최초 작성: 2026-05-29*




