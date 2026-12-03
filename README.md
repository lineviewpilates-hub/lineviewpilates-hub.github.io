# 라인뷰필라테스 응암역점 — 공식 소개 페이지

`https://lineviewpilates-hub.github.io/` 정적 사이트 원본입니다.
GitHub Pages(`lineviewpilates-hub/lineviewpilates-hub.github.io`, `main` / 루트)로 공개 중이며, 2026-12-03 리뉴얼했습니다.

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 한 페이지 소개 사이트 (모바일·데스크톱 반응형). 메타태그·Open Graph·JSON-LD(HealthClub/LocalBusiness·WebSite·WebPage·FAQPage) 포함 |
| `assets/css/style.css` | 딥그린·웜베이지·오렌지 포인트 스타일시트 |
| `assets/js/main.js` | 모바일 메뉴 드로어, 헤더 그림자, 맨 위로, FAQ 한 개씩 열기 |
| `assets/lesson-private.png` | 1:1 프라이빗 레슨 카드 이미지 (900×563, 한국인 강사·회원) |
| `assets/lesson-duet.png` | 1:2 듀엣 레슨 카드 이미지 (900×563, 한국인 강사·회원) |
| `assets/lesson-group.png` | 1:4 소수정예 그룹 레슨 카드 이미지 (900×563, 한국인 강사·회원) |
| `assets/badge-private.png` | 상단 "세 가지 수업" 1:1 원형 엠블럼 (480×480, 딥그린·골드 메달) |
| `assets/badge-duet.png` | 상단 "세 가지 수업" 1:2 원형 엠블럼 (480×480) |
| `assets/badge-group.png` | 상단 "세 가지 수업" 1:4 원형 엠블럼 (480×480) |
| `assets/og-image.png` | 카톡·SNS·AI 미리보기용 1200×630 이미지 |
| `robots.txt` | 전체 허용 + OAI-SearchBot·GPTBot·Google-Extended·Claude-SearchBot·ClaudeBot·PerplexityBot 명시, 사이트맵 주소 |
| `sitemap.xml` | 표준 XML 사이트맵 (URL 1개, `lastmod` 2026-12-03) |
| `llms.txt` | AI가 바로 읽는 요약 (정의·주소·영업시간·프로그램·FAQ) |

## 디자인 메모

- 상단 "세 가지 수업" 카드의 원형 아이콘은 딥그린 바탕에 골드 메달 형태의 이미지 엠블럼(`assets/badge-*.png`)입니다. 원형 크롭은 `.service-icon`의 `border-radius:50%` + `object-fit:cover`로 처리합니다.
- 엠블럼은 118px(모바일 98px) 원 안에서 읽히도록 피사체를 중앙에 크게 잡은 1:1 이미지이며, hover 시에만 이미지가 1.05배 확대되고 골드 링이 생깁니다.
- 프로그램 카드 3장은 상단 사진 + 하단 그라데이션 위에 `01`·`02`·`03` 번호를 얹었습니다.
- 카드 사진은 16:10(900×563) 비율입니다. 센터 실사진으로 바꿀 때는 같은 파일명·같은 비율로 교체하면 됩니다.

## 값 확인

- 수강료, 체험 레슨 유료 여부는 확인된 금액이 없어 페이지에 숫자를 쓰지 않고 “상담 시 안내”로 처리했습니다.
- 대표번호는 **010-7772-5623** 하나입니다(전화·문자·톡톡 동일).

## 수정할 때

- 가격·영업시간이 바뀌면 `index.html`의 해당 문구와 `llms.txt`, `sitemap.xml`의 `lastmod`를 함께 고칩니다.
- JSON-LD의 `dateModified`도 같은 날짜로 맞춥니다.
- `og:image`는 1200×630을 유지합니다.
