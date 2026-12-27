# 괴산 2030 미래혁신 통합 플랫폼 — 웹 v12.2 · 3곳 공통 AES 잠금판

- 구성: `robots.txt` + `index.html`(암호화 셸) + `assets/`(그림 48장 · `report.html`(27쪽 완본 v12.2 보고서) · `viewer_3d.html`(바루봉 정상 2층 구조 3D v04 뷰어) — 둘 다 암호화 셸)
- 버전: **v12.2** (2026-12-28) — 바루봉 정상(183m) 자리 기준. 강가 관문층(새 수전교·달빛 데크·수변 카페·장터)과 봉우리 정상 2층 구조(한지 등대·대형 주차장·케이블카 출발 정류장) · 본안 미선나무 한지 등대와 비교안 1·2 · 슬라이드 20장 · 갤러리 27장 · 27쪽 완본 v12.2 보고서 · 3D 공간연출 v04(진입도로 약 350m 판)
- **암호화**: `index.html` · `assets/report.html` · `assets/viewer_3d.html` 세 HTML 모두 PBKDF2-SHA256(200,000회) + AES-256-GCM. 비밀번호는 문서·스크립트 어디에도 평문으로 적지 않습니다.
- **세션 공유**: `index.html`에서 해제하면 같은 탭 안의 `report.html`·`viewer_3d.html`이 재입력 없이 열립니다(탭을 닫거나 「잠금」 버튼을 누르면 재잠금).
- **검색엔진 차단**: `noindex, nofollow, noarchive, nosnippet, noimageindex` 메타(googlebot 포함) + `robots.txt` `Disallow: /`.
- **잠금 화면 문구**: 「관계자 열람 전용 · 군수님 보고용」

## 3곳 공통 배포 대상

| 곳 | 반영 방법 |
|---|---|
| GitHub Pages `koreaeom-Anold/-goesan-2030-platform` (`main`) | 이 폴더의 `index.html`·`assets/`·`robots.txt` 반영(커밋·푸시, force 금지) |
| 피클 미니앱 | main agent가 `mini-app update` 로 반영 |
| Google AI Studio 번들 | 스테이징 ZIP 그대로 Import — `server.js` 무수정, 상대경로만 사용 |

## 화면 구성

- 상단 「최종 완본 v12.2」 버튼 → 27쪽 보고서 모달(인쇄/PDF 저장 · 새 탭으로 열기).
- 상단 「3D 공간연출」 탭 → `assets/viewer_3d.html` 바루봉 정상 2층 구조 3D v04 뷰어 — 보는 자리 여덟 곳(두 층 한눈에 · 수전교에서 · 카페와 강가 · 오르는 계단 · 봉우리 정상 · 주차장과 정류장 · 전망층 · 하늘에서), 안(본안 한지 등대 · 비교안 1 목조 · 비교안 2 붉은길), 시간대(낮 · 노을 · 밤), 한 바퀴 · 케이블카 타기 · 이름표 · 비교 노선 · 설명 (전체 화면 · 새 창 버튼).
- 「비주얼 요약」 탭 → 20장 슬라이드 뷰어 + 화보 갤러리 27장(현장 사진 합성 1컷 선두 · 바루봉 새 조감도 15컷 · 테마 컷 · 노선도 · 실제 현장 사진).
