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
  - "execution"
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
  - ".harness_engineering/agent-decision-rules.md"
  - ".harness_engineering/task-completion-standards.md"
---
# 작업 실행 프로토콜 (Task Execution Protocol)
# Harness Engineering v1

Tags: #human/korean #human/decision #harness #execution
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/agent-decision-rules.md]]

AI가 작업을 시작부터 완료까지 처리하는 표준 절차.




## 세션 부팅 순서

```
1. 현재 사용자 요청과 활성 시스템 지시 확인
2. 전역 설정 파일 로드 (GEMINI.md 및 AGENTS.md 등 — 자동)
3. Shared AI Settings Hub 확인
4. 이 하네스(.harness_engineering/) 관련 파일 참조
5. Vault에서 작업 관련 기존 문서 검색
6. 관련도 높은 문서 읽기
7. Work diary에서 이전 세션 재개 지점 확인
8. 작업 범위와 저장 위치 결정
```

---

## 작업 실행 흐름

### 단계 1: 요청 분석

```
- 무엇을 만들거나 수정하거나 조사하는가?
- 요청 범위가 명확한가? 불명확하면 가정 명시 또는 확인
- 에스컬레이션 조건(agent-decision-rules.md)에 해당하는가?
- 어느 AI의 주 역할 영역인가? (agent-role-definitions.md)
```

### 단계 2: Vault 사전 검색 (RAG 우선)

Vault에는 **의미 검색(RAG) 인덱스**가 구축되어 있다. 파일명 키워드 검색보다 먼저 RAG 쿼리를 사용한다.

```bash
# 기본 검색 (top 5)
python D:\ObsidianVault\.rag\query.py "검색 키워드"

# 더 많은 결과
python D:\ObsidianVault\.rag\query.py "검색어" --top 8

# 프로젝트 필터
python D:\ObsidianVault\.rag\query.py "검색어" --project core-project

# 문서 타입 필터
python D:\ObsidianVault\.rag\query.py "검색어" --type spec

# JSON 출력 (파싱 필요시)
python D:\ObsidianVault\.rag\query.py "검색어" --json
```

결과에서 `similarity >= 0.5` 이상인 문서를 우선 읽는다.  
DB 업데이트(새 파일 추가 후): `python D:\ObsidianVault\.rag\ingest.py`

```
Vault 검색 절차:
1. RAG 쿼리로 의미 유사 문서 탐색
2. similarity 높은 문서 Read로 읽기
3. 기존 문서가 있으면 중복 방지
4. 저장 위치 확인 (.obsidian/01_projects/<project> 또는 다른 위치)
5. `40 KB` 초과 파일은 전체 읽기 전에 headings, `rg`, line window로 필요한 범위를 먼저 좁힘
```

### 단계 3: 작업 실행

**문서 작업:**
```
1. 파일명 결정 (descriptive-title.md)
2. 저장 위치 확인
3. frontmatter 작성
4. 내용 작성
5. AI context size budget 확인
   - 일반 Markdown: 12,000자/20 KB 목표
   - 25,000자 또는 40 KB 초과 예상 시 index + child notes로 분리
6. 내부 링크 추가 (근거 관계 명확한 경우만)
```

**코드 작업:**
```
1. 기존 코드 파악 (관련 파일 읽기)
2. 변경 최소 범위 결정
3. 구현 (요청 범위만)
4. 자체 검증 (문법, 타입, 보안)
5. 코드 크기 확인
   - AI 작성/대규모 수정 파일: 600줄/40 KB 목표
   - 800줄/60 KB 초과 시 모듈 분리 검토
   - 1,000줄/80 KB 초과 시 분리 계획 필수
6. 변경 사항 설명 준비
```

**리서치 작업:**
```
1. 기존 Vault 리서치 확인 (중복 방지)
2. 정보 수집 (WebSearch, WebFetch)
3. 출처 기록
4. 인사이트 정리
5. Vault 문서로 저장
```

### 단계 4: 자체 검증 및 RAG DB 자동 갱신

```
- task-completion-standards.md 해당 체크리스트 통과 확인
- 처리 못한 항목 있으면 이유와 함께 메모
- 보안 검사: API key, PII 없음 확인
- 파일 크기 검사: 신규/수정 Markdown과 AI 작성/대규모 수정 코드가 size budget을 지키는지 확인
- [필수] Vault 내 파일을 하나라도 생성/수정/삭제했다면, 사용자에게 보고하기 전에 AI가 스스로 다음 명령을 실행하여 RAG DB를 최신화할 것:
  python D:\ObsidianVault\.rag\ingest.py
```

### 단계 5: 완료 보고

```
## 완료 보고

### 처리된 항목
- (처리한 것 목록)

### 미처리 항목
- (못 한 것 + 이유)

### 발생한 오류/주의사항
- (오류, 예외, 알아야 할 것)

### 참고한 Vault 문서
- (Vault 상대 경로)
```

### 단계 6: Work Diary 업데이트

의미 있는 작업이면 해당 AI work diary에 기록:
```
C:\Users\kilak\Desktop\PJ_Harness\03_ai_notes\work-logs\<agent>\<work-diary>.md
```

---

## 도구 사용 우선순위 (Gemini 기준)

| 목적 | 1순위 | 2순위 | 금지 |
|------|-------|-------|------|
| **Vault 의미 검색** | `python .rag/query.py` | Grep | — |
| 파일 읽기 | Read | — | cat (Bash) |
| 파일 쓰기 | Write/Edit | — | echo > (Bash) |
| 파일명 패턴 검색 | Glob, Grep | — | find (Bash) 단독 |
| Vault 조작 | mcp__obsidian__* | Read/Write | — |
| 시스템 정보 | PowerShell | Bash | — |

---

## 병렬 실행 규칙

독립적인 작업(의존성 없음)은 병렬로 실행하여 속도를 높인다:
```
✅ 병렬: 여러 파일 동시 읽기, 독립된 파일 동시 생성
✅ 병렬: 여러 검색 쿼리 동시 실행
❌ 병렬: 이전 결과가 필요한 순서 있는 작업
❌ 병렬: 같은 파일에 동시 쓰기
```

---

## 중단·재시작 규칙

작업이 중단될 때:
1. 현재까지 완료된 항목을 work diary에 기록
2. 재개 지점을 명확히 명시
3. 미완료 항목 목록 작성

재시작 시:
1. Work diary에서 재개 지점 확인
2. 완료된 파일 상태 확인 (중복 방지)
3. 미완료 항목부터 재개

---

*최초 작성: 2026-05-29*




