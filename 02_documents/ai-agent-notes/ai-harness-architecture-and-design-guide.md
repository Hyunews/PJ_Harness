---
created_at: "2026-07-24"
updated_at: "2026-07-24"
project: "01_dev-learning-blog"
type: "note"
tool: "gemini"
status: "active"
visibility: "internal"
---
# 🤖 하네스 엔지니어링 규칙 구조 및 아키텍처 설계 지침

이 문서는 Gemini 단일 AI 에이전트 운영을 위해 정립된 20개 하네스 행동 규칙과 멀티 환경 동적 적응 메커니즘을 요약한 핵심 가이드 노트입니다.

---

## 🎯 핵심 구성 요소
1. **P0 헌법 (`ai-master-constitution.md`):** 환각 방지, 수동 승인 안전선, 검증 명령 강제.
2. **세션 연속성 (`gemini-work-diary.md`):** 세션 시작/종료 시 일지를 통한 업무 문맥 연속 복원.
3. **전역 환경 지침 (`GEMINI.md`):** 회사/집 PC 경로 차이 무질문 자율 감지 및 `01_projects/` 통합 경로 적용.
4. **Quartz 4 & RAG 대비:** 내부 위키링크(`[[link]]`) 강화 및 `12,000자` Context Budget 준수.
