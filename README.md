# KNOW

AI 기반 도서 탐색 및 통합 지식관리 앱

Version: v0.4.2

- 검색어 자동 확장 (지원 주제), 사용자 대체 검색어
- Google Books 429 요청 제한 대응 및 Open Library 순차 대체 검색
- 검색원별·검색어별 결과와 오류 진단
- 기존 로컬 데이터 및 배포 주소 유지

### Deployment retry

2026-12-05: Cloudflare Pages initialization failed twice with `Failed: unable to submit build job` before repository cloning. Retry the existing v0.4.2 release without changing the app code, service worker, storage keys, or deployment address. Production deployment remains unverified until Cloudflare confirms success.
