---
created_at: "2026-07-24"
updated_at: "2026-07-24"
project: "01_dev-learning-blog"
type: "troubleshoot"
tool: "gemini"
status: "active"
visibility: "internal"
---
# 🚨 [트러블슈팅] Next.js Cannot find module 'lucide-react' 런타임 에러 원인 및 복구 가이드

## 1. 개요
- **오류:** `Cannot find module 'lucide-react'` (HTTP 500 Server Error)
- **일자:** 2026-07-24

## 2. 원인
- 소스 코드 경로 이전 시 이전 디렉터리가 바인딩된 `.next` 빌드 캐시와 신규 `node_modules` 간의 Turbopack 모듈 매핑 미스매치.

## 3. 해결 복구 절차
```powershell
# 1. .next 캐시 삭제
Remove-Item .next -Recurse -Force

# 2. 패키지 재설치
npm install lucide-react gray-matter clsx tailwind-merge @tailwindcss/typography

# 3. 개발 서버 재기동
npm run dev
```
