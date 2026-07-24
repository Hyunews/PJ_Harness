---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Protocol"
category_path: "AI-Governance/Harness/Protocol"
tags:
  - "human/korean"
  - "harness"
  - "quality"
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
  - ".harness_engineering/completion-acceptance-criteria.md"
  - ".harness_engineering/agent-security-policy.md"
---
# 품질 관리 프로토콜 (Quality Control Protocol)
# Harness Engineering v1

Tags: #human/korean #harness #quality
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/completion-acceptance-criteria.md]]

AI가 산출물을 검증하고 품질을 유지하는 표준 절차.
"완료" 보고 전 반드시 통과해야 하는 검증 단계를 정의한다.




## 1. 코드 품질 기준

### 필수 (모든 코드)

```
✅ 실행 가능 (문법 오류 없음)
✅ 요청한 기능 구현됨
✅ 타입 힌트 (Python)
✅ 예외 처리 (try/except 또는 Result)
✅ 보안: SQL injection, path traversal, 하드코딩 시크릿 없음
✅ 단일 책임 원칙 (함수·클래스)
```

### 권장 (복잡한 코드)

```
✅ 시간/공간 복잡도 주석 (O-notation, 임계 구간)
✅ docstring (비명시적 public API)
✅ 로그 또는 출력으로 실행 상태 확인 가능
✅ requirements.txt 또는 의존성 명시
```

### 금지 (코드에서)

```
❌ 축약·생략·"..." 사용 (완성본이 아닌 코드)
❌ 하드코딩된 경로, IP, 포트 (환경 변수나 설정 파일로 분리)
❌ 커밋 금지 파일에 시크릿 포함
❌ print() 디버그 코드 남기기 (실제 배포 코드에서)
```

---

## 2. 문서 품질 기준

### 구조 검증

```
✅ 파일명: descriptive-title.md 형식
✅ frontmatter: 필수 6개 필드 모두 포함
✅ 저장 위치: Vault 구조 규칙에 맞음
✅ 내부 링크: 실제 존재하는 파일만 링크
✅ type: 허용 목록 값
✅ 날짜: YYYY-MM-DD 형식
```

### 내용 검증

```
✅ TL;DR 또는 핵심 요약이 문서 앞부분에 있음
✅ 불확실한 정보에 "확인 필요" 표시
✅ 출처가 있는 정보는 출처 명시
✅ API key, PII, credential 없음
```

### 언어 기준

```
✅ 사람이 읽는 문서: 한국어 기본
✅ 코드, 경로, API 이름: 영어 유지
✅ 혼용 가능: 기술 용어는 영문 원문 + 한국어 설명
```

---

## 3. AI 자체 검토 절차

작업 완료 후, 완료 보고 전:

```
Step 1: 요청과 산출물 비교
  - 요청에서 지시한 모든 항목이 반영됐는가?
  - 요청하지 않은 항목을 임의로 추가하지 않았는가?

Step 2: 품질 체크리스트 통과
  - completion-acceptance-criteria.md 해당 항목 확인
  - 통과 못한 항목은 완료 보고에 명시

Step 3: 보안 스캔
  - 생성한 파일에 API key, token, PII 없음
  - 외부 업로드 없음

Step 4: 파일 검증
  - 생성·수정한 파일이 실제로 존재하는가?
  - 내용이 예상대로 저장됐는가?
```

---

## 4. 코드 리뷰 기준

다른 AI가 작성한 코드를 검토할 때:

### 심각도 분류

| 등급 | 설명 | 조치 |
|------|------|------|
| CRITICAL | 보안 취약점, 데이터 손실 가능 | 즉시 수정 필요, 사용자 알림 |
| HIGH | 기능 오류, 실행 불가 | 수정 필요 |
| MEDIUM | 성능, 유지보수성 문제 | 개선 권고 |
| LOW | 스타일, 관행 차이 | 선택적 개선 |

### 리뷰 보고 형식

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

## 5. 문서 리뷰 기준

완성된 Vault 문서 검토 시:

```
파일명 규칙 ✅/❌
frontmatter 완성 ✅/❌
저장 위치 적합 ✅/❌
내용 정확성 ✅/❌ (확인 가능한 경우)
보안 (PII, 시크릿 없음) ✅/❌
링크 유효성 ✅/❌
```

---

## 6. 회귀 방지

수정 작업 후 기존 기능이 깨지지 않는지 확인:

```
1. 수정된 파일의 주변 코드 확인
2. 수정이 영향을 주는 다른 파일 확인
3. 인터페이스(함수 시그니처, API 엔드포인트) 변경 여부 보고
4. 기존 테스트가 있으면 통과 여부 확인
```

---

*최초 작성: 2026-05-29*




