# 괴산 2030 미래혁신 통합 플랫폼 — 웹 v11.3 · 3곳 공통 AES 잠금판

- 구성: `robots.txt` + `index.html`(암호화 셸) + `assets/`(이미지·`report.html`(26쪽) · `viewer_3d.html`(3D 뷰어) — 둘 다 암호화 셸)
- 버전: **v11.3** (2026-12-27) — 시안 2·3 제거 · 3D 공간연출 9컷+실사 2컷 · 야간경제·야간관광 명분(P.19)·국내 선례 3곳(P.20)·3D 풀샷 화보 6쪽(P.21~26) · 듀엣 대조 7건 반영(P.9 군 수입 3억 정정·보수값·P.11 22.5억 병기·P.19·P.20·P.23·P.24 다듬기) · 26쪽 보고서 · 인터랙티브 3D 뷰어(타워 A·B·C 선택) 탭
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
- 상단 「3D 공간연출」 탭 → `assets/viewer_3d.html` 인터랙티브 3D 뷰어 — 타워 A·B·C와 낮·노을·밤 전환 (전체 화면 · 새 창 버튼).
- 「비주얼 요약」 탭 → 26장 슬라이드 뷰어(3D 공간연출 9컷 + 실사 합성 2컷 선두) + 화보 갤러리 33장(3D 공간연출 9컷 선두 · 실사 합성 2컷 · 타워 3안 · 테마 컷 · 노선도 · KTO 실사).
