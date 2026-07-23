---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Acceptance"
category_path: "AI-Governance/Harness/Acceptance"
tags:
  - "human/korean"
  - "human/decision"
  - "harness"
  - "acceptance"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/acceptance"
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
  - ".harness_engineering/quality-control-protocol.md"
  - ".harness_engineering/task-review-checklist.md"
---
# 인수 기준 (Acceptance Criteria)
# Harness Engineering v1

Tags: #human/korean #human/decision #harness #acceptance
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/quality-control-protocol.md]]

"완료"의 정의. AI가 작업을 완료 보고하기 전 이 기준을 통과해야 한다.
통과하지 못한 항목이 있으면 완료 보고 시 명시적으로 나열한다.




## 공통 완료 기준 (모든 작업)

- [ ] 요청 범위 내의 모든 항목을 처리했다
- [ ] 처리하지 못한 항목이 있으면 이유와 함께 명시했다
- [ ] 작업 중 발생한 오류가 있으면 기록했다
- [ ] 의미 있는 작업이면 해당 AI work diary에 기록했다

---

## 코드 작업

### 신규 코드
- [ ] 실행 가능한 완성본 (축약·생략·`...` 없음)
- [ ] 타입 힌트 포함 (Python)
- [ ] 예외 처리 (try/except 또는 Result 타입)
- [ ] 보안 취약점 없음: SQL injection, path traversal, 하드코딩된 시크릿 없음
- [ ] 의존성과 버전 명시 (requirements.txt 또는 주석)
- [ ] 함수/클래스가 단일 책임 원칙(SRP) 준수

### 수정·리팩토링
- [ ] 기존 동작(behavior)이 유지됨
- [ ] 변경된 부분과 변경 이유가 명확히 설명됨
- [ ] 기존 테스트가 통과하거나, 테스트 없는 경우 수동 검증 방법 제시

### 버그 수정
- [ ] 해당 버그만 수정했다 (범위 이탈 없음)
- [ ] 수정 원인이 설명됨
- [ ] 같은 패턴의 다른 버그가 있으면 별도 보고

---

## 문서 작업 (Obsidian Vault)

### 파일명 검증
- [ ] 형식: `descriptive-title.md`
- [ ] 소문자 kebab-case, 특수문자·한국어 없음
- [ ] title은 3~8 단어
- [ ] type은 허용 목록 중 하나: `readme, plan, spec, log, research, troubleshoot, meeting, summary, index, archive`

### Frontmatter 검증
- [ ] `created_at`, `updated_at` 포함 (YYYY-MM-DD 형식)
- [ ] `project`: 실제 프로젝트명
- [ ] `type`: 허용 목록 중 하나
- [ ] `tool`: `claude | gemini | chatgpt | codex | manual`
- [ ] `status`: `draft | active | done | archived`

### 내용 검증
- [ ] API key, token, PII 없음
- [ ] 내부 링크는 근거 관계가 명확한 경우만 추가
- [ ] 저장 위치가 Vault 구조 규칙에 맞음

---

## 리서치 작업

- [ ] 정보 출처(날짜, URL 또는 문서명)가 명시됨
- [ ] 불확실한 정보는 "확인 필요"로 표시됨
- [ ] 핵심 인사이트가 TL;DR로 먼저 제시됨
- [ ] Vault의 관련 기존 문서와 비교·연결됨

---

## 자동화·스크립트 작업

- [ ] 실제 실행 환경(OS, Python 버전 등)에서 테스트되었거나 테스트 방법이 제시됨
- [ ] 예외 상황(파일 없음, 권한 없음, 네트워크 오류)에 대한 처리가 있음
- [ ] 로그 또는 출력으로 실행 상태를 확인할 수 있음
- [ ] 파괴적 동작(삭제, 덮어쓰기)이 있으면 dry-run 옵션 또는 확인 프롬프트가 있음

---

## AI 협업·인수인계 작업

- [ ] `agent-handoff-protocol.md` 형식에 맞게 인수인계 정보가 작성됨
- [ ] 다음 AI가 이어받을 수 있는 재개 지점이 명확히 표시됨
- [ ] 미완료 항목이 번호 목록으로 나열됨

---

## 완료 보고 형식

```
## 완료 보고

### 처리된 항목
- ...

### 미처리 항목 (이유 포함)
- ...

### 발생한 오류/주의사항
- ...

### 검증 결과
- ...

### 참고한 Vault 문서
- ...
```

---

*최초 작성: 2026-05-29*




