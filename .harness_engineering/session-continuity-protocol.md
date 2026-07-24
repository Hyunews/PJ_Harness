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
  - "memory"
  - "handoff"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/protocol"
created_at: "2026-05-30"
updated_at: "2026-07-24"
project: "harness"
type: "spec"
tool: "gemini"
status: "active"
source_path: ""
related:
  - ".harness_engineering/harness-engineering-index.md"
  - ".harness_engineering/agent-role-definitions.md"
  - ".harness_engineering/task-execution-protocol.md"
---
# 세션 연속성 프로토콜 (Session Continuity Protocol)
# Harness Engineering v1

Tags: #human/korean #human/decision #harness #memory #handoff
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/agent-role-definitions.md]] · [[.harness_engineering/task-execution-protocol.md]]

세션 간 정보를 유지하고 Gemini 에이전트의 연속성을 보장하는 방법을 정의한다.




## 1. Gemini 메모리 및 컨텍스트 관리

**저장 및 참조 위치:**
- 전역 지침: `GEMINI.md`, `AGENTS.md`
- 공통 설정: `shared-ai-settings-hub.md`
- 세션 작업 로그: `03_ai_notes/work-logs/gemini/gemini-work-diary.md`

**메모리 관리 유형:**
- **user (사용자 프로필):** 사용자 역할, 선호도, 기술 수준
- **feedback (피드백):** 명시적·묵시적 작업 피드백 및 적용 지침
- **project (프로젝트 맥락):** 현재 진행 상태, 결정 사항 (Vault 문서 및 Work Diary 활용)

---

## 2. 저장하지 않는 정보

```
❌ API key, token, password, credential
❌ PII (이름, 전화, 이메일, 주민번호 등)
❌ 현재 세션에만 유효한 임시 상태
❌ 코드 패턴, 아키텍처 (→ 코드 직접 읽기)
❌ git 히스토리 내용 (→ git log로 확인)
❌ 이미 GEMINI.md에 문서화된 내용
❌ 세션 인수인계 세부 내용 (→ gemini-work-diary.md에 기록)
```

---

## 3. Work Diary 운영 (Gemini 에이전트)

| AI | Work Diary 경로 |
|----|----------------|
| Gemini | `03_ai_notes/work-logs/gemini/gemini-work-diary.md` |

**기록 조건:**
- 의미 있는 작업(파일 생성·수정, 코드 작성, 리서치)을 완료한 후
- 활성 작업 중 `00:00, 12:00, 15:00, 18:00, 21:00` 시각을 지날 때 (checkpoint)
- AI가 작업하지 않은 시간대는 기록하지 않는다

**기록 형식:**
```markdown
## YYYY-MM-DD HH:mm [작업 요약]

- 현재 작업: ...
- 마지막 상태: ...
- 확인/수정 파일: ...
- 검증 결과: ...
- 실패/오류: ...
- 다음 재개 지점: ...
```

**규칙:** 새 파일을 만들지 않는다. 기존 `gemini-work-diary.md` 파일에 이어 쓴다.

**크기 제한:**
- checkpoint 1개는 `2,000`자 이하를 목표로 한다.
- 긴 명령 출력, 긴 파일 목록, 대형 diff, 테스트 전체 로그는 work diary에 붙여 넣지 않는다.
- 상세 근거가 필요하면 별도 report/log 파일을 만들거나 기존 프로젝트 문서를 갱신하고, work diary에는 요약과 Vault 상대 경로만 남긴다.
- active work diary 파일은 `60,000`자 또는 `100 KB`를 넘기기 전에 월별/주제별 rollover 또는 요약본 작성을 검토한다.
- 이미 기준을 넘은 legacy work diary는 원본 보존 대상이다. 사용자의 별도 승인 없이 대량 분할, 삭제, 이동하지 않는다.

---

## 4. 세션 간 컨텍스트 복원

각 세션 시작 시:

```
1. Gemini Work diary(gemini-work-diary.md) 마지막 항목 읽기 → "재개 지점"에서 시작
2. 관련 파일 현재 상태 확인 → Work diary의 "관련 파일" 목록 읽기
3. GEMINI.md 및 전역 설정 확인 → 사용자 피드백, 프로젝트 맥락
4. 미완료 항목 확인 → Work diary의 체크리스트
```

---

## 5. 세션 인수인계가 필요한 상황

```
A. 세션 종료 후 Gemini의 다음 세션이 작업 이어받기
B. 대규모 작업으로 여러 세션에 걸쳐 진행될 때
C. 중단된 작업 상태를 명확히 기록하여 다음 세션의 문맥 손실 방지
```

---

## 6. 세션 인수인계 문서 형식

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

### 관련 파일 (Vault 상대 경로)
- [수정/생성된 파일]

### 주요 결정 사항 (바꾸면 안 되는 것)
- [설계 결정, 사용자 승인 사항]

### 알려진 이슈·주의사항
- [다음 세션이 알아야 할 문제점]

### 재개 지점
다음 세션은 [구체적 위치/파일]에서 [구체적 작업]부터 시작한다.
```

---

## 7. 세션 분할 및 작업 충돌 방지

```
규칙 1: 작업 시작 시 gemini-work-diary.md에 "현재 [파일명] 수정 중" 기록
규칙 2: 완료 후 gemini-work-diary.md 및 관련 문서 갱신
규칙 3: 수정 전 원본 파일 상태 및 diff 확인 후 작업
```

---

## 8. Obsidian Vault 문서 (장기 기억)

Gemini 에이전트가 생성한 공식 문서는 Vault에 저장된다. 세션과 무관하게 영구 보존되는 장기 기억이다.

검색 우선 위치:
```
1. C:\Users\kilak\Desktop\PJ_Harness\01_projects\   (활성 프로젝트)
2. C:\Users\kilak\Desktop\PJ_Harness\03_ai_notes\   (AI 기록)
3. C:\Users\kilak\Desktop\PJ_Harness\90_references\ (참조)
4. C:\Users\kilak\Desktop\PJ_Harness\00_inbox\      (미분류)
```

**규칙:** 작업 시작 전 항상 Vault를 검색하고, 관련 기존 문서를 읽는다.

---

*최초 작성: 2026-05-30 — agent-memory-rules + agent-handoff-protocol 통합*
