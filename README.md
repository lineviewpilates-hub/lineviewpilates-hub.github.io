# 라인뷰필라테스 응암역점 — 공식 소개 페이지

이 폴더는 `https://lineviewpilates-hub.github.io/` 에 배포된 정적 사이트의 원본입니다.
외부 라이브러리·폰트·스크립트를 쓰지 않아 파일만 올리면 바로 동작합니다.
배포 상태: **공개 중** (GitHub Pages, `lineviewpilates-hub/lineviewpilates-hub.github.io`, `main` / 루트, 2026-12-03 확인)

## 파일

| 파일 | 역할 |
|---|---|
| `index.html` | 한 페이지 소개 사이트 (모바일·데스크톱 반응형). 메타태그·Open Graph·JSON-LD(LocalBusiness/HealthClub·FAQPage) 포함 |
| `robots.txt` | 전체 허용 + OAI-SearchBot·GPTBot·Google-Extended·Claude-SearchBot·ClaudeBot·PerplexityBot 명시, 사이트맵 주소 |
| `sitemap.xml` | 표준 XML 사이트맵 (URL 1개) |
| `llms.txt` | AI가 바로 읽는 요약 (정의·주소·영업시간·프로그램·FAQ) |
| `assets/og-image.png` | 카톡·SNS·AI 미리보기용 1200×630 이미지 |

## 배포 방법 (GitHub Pages)

1. GitHub에서 새 저장소를 만듭니다. 이름은 **정확히** `lineviewpilates-hub.github.io` (Public).
   → 이 이름이어야 `https://lineviewpilates-hub.github.io/` 로 열립니다.
2. 이 폴더의 파일을 저장소 최상위에 올립니다. (`index.html`이 루트에 있어야 함)
3. 저장소 **Settings → Pages → Build and deployment** 에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)` 로 저장합니다.
4. 1~2분 뒤 아래 주소를 확인합니다.
   - `https://lineviewpilates-hub.github.io/`
   - `https://lineviewpilates-hub.github.io/robots.txt`
   - `https://lineviewpilates-hub.github.io/sitemap.xml`
   - `https://lineviewpilates-hub.github.io/llms.txt`
5. 공개 후 색인 등록
   - Google Search Console: 속성 추가 → 소유 확인 → `sitemap.xml` 제출
   - 네이버 서치어드바이저: 사이트 추가 → `sitemap.xml` 제출
   - 네이버 플레이스 ‘정보’ 탭의 홈페이지 항목, 스페이스클라우드·당근 등 외부 프로필에 이 주소를 넣습니다.

## 공개 전에 사장님 확인이 필요한 값

아래는 확인되지 않아 페이지에 **숫자를 쓰지 않고 “상담 시 안내”로 처리**했습니다.

1. 1:1 / 1:2 / 1:4 1회 금액, 3개월·6개월 회차권 금액 (블로그에 쓴 “1만원대”가 그룹 1회인지)
2. 체험 레슨이 유료인지 무료인지 (지금은 “무료 체형분석 상담”만 안내)

대표번호는 **010-7772-5623** 하나로 통일했습니다(전화·문자·톡톡 동일). 2026-12-03 반영.

## 수정할 때

- 가격·영업시간이 바뀌면 `index.html`의 해당 문구와 `llms.txt`, `sitemap.xml`의 `lastmod`를 함께 고칩니다.
- JSON-LD의 `dateModified`도 같은 날짜로 맞춥니다.
- 사진을 넣게 되면 `assets/`에 추가하고, `og:image`는 1200×630을 유지합니다.
