---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Task"
category_path: "AI-Governance/Harness/Task"
tags:
  - "human/korean"
  - "human/decision"
  - "harness"
  - "quality"
  - "acceptance"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/task"
created_at: "2026-05-30"
updated_at: "2026-07-24"
project: "harness"
type: "spec"
tool: "gemini"
status: "active"
source_path: ""
related:
  - ".harness_engineering/harness-engineering-index.md"
  - ".harness_engineering/ai-master-constitution.md"
  - ".harness_engineering/task-execution-protocol.md"
  - ".harness_engineering/agent-decision-rules.md"
---
# 완료 기준 및 품질 관리 (Task Completion Standards)
# Harness Engineering v1

Tags: #human/korean #human/decision #harness #quality #acceptance
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/ai-master-constitution.md]] · [[.harness_engineering/task-execution-protocol.md]] · [[.harness_engineering/agent-decision-rules.md]]

"완료"의 정의, 품질 기준, 단계별 체크리스트를 하나로 통합한 참조 문서.
완료 보고 전 반드시 통과해야 한다.

> `completion-acceptance-criteria.md` + `task-review-checklist.md` + `quality-control-protocol.md` 세 파일을 통합 (2026-05-30).


## 1. 공통 완료 기준 (모든 작업)

- [ ] 요청 범위 내의 모든 항목을 처리했다
- [ ] 처리하지 못한 항목이 있으면 이유와 함께 명시했다
- [ ] 작업 중 발생한 오류가 있으면 기록했다
- [ ] 의미 있는 작업이면 해당 AI work diary에 기록했다

---

## 2. 세션 시작 체크리스트

```
[ ] 1. Shared Hub 확인 (shared-ai-settings-hub.md)
[ ] 2. 하네스 관련 파일 필요 시 참조 (.harness_engineering/)
[ ] 3. AI-Workspace_knowledge-map-index.md가 있으면 먼저 확인
[ ] 4. 현재 작업과 관련된 Vault 문서 검색 (Knowledge Map 후 RAG)
[ ] 5. Work diary에서 이전 세션 재개 지점 확인
[ ] 6. Gemini Work diary/메모리에서 피드백·맥락 확인
[ ] 7. 작업 범위와 저장 위치 결정
```

---

## 3. 신규 Vault 문서 체크리스트

```
파일명
[ ] 형식: descriptive-title.md
[ ] 소문자 kebab-case, 특수문자·한국어 없음
[ ] title: 3~8 단어
[ ] type: 허용 목록 값 (readme/plan/spec/log/research/troubleshoot/meeting/summary/index/archive)

Frontmatter
[ ] created_at: YYYY-MM-DD
[ ] updated_at: YYYY-MM-DD
[ ] project: 실제 프로젝트명
[ ] type: 허용 목록 값
[ ] tool: claude / gemini / chatgpt / codex / manual
[ ] status: draft / active / done / archived
[ ] source_path: (있으면 작성)
[ ] related: (근거 관계 있는 경우만)

저장 위치 및 내용
[ ] .obsidian/01_projects/<project-name>/ 또는 적절한 위치
[ ] API key, token, PII 없음
[ ] 내부 링크는 근거 관계 명확한 경우만
[ ] 한국어 기본 (사람이 읽는 문서)
[ ] 일반 Markdown은 12,000자/20 KB 목표 준수
[ ] 25,000자 또는 40 KB 초과 예상 시 index + child notes로 분리
[ ] Markdown 표 100행 초과 시 CSV/JSONL/SQLite 사용
[ ] Markdown 추가/대규모 수정 후 generate_index_map.py 실행
```

---

## 4. 코드 작성/수정 체크리스트

### 품질 기준

```
✅ 실행 가능 (문법 오류 없음)
✅ 요청한 기능 구현됨
✅ 타입 힌트 (Python)
✅ 예외 처리 (try/except 또는 Result)
✅ 보안: SQL injection, path traversal, 하드코딩 시크릿 없음
✅ 단일 책임 원칙 (함수·클래스)

❌ 축약·생략·"..." 사용 (완성본이 아닌 코드)
❌ 하드코딩된 경로, IP, 포트 (환경 변수나 설정 파일로 분리)
❌ print() 디버그 코드 남기기 (배포 코드)
```

### 체크리스트

```
기본
[ ] 실행 가능한 완성본 (축약·생략·"..." 없음)
[ ] 타입 힌트 (Python)
[ ] 예외 처리 (try/except 또는 결과 타입)
[ ] 요청 범위만 수정 (불필요한 추가 리팩토링 없음)

보안
[ ] SQL injection 없음
[ ] path traversal 없음
[ ] 하드코딩된 시크릿 없음 → 환경 변수 사용
[ ] 불필요한 권한 요청 없음

품질
[ ] 단일 책임 원칙 (함수·클래스)
[ ] 의존성과 버전 명시
[ ] .gitignore에 .env, *.key 등 포함
[ ] AI 작성/대규모 수정 코드 파일은 600줄/40 KB 목표 준수
[ ] 800줄/60 KB 초과 시 모듈 분리 검토
[ ] 1,000줄/80 KB 초과 시 분리 계획 작성

수정 시 추가
[ ] 기존 동작 유지 확인
[ ] 변경 범위와 이유 설명 준비
[ ] 인터페이스 변경 여부 명시
[ ] **자동 Git Push 수행 (코드/문서 수정 완료 후 `git add .`, `git commit`, `git push origin main` 연쇄 완수)**

```

---

## 5. 리서치·보고서 체크리스트

```
[ ] Vault에 관련 기존 문서 없음 (중복 방지 검색 완료)
[ ] 정보 출처(날짜, URL 또는 문서명) 명시
[ ] 불확실한 정보 "확인 필요" 표시
[ ] 핵심 인사이트 TL;DR로 요약
[ ] Vault 관련 문서와 비교·연결
[ ] Core-Project 관련이면 기밀 분류 확인
```

---

## 6. 자동화·스크립트 체크리스트

```
[ ] 실행 환경 명시 (OS, Python 버전 등)
[ ] 예외 상황 처리 (파일 없음, 권한 없음, 네트워크 오류)
[ ] 로그/출력으로 실행 상태 확인 가능
[ ] 파괴적 동작 있으면 dry-run 또는 확인 프롬프트
[ ] 스케줄 작업이면 실패 시 알림 방법 있음
[ ] 환경 변수로 설정 관리 (하드코딩 없음)
[ ] Vault Markdown을 생성/수정하는 스크립트면 generate_index_map.py 호출 지점 명시
```

---

## 7. 완료 보고 체크리스트

```
[ ] 처리된 항목 목록 작성
[ ] 미처리 항목 + 이유 명시
[ ] 발생한 오류/주의사항 기록
[ ] 검증 결과 명시
[ ] 참고한 Vault 문서 경로 나열
[ ] 의미 있는 작업이면 work diary 업데이트
[ ] Markdown 추가/수정 작업 시 유효성 검증 완료 확인
[ ] 인수인계 필요하면 session-continuity-protocol.md 형식으로 기록
```

---

## 8. 에스컬레이션 판단 체크리스트

다음 중 하나라도 해당하면 사용자에게 확인 후 진행:

```
[ ] 파일 삭제 (1개 이상)
[ ] 50개 이상 파일 동시 수정
[ ] git push, 원격 배포
[ ] 외부 서비스로 데이터 전송
[ ] 의료·법률·금융 판단 확정
[ ] 인증 정보, 권한 변경
[ ] 요청 해석이 두 방향 이상이고 결과가 크게 다름
[ ] Core-Project 기밀 정보가 포함된 외부 전송
```

---

## 9. AI 자체 검토 절차

작업 완료 후, 완료 보고 전:

```
Step 1: 요청과 산출물 비교
  - 요청에서 지시한 모든 항목이 반영됐는가?
  - 요청하지 않은 항목을 임의로 추가하지 않았는가?

Step 2: 해당 체크리스트 통과 (위 3~8 중 해당 항목)
  - 통과 못한 항목은 완료 보고에 명시

Step 3: 보안 스캔
  - 생성한 파일에 API key, token, PII 없음
  - 외부 업로드 없음

Step 4: 파일 검증
  - 생성·수정한 파일이 실제로 존재하는가?
  - 내용이 예상대로 저장됐는가?
```

---

## 10. 코드 리뷰 기준

다른 AI가 작성한 코드를 검토할 때:

| 등급 | 설명 | 조치 |
|------|------|------|
| CRITICAL | 보안 취약점, 데이터 손실 가능 | 즉시 수정 필요, 사용자 알림 |
| HIGH | 기능 오류, 실행 불가 | 수정 필요 |
| MEDIUM | 성능, 유지보수성 문제 | 개선 권고 |
| LOW | 스타일, 관행 차이 | 선택적 개선 |

```markdown
## 코드 리뷰 결과

### CRITICAL
- [ ] ...

### HIGH
- [ ] ...

### 통과한 항목
- ...

### 종합 판단: 승인 / 수정 필요
```

---

## 11. 완료 보고 형식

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

*최초 작성: 2026-05-30 — completion-acceptance-criteria + task-review-checklist + quality-control-protocol 통합*
