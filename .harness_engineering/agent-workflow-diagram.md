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
  - ".harness_engineering/task-execution-protocol.md"
  - ".harness_engineering/session-continuity-protocol.md"
---
# 워크플로우 다이어그램 (Workflow Diagram)
# Harness Engineering v1

Tags: #human/korean #harness #workflow
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/task-execution-protocol.md]]

Gemini 에이전트의 주요 작업 흐름을 다이어그램으로 표현한다.




## 1. 세션 전체 흐름

```
┌─────────────────────────────────────────────────────────────┐
│                     세션 시작                                │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  전역 설정 로드 │  ← GEMINI.md / AGENTS.md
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
          │  Work Diary    │  ← 03_ai_notes/work-logs/gemini/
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

## 3. Gemini 단일 에이전트 작업 흐름

```
사용자 요청
     │
     ▼
 ┌───────────────────────────────────────────────────┐
 │ Gemini 에이전트                                   │
 │                                                   │
 │  1. 기획·리서치 (기술 조사, 아키텍처 검토)          │
 │  2. 설계 문서화 (Vault 명세 작성, API 설계)        │
 │  3. 코드 구현 & 테스트 (Python, Rust, FastAPI 등) │
 │  4. 셀프 리뷰 & 검증 (품질 체크리스트 확인)        │
 └─────────────────────────┬─────────────────────────┘
                           │
                           ▼
             ┌───────────────────────────┐
             │  Vault 저장               │
             │  Work Diary 기록 (Gemini) │
             │  사용자 결과 보고         │
             └───────────────────────────┘

[공통]
작업 완료 시 자신의 Work Diary(gemini-work-diary.md)에 기록
세션 간 인수인계: session-continuity-protocol.md 참조
```

---

## 4. Gemini 개발 프로젝트 워크플로우 (일반)

```
요구사항 정의 (사용자)
       │
       ▼
  1. 리서치·기획 (Gemini)
  - 기술 옵션 조사 및 아키텍처 검토
       │
       ▼
  2. 설계 문서 작성 (Gemini)
  - spec 문서 → Vault 저장
  - API / 모듈 구조 설계
       │
       ▼
  3. 코드 구현 & 테스트 (Gemini)
  - Python / Rust / FastAPI / React 구현
  - 테스트 케이스 작성 및 단위 검증
       │
       ▼
  4. 검증 및 수정 (Gemini + 사용자)
  - 품질 기준 체크리스트 수행 및 피드백 반영
       │
       ▼
  5. 최종 문서화 및 기록 (Gemini)
  - 완료 보고 작성 → Vault 저장
  - gemini-work-diary.md 갱신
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




