---
category: "AI-Governance"
major_category: "AI-Governance"
middle_category: "Harness"
minor_category: "Security"
category_path: "AI-Governance/Harness/Security"
tags:
  - "human/korean"
  - "human/warning"
  - "human/decision"
  - "harness"
  - "security"
  - "category/ai-governance"
  - "category/ai-governance/harness"
  - "category/ai-governance/harness/security"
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
  - ".harness_engineering/ai-master-constitution.md"
---
# <span style="color:#dc2626">보안 정책 (Security Policy)</span>
# Harness Engineering v1

Tags: #human/korean #human/warning #human/decision #harness #security
관련 문서: [[.harness_engineering/harness-engineering-index.md]] · [[.harness_engineering/harness-change-history.md]] · [[.obsidian/01_projects/ai-workspace/shared-ai-settings-hub.md]] · [[.obsidian/01_projects/ai-workspace/unified-agent-boot-protocol.md]] · [[.harness_engineering/ai-master-constitution.md]]

AI 에이전트가 반드시 준수해야 하는 보안 규칙.
ai-master-constitution.md 제2조의 세부 구현이다.




## 1. 절대 금지 (저장 금지 항목)

어떤 형태로도 Markdown, 코드, 주석, 로그에 저장하지 않는다:

```
❌ API key / API secret
❌ OAuth token, refresh token, access token
❌ password, passphrase
❌ private key (RSA, EC, SSH)
❌ cookie, session token
❌ 주민번호, 여권번호, 운전면허번호
❌ 전화번호, 이메일 (Core-Project 직원·고객)
❌ 실명, 생년월일 (비식별 처리 전)
❌ 신용카드 번호, 계좌번호
❌ Core-Project 내부 IP, 내부 도메인, 서버 정보 (공개 승인 전)
```

---

## 2. 코드 보안 규칙

### 입력값 검증

```python
# ❌ 금지 패턴
query = f"SELECT * FROM users WHERE id = {user_input}"

# ✅ 안전 패턴
query = "SELECT * FROM users WHERE id = %s"
cursor.execute(query, (user_input,))
```

```python
# ❌ 금지 패턴 (path traversal)
file_path = os.path.join(base_dir, user_filename)

# ✅ 안전 패턴
file_path = os.path.realpath(os.path.join(base_dir, user_filename))
if not file_path.startswith(os.path.realpath(base_dir)):
    raise ValueError("경로 이탈 감지")
```

### 환경 변수 사용

```python
# ❌ 금지
API_KEY = "sk-abc123..."

# ✅ 안전
import os
API_KEY = os.environ.get("OPENAI_API_KEY")
if not API_KEY:
    raise RuntimeError("OPENAI_API_KEY 환경 변수가 설정되지 않았습니다")
```

### 의존성 보안

```
✅ 최신 안정 버전 사용
✅ requirements.txt에 버전 고정
✅ 알려진 취약점이 있는 버전 사용 금지
✅ 불필요한 패키지 포함 금지
```

---

## 3. 파일 시스템 보안

```
✅ 파일 작업 전 경로 유효성 확인
✅ 심볼릭 링크 악용 방지 (realpath 사용)
✅ 임시 파일은 작업 후 정리
❌ 세계 쓰기 가능 권한 (777) 설정 금지
❌ Vault 외부에 민감 데이터 파일 저장 금지
```

---

## 4. 외부 통신 보안

```
✅ HTTPS만 사용 (HTTP 금지)
✅ 인증서 검증 비활성화 금지 (verify=False)
✅ 외부 전송 전 데이터에 PII 포함 여부 확인
❌ 사용자 승인 없이 외부 API로 데이터 전송 금지
❌ 로그에 API 응답 원문 전체 저장 금지 (민감 데이터 포함 가능)
```

---

## 5. Core-Project 기밀 처리

```
✅ Core-Project 기밀은 Vault 내부에서만 처리
✅ 기밀 문서는 23_Core-Project/ 폴더에만 저장
❌ Core-Project 직원 정보, 사업 계획, 미공개 기술을 Vault 외부 업로드 금지
❌ AI 응답에 Core-Project 기밀 정보 포함 금지 (공개 저장소 등)
```

기밀 정의 기준: `23_Core-Project/company-confidential-profile.md`

---

## 6. 의료 데이터 보안 (의료 관련 프로젝트 시 적용)

> Sample-Project(선박용 의료 지원 시스템)는 2026-05-29 기준 종료된 과거 프로젝트다.
> 향후 의료 관련 프로젝트 진행 시 아래 규칙을 적용한다.

```
✅ 의료 판단은 지원(Support) 정보로만 제공
❌ 진단 확정 또는 처방 자동화로 표현 금지
❌ 환자 데이터에 PII 포함 금지 (비식별 처리 필수)
❌ 의료 데이터를 외부 AI API로 전송 금지 (로컬 추론만)
```

---

## 7. 보안 위반 감지 시 즉각 조치

```
1. 현재 작업 즉시 중단
2. 위반 내용과 범위 파악
3. 사용자에게 즉시 알림 (P0 등급)
4. 노출된 경우: revoke/rotation 방법 안내
5. Markdown에 포함된 경우: 해당 내용 제거
6. git history에 포함된 경우: git-filter-repo 안내
7. 재발 방지 방법 작성 후 work diary에 기록
```

---

## 8. .gitignore 권고 항목

코드 프로젝트에 항상 포함:

```
.env
.env.local
.env.*.local
*.key
*.pem
*.p12
*.pfx
secrets/
credentials/
__pycache__/
*.pyc
.DS_Store
```

---

*최초 작성: 2026-05-29*




