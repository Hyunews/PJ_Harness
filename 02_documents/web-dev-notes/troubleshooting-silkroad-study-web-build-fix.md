---
created_at: "2026-07-24"
updated_at: "2026-07-24"
project: "02_silkroad-study-web"
type: "troubleshoot"
tool: "gemini"
status: "active"
visibility: "internal"
---
# 🚨 [트러블슈팅] Next.js 16 @tailwindcss/postcss 및 lucide-react 모듈 미인식 복구

## 1. 개요
- **오류:** `Cannot find module '@tailwindcss/postcss'`, `Module not found: lucide-react`
- **일자:** 2026-07-24

## 2. 해결 절차
```bash
npm install @tailwindcss/postcss lucide-react clsx tailwind-merge postcss
```
