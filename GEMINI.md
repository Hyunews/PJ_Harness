# 🌐 GEMINI.md — Gemini AI 에이전트 전역 환경 지침 (Multi-Environment & Machine Rules)

이 문서는 회사 PC, 집 PC 등 **서로 다른 개발 환경에서 Git을 통해 이 보관소(`PJ_Harness`)를 동기화하여 사용할 때 Gemini AI 에이전트가 지켜야 하는 동적 환경 적응 수칙**입니다.
Gemini 에이전트는 세션 부팅 시 이 문서를 자동으로 로드하며, 절대 `D:\` 등 외부 경로를 사용하지 않고 현재 최상위 루트(`C:\Users\kilak\Desktop\PJ_Harness`)만을 진실의 원천(Canonical Source)으로 삼습니다.

---

## 1. 최상위 루트 경로 고정 원칙 (Canonical Vault Root)

모든 프로젝트 소스 코드, 기획 문서, 데이터, 노트는 오직 아래 최상위 루트 디렉터리 내에 위치합니다.

### 📍 Vault & 소스 코드 통합 절대 경로

```text
C:\Users\kilak\Desktop\PJ_Harness\
├── 01_projects\          (모든 소스코드 및 프로젝트 spec 위치)
├── 02_documents\         (기술 노트 및 학습 지식 보관소)
├── 03_ai_notes\          (작업 일지 및 세션 명령 히스토리 대장)
├── 90_references\        (대기업/공공기관 시각화 표준 보관소)
└── .harness_engineering\ (하네스 행위 규칙 및 서브에이전트 스펙)
```

⚠️ **경로 생성 금지 수칙:**
- `D:\`, `D:\01_Projects`, `D:\ObsidianVault` 등 외부에 절대로 폴더를 만들거나 접근하지 않는다.
- 모든 작업 작업 공간(Cwd)은 `C:\Users\kilak\Desktop\PJ_Harness` 및 그 하위 폴더로 100% 강제한다.

---

## 2. 세션 시작 및 종료 시 인수인계 수칙

### 🔄 세션 시작 시 (Git Pull 후)
1. **Work Diary 읽기:** `03_ai_notes/work-logs/gemini/gemini-work-diary.md` 최신 항목 파악.
2. **세션 히스토리 대장 파악:** `03_ai_notes/session-command-history.md` 최근 명령 내역 확인.

### 💾 세션 종료 시 (Git Push 전)
1.오늘 작업 내역 및 수정된 파일들을 `gemini-work-diary.md` 및 `session-command-history.md`에 최종 승인 기록.

---

## 3. 단일 창구 소통 & 개발 서브에이전트 자동 위임 규약 (Single Point of Contact & Auto Delegation)

사용자는 오직 메인 에이전트(Director Agent)하고만 단일 창구로 소통하며, 개발 사안은 메인 에이전트가 개발 서브에이전트에게 자동 하달합니다.

---

## 4. 자동 Git Push & 릴리즈 수행 철칙 (Auto Git-Push Policy)

사용자가 코드나 문서를 수정·보완해 달라고 지시하여 수정을 완수한 후에는, 사용자가 별도로 "푸시해 줘"라고 말하지 않더라도 **에이전트가 알아서 연쇄적으로 `git add .`, `git commit`, `git push origin main`을 실행하여 GitHub 및 Vercel 라이브 사이트에 즉시 자동 적용**시킵니다.

---

## 💡 Gemini 에이전트 요약 지침
> "모든 프로젝트와 파일은 오직 `C:\Users\kilak\Desktop\PJ_Harness` 루트 아래에만 생성하며, 외부에 `D:\` 폴더를 생성하는 행위는 엄격히 금지한다. 코드 수정 후에는 항상 깃 푸시까지 알아서 완수한다."
