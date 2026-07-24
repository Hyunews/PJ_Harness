---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Protocol"
category_path: "AI-Governance/Harness/Protocol"
tags:
  - "human/korean"
  - "human/decision"
  - "harness"
  - "handoff"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/protocol"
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
  - ".harness_engineering/agent-role-definitions.md"
  - ".harness_engineering/agent-memory-rules.md"
---
# 세션 인수인계 프로토콜 (Session Handoff Protocol)
# Harness Engineering v1

Tags: #human/korean #human/decision #harness #handoff
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/agent-role-definitions.md]]

Gemini 에이전트의 세션 간 작업 인수인계, 세션 간 컨텍스트 전달 및 연속성 유지 방식을 정의한다.




## 1. 인수인계가 필요한 상황

```
A. 세션 종료 후 Gemini의 다음 세션이 작업 이어받기
B. 작업 범위가 커서 여러 세션에 걸쳐 진행될 때
C. 중단된 작업 상태를 명확히 기록하여 다음 세션의 문맥 손실 방지
```

---

## 2. 인수인계 문서 형식

인수인계 내용은 Gemini 작업 일지(`gemini-work-diary.md`)에 기록한다.

```markdown
## [날짜 시각] 세션 인수인계 — [작업명]

### 담당 AI
Gemini (단일 에이전트)

### 작업 배경
[왜 이 작업이 시작됐는지]

### 완료된 항목
- [완료 항목 목록]

### 미완료 항목 (다음 세션에서 이어받을 것)
- [ ] [항목 1] — [현재 상태, 이어받을 지점]
- [ ] [항목 2]
- [ ] [항목 3]

### 관련 파일 (Vault 상대 경로)
- [수정/생성된 파일]

### 주요 결정 사항 (바꾸면 안 되는 것)
- [설계 결정, 사용자 승인 사항]

### 알려진 이슈·주의사항
- [다음 세션에서 알아야 할 문제점]

### 재개 지점
다음 세션은 [구체적 위치/파일]에서 [구체적 작업]부터 시작한다.
```

---

## 3. 세션 간 작업 분할 및 이관

**세션 분할 조건:**
- 단일 세션에서 컨텍스트 크기가 초과될 위험이 있거나 대규모 작업을 진행할 때
- 사용자의 요청에 따라 단계별로 작업을 분할 진행할 때

**작성 방법:**
```
1. gemini-work-diary.md에 인수인계 문서 작성
2. 사용자에게 "현재 단계까지의 작업 상태 및 재개 지점을 gemini-work-diary.md에 기록했습니다." 안내
3. 다음 세션 부팅 시 해당 일지의 마지막 재개 지점부터 작업 시작
```

---

## 4. 작업 충돌 방지

동일 Vault/프로젝트 작업 시:

```
규칙 1: 작업 시작 시 gemini-work-diary.md에 "현재 [파일명] 수정 중" 기록
규칙 2: 완료 후 작업 일지 및 관련 문서 갱신
규칙 3: 수정 전 원본 파일 상태 및 diff 확인 후 작업
```

---

## 5. 세션 간 컨텍스트 전달

각 세션 시작 시 컨텍스트 복원 순서:

```
1. Gemini Work Diary (gemini-work-diary.md) 마지막 항목 읽기
   → "재개 지점"에서 시작
2. 관련 파일 현재 상태 확인
   → Work diary의 "관련 파일" 목록 읽기
3. GEMINI.md 및 전역 설정 확인
   → 사용자 피드백, 프로젝트 맥락
4. 미완료 항목 확인
   → Work diary의 체크리스트
```

---

## 6. Work Diary 위치

| AI | Work Diary 경로 |
|----|----------------|
| Gemini | `03_ai_notes/work-logs/gemini/gemini-work-diary.md` |

**규칙:** 새 파일을 만들지 않는다. 기존 `gemini-work-diary.md` 파일에 이어 쓴다.

**규칙:** 새 파일을 만들지 않는다. 기존 work diary 파일에 이어 쓴다.

---

## 7. Checkpoint 기록 시각

활성 작업 중 다음 시각이 지나면 현재 AI work diary에 checkpoint 기록:

```
00:00 (자정)  12:00 (정오)  15:00 (오후 3시)  18:00 (오후 6시)  21:00 (오후 9시)
```

AI가 작업하지 않은 시간대는 기록하지 않는다.

---

*최초 작성: 2026-05-29*




