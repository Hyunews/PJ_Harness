---
created_at: "2026-07-24"
updated_at: "2026-07-24"
project: "01_dev-learning-blog"
type: "note"
tool: "gemini"
status: "active"
visibility: "internal"
---
# 🌐 웹 개발 기술 스택 및 주요 라이브러리 정의 가이드

이 문서는 모던 개발 블로그 프로젝트(`01_dev-learning-blog`) 구축에 채택된 프레임워크, 언어, 라이브러리 및 배포 플랫폼의 개념과 도입 사유를 정리한 기술 노트입니다.

---

## 🛠️ 1. 프레임워크 & 언어
- **Next.js (App Router):** React 기반 풀스택 프레임워크, Server Components로 빠른 마크다운 렌더링 지원.
- **TypeScript:** 정적 타입 검사로 포스트 파싱 데이터 안정성 확보.

## 🎨 2. UI & 스타일링
- **TailwindCSS:** Utility-first CSS로 다크 글래스모피즘 인터페이스 구현.
- **lucide-react:** 경량 아이콘 컴포넌트 라이브러리.

## 📄 3. 데이터 파서
- **gray-matter:** 마크다운 YAML Frontmatter 파싱 유틸리티.
- **clsx / tailwind-merge:** 조건부 스타일 클래스 병합 유틸리티.

## 🚀 4. 배포 플랫폼
- **Vercel:** GitHub CI/CD 자동 연동 및 무료 SSL 에지 배포.
