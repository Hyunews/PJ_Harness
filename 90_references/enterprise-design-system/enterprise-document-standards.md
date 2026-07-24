---
created_at: "2026-07-24"
updated_at: "2026-07-24"
project: "PJ_Harness"
type: "guide"
tool: "gemini"
status: "active"
visibility: "internal"
---
# 🏛️ 공공기관 & 대기업 임직원 제출용 문서 표준 시스템 (Enterprise Document Standards)

본 문서는 공공기관 및 대기업 C-Level 보고, 대외 고객 제출용 문서와 웹 대시보드를 제작할 때 모든 AI 에이전트가 완벽히 준수해야 하는 **시각화, 폰트, 여백, 문맥 짜임새 통합 표준 명세서**입니다.

---

## 🎨 1. 폰트 & 타이포그래피 (Typography Hierarchy)

대기업/공공기관 표준 폰트는 **시각적 신뢰감, 명확성, 높은 가독성**을 최우선으로 합니다.

| 영역 | 한국어 권장 폰트 | 영문/숫자 권장 폰트 | 폰트 크기 / 줄간격 |
| :--- | :--- | :--- | :--- |
| **문서 제목 (H1)** | Pretendard Bold / 본고딕 Bold | Inter / Outfit Bold | `32px ~ 40px` (leading: `1.2`) |
| **섹션 제목 (H2)** | Pretendard SemiBold | Inter SemiBold | `24px ~ 28px` (leading: `1.3`) |
| **서브 제목 (H3)** | Pretendard Medium | Inter Medium | `18px ~ 20px` (leading: `1.4`) |
| **본문 (Body)** | Pretendard Regular / 나눔바른고딕 | Roboto / Inter Regular | `16px ~ 18px` (leading: `1.8`) |
| **코드 / 데이터** | D2Coding / Naver D2 | JetBrains Mono / Fira Code | `14px ~ 15px` (leading: `1.6`) |

---

## 🎨 2. 색상 체계 (Color Palette)

시각적 피로를 줄이고 전문성을 극대화하는 **3-Tone Enterprise Palette**를 적용합니다.

* **Primary (신뢰 & 권위):** `Deep Navy (#0f172a)` / `Royal Slate (#1e293b)` / `Indigo Point (#6366f1)`
* **Secondary (보조 & 정보):** `Teal Green (#14b8a6)` / `Cyan Highlight (#06b6d4)`
* **Background & Surface:**
  * **Dark Theme:** Base `#0b0f19`, Surface `rgba(17, 24, 39, 0.8)` (Glassmorphism)
  * **Light Theme:** Base `#f8fafc`, Surface `#ffffff` (Clean Slate Border)

---

## 📐 3. 여백 & 레이아웃 규격 (Spacing & Layout Grid)

공공기관 보고서 및 대기업 문서의 가독성 핵심은 **정교한 여백(Negative Space)**입니다.

- **문서 최대 폭 (Max-Width):** `1024px` ~ `1200px` (시선 이동 피로 최적 폭)
- **문단 간 여백 (Paragraph Gap):** `24px` (`1.5rem`)
- **섹션 간 여백 (Section Gap):** `48px` ~ `64px` (`3rem` ~ `4rem`)
- **컴포넌트 내 패딩 (Card Padding):** `24px` ~ `32px` (`1.5rem` ~ `2rem`)

---

## 📝 4. 글의 짜임새 (Text Structure Rules)

공공기관 및 대기업 문서는 **개조식(Bullets) + 결론 우선 방식(Pyramid Principle)**을 준수합니다.

1. **상단 요약 (Executive Summary):** 3줄 이내의 핵심 결론 및 시사점 우선 배치.
2. **명확한 두괄식 구조:** 모든 섹션의 첫 문장에 핵심 메시지 기술.
3. **기호 표기 표준:**
   - 1단계: `■` 또는 `1.`
   - 2단계: `□` 또는 `1.1`
   - 3단계: `-` 또는 `가.`
