# 괴산 2030 미래혁신 통합 플랫폼 — 웹 v11.4 · 3곳 공통 AES 잠금판

- 구성: `robots.txt` + `index.html`(암호화 셸) + `assets/`(이미지·`report.html`(26쪽 v11.3 보고서) · `viewer_3d.html`(실전 3안 3D v03 뷰어) — 둘 다 암호화 셸)
- 버전: **v11.4** (2026-12-27) — 실전 3안 3D 공간연출 v03 뷰어(A 미선나무 한지 등대 · B 느티나무 목조 파빌리온 · C 달천 달빛 붉은길 + 기준안 시안 1 달빛 계단) · 실전 3안 야간 조감도 3컷을 슬라이드·갤러리 최상단에 추가(슬라이드 29장 · 갤러리 36장) · 3D 공간연출 9컷+실사 2컷 유지 · 26쪽 보고서는 v11.3 정본 그대로 · 시안 2·3 미포함
- **암호화**: `index.html` · `assets/report.html` · `assets/viewer_3d.html` 세 HTML 모두 PBKDF2-SHA256(200,000회) + AES-256-GCM. 비밀번호는 문서·스크립트 어디에도 평문으로 적지 않습니다.
- **세션 공유**: `index.html`에서 해제하면 같은 탭 안의 `report.html`·`viewer_3d.html`이 재입력 없이 열립니다(탭을 닫거나 「잠금」 버튼을 누르면 재잠금).
- **검색엔진 차단**: `noindex, nofollow, noarchive, nosnippet, noimageindex` 메타(googlebot 포함) + `robots.txt` `Disallow: /`.
- **잠금 화면 문구**: 「관계자 열람 전용 · 군수님 보고용」

## 3곳 공통 배포 대상

| 곳 | 반영 방법 |
|---|---|
| GitHub Pages `koreaeom-Anold/-goesan-2030-platform` (`main`) | 이 폴더의 `index.html`·`assets/`·`robots.txt` 반영(커밋·푸시, force 금지) |
| 피클 미니앱 `2a102867-3c53-4c98-9a64-3458a8543a1f` | main agent가 `mini-app update` 로 반영 |
| Google AI Studio 번들 | 스테이징 ZIP 그대로 Import — `server.js` 무수정, 상대경로만 사용 |

## 화면 구성

- 상단 「최종 완본 v11.3」 버튼 → 26쪽 보고서 모달(인쇄/PDF 저장 · 새 탭으로 열기).
- 상단 「3D 공간연출」 탭 → `assets/viewer_3d.html` 실전 3안 3D v03 뷰어 — 안(A 한지 등대 · B 목조 파빌리온 · C 붉은길 · 시안 1 달빛 계단, 시안 1에서는 타워 A·B·C), 시점(전체 · 다리에서 · 카페와 강가 · 하늘에서 · 전망층 · 정류장), 시간대(낮 · 노을 · 밤), 한 바퀴 · 케이블카 타기 · 이름표 · 비교 노선 · 설명 (전체 화면 · 새 창 버튼).
- 「비주얼 요약」 탭 → 29장 슬라이드 뷰어(실전 3안 3컷 + 3D 공간연출 9컷 + 실사 합성 2컷 선두) + 화보 갤러리 36장(실전 3안 3컷 선두 · 3D 공간연출 9컷 · 실사 합성 2컷 · 타워 3안 · 테마 컷 · 노선도 · KTO 실사).
