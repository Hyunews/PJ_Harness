---
created_at: "2026-07-24"
updated_at: "2026-07-24"
project: "01_dev-learning-blog"
type: "troubleshoot"
tool: "gemini"
status: "active"
visibility: "internal"
---
# ⚡ [트러블슈팅] Next.js dev 모드 초기 접속 지연 원인 및 React cache 최적화

## 1. 현상
- `npm run dev` 개발 서버 기동 후 `http://localhost:3000` 최초 접속 시 로딩 속도가 2~3초가량 소요됨.

## 2. 원인
1. **Next.js Dev JIT On-Demand Compilation:** 개발 모드는 첫 방문 시 컴포넌트, Tailwind CSS, JS 모듈을 온디맨드로 실시간 번들링함.
2. **반복 마크다운 IO 파싱:** `getAllPosts()` 호출 시 마다 38개 마크다운 파일을 디스크에서 읽어옴.

## 3. 조치
- `src/lib/posts.ts`에 React `cache()` 및 In-Memory 캐시 변수를 적용하여 38개 마크다운 디스크 파싱을 최초 1회로 제한함.
