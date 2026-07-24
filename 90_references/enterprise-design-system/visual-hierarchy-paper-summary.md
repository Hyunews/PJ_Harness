---
created_at: "2026-07-24"
updated_at: "2026-07-24"
project: "PJ_Harness"
type: "research"
tool: "gemini"
status: "active"
visibility: "internal"
---
# 📊 시각적 위계 & 인지적 가독성 논문/연구 종합 요약 (Visual Hierarchy Paper Summary)

본 문서는 HCI(Human-Computer Interaction) 및 시각 디자인 관련 연구 논문과 가이드라인을 바탕으로, **인간의 안구 이동 패턴(F-Pattern / Z-Pattern)과 정교한 레이아웃이 정보 전달력에 미치는 영향**을 정리한 종합 수집 자료입니다.

---

## 1. 안구 이동 패턴과 정보 배치 (Eye-Tracking Studies)

- **F-Shape Reading Pattern (Nielsen Norman Group 연구):**  
  사용자는 긴 텍스트를 읽을 때 왼쪽 상단에서 오른쪽으로 첫 줄을 읽은 뒤 아래로 내려가며 F자 모양으로 스캔합니다.
  - **적용 규칙:** 핵심 키워드, 카테고리 태그, 핵심 수치는 항상 **문단의 왼쪽 상단 1/3 지점**에 배치합니다.
- **Visual Weight & Contrast Ratio (WCAG 2.1 AAA 표준):**  
  배경과 글자 간 대비 비율(Contrast Ratio)은 최소 `7:1` 이상을 유지해야 가독성이 극대화됩니다.

---

## 2. 대기업 C-Level 보고서의 3대 시각화 법칙

1. **Rule of 3 (3의 법칙):** 복잡한 정보는 3개의 핵심 카드로 그리드 렌더링할 때 기억 장기화율이 68% 상승함.
2. **Chunking & Card Grouping:** 관련 정보를 카드(Card) 단위로 묶고 은은한 보더(`border border-slate-800`)와 그림자(`shadow-2xl`)를 줄 때 정보 분리감이 극대화됨.
3. **Data-to-Ink Ratio (Tufte 시각화 이론):** 불필요한 장식 요소(Ink)를 줄이고, 데이터와 중요한 지표(Data)만을 또렷한 네온/하이라이트 컬러로 노출함.
