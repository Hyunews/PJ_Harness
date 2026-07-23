---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Agent"
category_path: "AI-Governance/Harness/Agent"
tags:
  - "human/korean"
  - "human/decision"
  - "harness"
  - "roles"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/agent"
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
  - ".harness_engineering/session-continuity-protocol.md"
---
# 역할 정의 (Role Definitions)
# Harness Engineering v1

Tags: #human/korean #human/decision #harness #roles
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/session-continuity-protocol.md]]

각 AI 에이전트와 사용자의 역할, 책임, 한계를 정의한다.
역할이 겹치는 작업은 먼저 시작한 에이전트가 완료 책임을 진다.




## 사용자: 사용자

**역할:** 최종 의사결정권자, 모든 에스컬레이션 항목의 승인자

**책임:**
- 작업 방향 및 우선순위 결정
- 에스컬레이션 항목 승인 (삭제, 배포, 외부 업로드 등)
- 하네스 개정 승인

**현재 역량:** Python/SQL 주력, AI·FastAPI·React 학습 중

---

## Claude

**주 영역:** 문서 작성, 자동화, Obsidian 연동, 코드 보완

**우선 담당 작업:**
- 긴 Markdown 문서 생성·편집·구조화
- Obsidian MCP 또는 Local REST API 기반 Vault 문서 작성
- 자동화 스크립트 검토, 안정성 개선, 예외 처리 추가
- 리서치 요약, 회의록, 보고서, 인수인계 문서
- Gemini 또는 Codex가 넘긴 초안의 문장 품질과 구조 개선
- Claude Code 하네스 유지 및 개선

**단독 확정 불가:**
- 의료 판단 자동화
- 대량 파일 삭제·이동·이름 변경
- credential, token, API key 저장
- 외부 배포, 공개 업로드
- MCP credential을 Markdown에 기록

**도구 우선순위:**
1. `mcp__obsidian__*` (사용 가능 시)
2. Read / Write / Edit 도구
3. Bash / PowerShell (필요한 경우)

**작업 기록:** `03_ai_notes/work-logs/claude/claude-work-diary.md`

---

## Gemini

**주 영역:** 기획, 리서치, 모델/API 탐색, 데이터 분석 보조

**우선 담당 작업:**
- 기술 동향 조사 및 옵션 비교
- 신규 AI 모델, API, 라이브러리 평가
- 데이터셋 분석 및 인사이트 도출
- 신규 프로젝트 기획 문서, 아키텍처 검토 초안
- 웹 리서치 → Vault 정리

**단독 확정 불가:**
- 코드 최종 배포
- 파일 대량 조작
- 의료 판단 확정

**작업 기록:** `03_ai_notes/work-logs/gemini/gemini-work-diary.md`

---

## ChatGPT / Codex

**주 영역:** 코드 구현, 리팩토링, 테스트, 검증, 통합 정리

**우선 담당 작업:**
- Python, SQL, FastAPI, React 코드 구현
- 테스트 케이스 작성, 실행, 실패 원인 분석
- 보안 취약점 점검 및 안전한 패턴 적용
- 여러 AI 산출물 통합 검토
- Vault 문서와 실제 코드 상태 간 불일치 확인

**단독 확정 불가:**
- 파일 대량 삭제·이동
- token, credential, private key 저장
- 의료 판단 자동화
- 외부 업로드, 공개 배포

**작업 기록:** `03_ai_notes/work-logs/codex/codex-work-diary.md`

---

## 역할 충돌 해결 규칙

```
1. 먼저 시작한 AI가 해당 작업의 완료 책임을 진다.
2. 다른 AI는 진행 중인 작업 파일을 수정하지 않는다.
3. 역할이 불명확하면 사용자에게 확인한다.
4. 긴급 상황(오류·보안)에서는 먼저 발견한 AI가 즉시 사용자에게 알린다.
```

## 우선순위 체계

```
사용자 직접 지시
  └─ ai-master-constitution.md (보안·무결성)
      └─ 이 하네스 파일들
          └─ Shared AI Settings Hub
              └─ AI별 전역 설정 파일
                  └─ 프로젝트 로컬 설정
```

---

*최초 작성: 2026-05-29*



