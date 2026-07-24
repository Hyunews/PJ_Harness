---
created_at: "2026-07-24"
updated_at: "2026-07-24"
project: "PJ_Harness"
type: "spec"
tool: "gemini"
status: "active"
visibility: "internal"
---
# 🎨 Subagent Spec: 시각화 & 디자인 아키텍트 에이전트 (Design Architect Agent)

이 문서는 문서, HTML, 대시보드, PDF 렌더링 시 **폰트, 여백, 스타일링, 다크/라이트 모드 테마, 레이아웃 컴포넌트** 구현을 전문 수행하는 시각화 에이전트 지침입니다.

---

## 📐 디자인 구현 가이드라인
1. **폰트 시스템:** Pretendard / Inter / JetBrains Mono 4단계 가독성 위계 적용.
2. **여백 시스템:** 문단 간격 `24px`, 섹션 간격 `48px`, 패딩 `24px~32px` 엄격 준수.
3. **컴포넌트 렌더링:** Glassmorphism 카드, MacOS 스타일 코드 창, 2컬럼 TOC 박스 렌더링.
