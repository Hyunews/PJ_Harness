---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Memory"
category_path: "AI-Governance/Harness/Memory"
tags:
  - "human/korean"
  - "human/decision"
  - "harness"
  - "memory"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/memory"
created_at: "2026-05-29"
updated_at: "2026-06-05"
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
  - ".harness_engineering/agent-handoff-protocol.md"
---
# 메모리 규칙 (Memory Rules)
# Harness Engineering v1

Tags: #human/korean #human/decision #harness #memory
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/agent-handoff-protocol.md]]

AI가 세션 간 정보를 유지하는 방법을 정의한다.
각 AI의 메모리 시스템은 다르므로 도구별로 구분한다.




## Claude Code 메모리 시스템

**저장 위치:** `C:\Users\사용자\.claude\projects\D--ObsidianVault\memory\`

**메모리 유형과 저장 기준:**

### user (사용자 프로필)
저장 대상: 사용자 역할, 선호도, 기술 수준, 반복 패턴
저장 형식:
```markdown
---
name: user-profile
description: 사용자 기술 수준, 작업 스타일 요약
metadata:
  type: user
---
내용
```

### feedback (피드백)
저장 대상: "이렇게 하지 마", "이 방식이 좋았다" 등 명시적·묵시적 피드백
저장 기준: 수정 지시 또는 비명시적 확인 모두 포함
구조:
```markdown
규칙: ...
Why: 사용자가 준 이유
How to apply: 적용 시점과 범위
```

### project (프로젝트 맥락)
저장 대상: 현재 작업 상태, 진행 중인 이슈, 결정 사항
주의: 빠르게 변하므로 자주 업데이트, 절대 날짜로 저장

### reference (외부 참조)
저장 대상: 자주 참조하는 외부 시스템 위치, 문서 경로

---

## 저장하지 않는 정보

```
❌ API key, token, password, credential
❌ PII (이름, 전화, 이메일, 주민번호 등)
❌ 현재 세션에만 유효한 임시 상태
❌ 코드 패턴, 아키텍처 (→ 코드 직접 읽기)
❌ git 히스토리 내용 (→ git log로 확인)
❌ 이미 CLAUDE.md에 문서화된 내용
❌ 인수인계 세부 내용 (→ work diary에 기록)
```

---

## Work Diary (모든 AI 공통)

Work diary는 메모리와 다르다. 세션 간 인수인계를 위한 로그다.

**Claude:** `03_ai_notes/work-logs/claude/claude-work-diary.md`  
**Gemini:** `03_ai_notes/work-logs/gemini/gemini-work-diary.md`  
**Codex:** `03_ai_notes/work-logs/codex/codex-work-diary.md`

**기록 조건:**
- 의미 있는 작업(파일 생성·수정, 코드 작성, 리서치)을 완료한 후
- 활성 작업 중 `00:00, 12:00, 15:00, 18:00, 21:00` 시각을 지날 때 (checkpoint)
- 사용자가 컴퓨터를 사용하지 않았거나 AI 작업이 없던 시간대는 기록 안 함

> **범위 명확화 (time-based checkpoint vs no-time-based-trigger):** 위 다섯 개 시각(`00:00/12:00/15:00/18:00/21:00`)의 work diary 체크포인트는 **활성 작업 중일 때 명시적으로 허용된다**. shared-ai-settings-hub 및 unified-agent-boot-protocol의 "no time-based triggers" 규칙은 자율적 self-scheduling / cron 기반 self-wakeup(에이전트가 스스로 깨어나 작업을 시작하는 것)을 금지하는 것이며, **이 work diary 체크포인트를 금지하는 것이 아니다.** 유휴 시간대에는 어떤 항목도 기록하지 않는다.

**기록 형식:**
```markdown
## YYYY-MM-DD HH:mm [작업 요약]

- 현재 작업: ...
- 마지막 상태: ...
- 확인/수정 파일: ...
- 검증 결과: ...
- 실패/오류: ...
- 잘 된 점: ...
- 다음 재개 지점: ...
```

**크기 제한:**
- checkpoint 1개는 `2,000`자 이하를 목표로 한다.
- 긴 명령 출력, 긴 파일 목록, 대형 diff, 테스트 전체 로그는 work diary에 붙여 넣지 않는다. 별도 report/log 파일 또는 터미널 검증 요약으로 남긴다.
- active work diary 파일은 `60,000`자 또는 `100 KB`를 넘기기 전에 월별/주제별 rollover 또는 요약본 작성을 검토한다.
- 이미 기준을 넘은 legacy work diary는 원본 보존 대상이다. 사용자의 별도 승인 없이 대량 분할, 삭제, 이동하지 않는다.

---

## Obsidian Vault 문서 (장기 기억)

AI가 생성한 공식 문서는 Vault에 저장된다.
Vault는 세션과 무관하게 영구 보존되는 장기 기억이다.

검색 우선 위치:
```
1. D:\ObsidianVault\01_projects\   (활성 프로젝트)
2. D:\ObsidianVault\03_ai_notes\   (AI 기록)
3. D:\ObsidianVault\90_references\ (참조)
4. D:\ObsidianVault\00_inbox\      (미분류)
```

**규칙:** 작업 시작 전 항상 Vault를 검색하고, 관련 기존 문서를 읽는다.

---

## 세션 시작 체크리스트

```
1. 전역 설정 파일 확인 (CLAUDE.md 자동 로드됨)
2. Shared Hub 확인 (shared-ai-settings-hub.md)
3. 이 하네스 참조 (.harness_engineering/)
4. Vault에서 관련 문서 검색
5. Work diary에서 이전 세션 상태 확인
6. Claude Code memory에서 피드백/프로젝트 맥락 확인
```

---

*최초 작성: 2026-05-29*



