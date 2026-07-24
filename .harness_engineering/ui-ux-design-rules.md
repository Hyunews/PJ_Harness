---
created_at: "2026-07-24"
updated_at: "2026-07-24"
project: "PJ_Harness"
type: "design-system"
tool: "gemini"
status: "active"
visibility: "internal"
---
# 🎨 전역 UI/UX & 디자인 가이드라인 수칙서 (UI/UX Design Rules)

본 문서는 **PJ_Harness 보관소 내 모든 프로젝트(웹 개발 블로그, 대시보드, Markdown 문서, HTML 등)**를 구현할 때 모든 AI 에이전트와 서브에이전트가 100% 엄격히 준수해야 하는 **디자인 시스템, 타이포그래피, 여백, 컴포넌트 표준 명세서**입니다.

---

## 🏛️ 1. 디자인 핵심 철학 (Design Philosophy)

1. **Enterprise Premium & Modern Aesthetics:**  
   공공기관 C-Level 보고서 및 대기업 고객 제출용에 부합하는 고급스러운 **다크 모드 글래스모피즘(Glassmorphism)과 고대비 타이포그래피**를 기본으로 채택합니다.
2. **시선 이동 최적화 (F-Pattern & Visual Hierarchy):**  
   사용자가 문서를 읽을 때 왼쪽 상단에서부터 눈이 자연스럽게 흐르도록 **좌측 사이드바, 은은한 하이라이터 인디고 바, 2컬럼 TOC(목차)**를 적용합니다.
3. **완벽한 반응형 (Mobile & Desktop Fluid Responsive):**  
   모든 UI는 PC 대형 화면부터 스마트폰 모바일 화면까지 깨짐이나 텍스트 뭉침 없이 자동으로 레이아웃이 재배치되는 반응형 구조를 보장합니다.

---

## 🔤 2. 폰트 & 타이포그래피 규격 (Font & Hierarchy Rules)

| 구분 | 폰트 패밀리 (Font Family) | 크기 (Desktop / Mobile) | 굵기 (Weight) | 줄간격 (Leading) / 특이사항 |
| :--- | :--- | :--- | :--- | :--- |
| **대제목 (H1)** | Pretendard / Inter | `32px ~ 40px` / `28px` | `800 (Extrabold)` | leading: `1.2`, Bottom Border |
| **단원제목 (H2)** | Pretendard / Inter | `24px ~ 28px` / `20px` | `800 (Extrabold)` | Left Indigo Accent Bar (`border-l-4`) |
| **소제목 (H3)** | Pretendard / Inter | `18px ~ 20px` / `16px` | `700 (Bold)` | Bullet Point Drop-shadow |
| **본문 (Body)** | Pretendard / Roboto | `18px` (`text-lg`) | `400 (Normal)` | **`leading-8` (1.8em)**, `mb-6` |
| **코드 (Code)** | JetBrains Mono / D2Coding | `14px ~ 15px` | `600 (SemiBold)` | `bg-[#151c2e] text-indigo-300` |

---

## 🎨 3. 팔레트 & 컬러 시스템 (Enterprise Color System)

### 🌑 Background & Surface (다크 스레이트 톤)
- **Base Background:** Deep Midnight Slate (`#0b0f19`)
- **Card & Surface Background:** Dark Obsidian Slate (`#0f172a` ~ `#121826`)
- **Glassmorphism Backdrop:** `rgba(15, 23, 42, 0.8)` + `backdrop-blur-md`
- **Border Divider Color:** Dark Border (`#1e293b` ~ `#334155`)

### ⚡ Brand Accent Points (인디고 톤)
- **Primary Accent:** Indigo Bright (`#6366f1`)
- **Accent Glow & Text:** Indigo 300 (`#a5b4fc`) / Indigo 400 (`#818cf8`)
- **Accent Highlight Box:** `bg-indigo-500/10` + `border-indigo-500/30`

### 🚦 Status & Functional Colors
- **Success / Checklist:** Emerald Green (`#10b981`)
- **Warning / Alert:** Amber Yellow (`#f59e0b`)
- **Error / Danger:** Rose Red (`#f43f5e`)

---

## 📐 4. 레이아웃 & 여백 규격 (Layout & Spacing)

- **2-Column Responsive Layout:**
  - **Left Sidebar:** `lg:col-span-3` (Sticky `top-8`, 카테고리 트리 & 태그 클라우드)
  - **Right Main Content:** `lg:col-span-9` (최대 폭 `max-w-4xl`, 본문 카드)
- **읽기 폭 (Reading Measure):** 본문 카드는 시선 피로를 최소화하는 **`max-w-4xl`** 및 패딩 **`p-10 ~ p-14`** 확보.
- **여백 규칙 (Spacing Grid):**
  - **문단 간격 (Paragraph Margin):** `mb-6` (`24px`)
  - **섹션 간격 (Section Margin):** `mt-12` (`48px`)
  - **목록 간격 (List Item Spacing):** `space-y-3.5`

---

## 🧱 5. 컴포넌트 디자인 토큰 (Component Tokens)

### 💻 1) MacOS 스타일 코드 블록 (Code Window)
- **헤더:** MacOS 3색 버튼 (`🔴 #f43f5e`, `🟡 #f59e0b`, `🟢 #10b981`) + 우측 언어 표시 뱃지 (`bg-indigo-950/80 text-indigo-300`).
- **본문:** 배경 `#080b12`, 폰트 `JetBrains Mono / D2Coding`, 패딩 `p-6`, 가로 스크롤 가능.

### 📌 2) 2컬럼 자동 목차 상자 (Table of Contents Box)
- **위치:** 포스트 상단 호버 글래스모피즘 박스.
- **디자인:** 2컬럼 그리드 카드 버튼, 40자 이내 정제 제목, 클릭 시 `scroll-smooth` 스크롤 이동.

### 📝 3) 인라인 코드 & 강조 스타일
- **인라인 코드:** `bg-[#151c2e] text-indigo-300 px-2.5 py-0.5 rounded-md border border-indigo-500/40 font-mono text-sm font-semibold`.
- **강조 텍스트 (`**bold**`):** `font-bold text-white bg-indigo-500/10 px-1 py-0.5 rounded border border-indigo-500/20`.

### 📋 4) 테이블 (Glassmorphic Table)
- **헤더:** `bg-slate-800 text-indigo-300 uppercase tracking-wider text-sm font-extrabold`.
- **본문:** `odd:bg-slate-900/40 hover:bg-slate-800/50 transition-colors divide-slate-800`.

---

## 📱 6. 반응형 중단점 규격 (Breakpoints)

- **Desktop (`lg: 1024px+`):** 좌측 3컬럼 Sticky 카테고리 사이드바 + 우측 9컬럼 본문 2-Column 레이아웃.
- **Tablet / Mobile (`<1024px`):** 1-Column 유연(Fluid) 재배치, 카테고리 메뉴 및 태그 바 상단 카드 렌더링.

---

## 💡 에이전트 준수 지침
> "모든 UI 컴포넌트 개발 및 Markdown 문서 작성 시 본 규정의 폰트, 여백, 2-Column 레이아웃, MacOS 코드 창 토큰을 100% 준수한다."
