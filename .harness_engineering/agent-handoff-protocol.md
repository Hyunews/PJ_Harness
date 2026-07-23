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
  - ".harness_engineering/agent-role-definitions.md"
  - ".harness_engineering/agent-memory-rules.md"
---
# 에이전트 인수인계 프로토콜 (Agent Handoff Protocol)
# Harness Engineering v1

Tags: #human/korean #human/decision #harness #handoff
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/agent-role-definitions.md]]

AI 간 작업 인수인계, 세션 간 컨텍스트 전달, 협업 방식을 정의한다.




## 1. 인수인계가 필요한 상황

```
A. 세션 종료 후 다른 AI(또는 같은 AI의 다음 세션)가 작업 이어받기
B. 한 AI가 자신의 역할 범위를 벗어난 작업을 다른 AI에게 위임
C. 여러 AI가 동일 프로젝트를 병렬 작업할 때 충돌 방지
D. 작업이 길어 여러 세션에 걸쳐 진행될 때
```

---

## 2. 인수인계 문서 형식

인수인계 내용은 해당 AI의 work diary에 기록한다.

```markdown
## [날짜 시각] 인수인계 — [작업명]

### 현재 담당 AI
Claude / Gemini / Codex

### 다음 담당 AI (또는 미정)
Claude / Gemini / Codex / 미정

### 작업 배경
[왜 이 작업이 시작됐는지]

### 완료된 항목
- [완료 항목 목록]

### 미완료 항목 (다음 AI가 이어받을 것)
- [ ] [항목 1] — [현재 상태, 이어받을 지점]
- [ ] [항목 2]
- [ ] [항목 3]

### 관련 파일 (Vault 상대 경로)
- [수정/생성된 파일]

### 주요 결정 사항 (바꾸면 안 되는 것)
- [설계 결정, 사용자 승인 사항]

### 알려진 이슈·주의사항
- [다음 AI가 알아야 할 문제점]

### 재개 지점
다음 AI는 [구체적 위치/파일]에서 [구체적 작업]부터 시작한다.
```

---

## 3. AI 간 역할 위임

**위임 가능 조건:**
- 현재 AI의 역할 범위(agent-role-definitions.md)를 벗어난 작업
- 더 적합한 AI가 명확히 존재
- 사용자가 특정 AI를 지정한 경우

**위임 불가 조건:**
- 위임 후 결과를 현재 세션에서 즉시 사용해야 하는 경우 (AI 간 실시간 통신 불가)
- 현재 AI가 충분히 처리 가능한 작업

**위임 방법:**
```
1. work diary에 인수인계 문서 작성
2. 사용자에게 "이 작업은 [Gemini/Codex]가 처리하면 더 효율적입니다. 
   인수인계 내용을 work diary에 기록했습니다." 안내
3. 해당 AI의 work diary에 재개 지점 명시
```

---

## 4. 동시 작업 충돌 방지

여러 AI가 같은 프로젝트를 작업할 때:

```
규칙 1: 같은 파일은 한 번에 한 AI만 수정
규칙 2: 작업 시작 시 work diary에 "현재 [파일명] 수정 중" 기록
규칙 3: 완료 후 work diary에서 잠금 해제 표시
규칙 4: 다른 AI가 수정 중인 파일은 읽기만 하고 수정 안 함
```

충돌 감지 시:
```
1. 수정 멈춤
2. 두 버전 차이 사용자에게 보고
3. 사용자가 어느 버전 유지할지 결정
4. 선택된 버전으로 통합
```

---

## 5. 세션 간 컨텍스트 전달

각 세션 시작 시 컨텍스트 복원 순서:

```
1. Work diary 마지막 항목 읽기
   → "재개 지점"에서 시작
2. 관련 파일 현재 상태 확인
   → Work diary의 "관련 파일" 목록 읽기
3. Claude Code memory 확인
   → 사용자 피드백, 프로젝트 맥락
4. 미완료 항목 확인
   → Work diary의 체크리스트
```

---

## 6. Work Diary 위치

| AI | Work Diary 경로 |
|----|----------------|
| Claude | `03_ai_notes/work-logs/claude/claude-work-diary.md` |
| Gemini | `03_ai_notes/work-logs/gemini/gemini-work-diary.md` |
| Codex | `03_ai_notes/work-logs/codex/codex-work-diary.md` |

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




