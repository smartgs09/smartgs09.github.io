# 스마트건설공구 홈페이지

건설기계 · 공구 **임대 · 수리 · 판매** 전문점 「스마트건설공구」의 무료 홍보용 한 페이지 웹사이트입니다.
프레임워크 없이 순수 HTML/CSS/JS 한 파일로 만들어져 있어, 파일을 그대로 열거나 폴더째 무료 호스팅에 올리면 바로 동작합니다.

## 배포 완료

- **주소: <https://smartgs09.github.io/>** (GitHub Pages, 저장소 `smartgs09/smartgs09.github.io`, `main` 브랜치 루트에서 배포, HTTPS 적용)
- 2026-11-30 배포. 파일을 고쳐 이 저장소에 올리면 1~2분 뒤 사이트에 반영됩니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 홈페이지 전체 (HTML + CSS + JS + 구조화 데이터 포함) |
| `logo.png` | 매장 로고 가로형 (원본 `smart-logo-horizontal.png` 복사본, 1367×232) |
| `favicon.png` | 브라우저 탭 아이콘 (로고의 톱니 심볼) |
| `apple-touch-icon.png` | 아이폰 홈 화면 추가용 아이콘 |
| `og-image.png` | 카카오톡·네이버·SNS 공유 시 보이는 1200×630 미리보기 이미지 |
| `images/equipment/` | 장비 사진을 넣는 폴더 (아래 '장비 사진 바꾸기' 참고) |
| `robots.txt` | 검색엔진 수집 허용 설정 (사이트맵 주소 포함) |
| `sitemap.xml` | 검색엔진용 사이트맵 (`https://smartgs09.github.io/`) |
| `.nojekyll` | GitHub Pages가 파일을 그대로 올리도록 하는 빈 파일 |
| `README.md` | 이 문서 |

## 장비 사진 바꾸기 (가장 효과 큰 수정)

보유 장비 목록은 **정사각형 카드 + 카테고리 심볼**로 나옵니다. 실제 기계 사진이 준비되면 파일만 연결하면 바로 바뀝니다.

1. 사진을 정사각형(1:1)으로 잘라 `images/equipment/` 폴더에 넣습니다. (가로 800px 이상, JPG/WebP 권장)
2. `index.html`을 열고 `var PHOTOS = {` 를 찾아 아래처럼 한 줄 추가합니다.

```js
var PHOTOS = {
  "1톤 진동로라": "images/equipment/1ton-roller.jpg",
  "마루·타일 바닥제거기": "images/equipment/floor-remover.jpg",
  "고압 세척기": "images/equipment/pressure-washer.jpg"
};
```

3. 저장하고 다시 올리면 해당 카드만 사진으로 바뀝니다. (앞의 `//` 주석을 지워야 적용됩니다)
   장비 이름은 사이트의 보유 장비 목록에 적힌 이름과 똑같이 써 주세요.

## 1. 내 컴퓨터에서 바로 보기

`index.html` 파일을 더블클릭하면 브라우저에서 바로 열립니다. (인터넷이 연결되어 있으면 Noto Sans KR 웹폰트까지 자동으로 불러옵니다. 폰트를 못 불러와도 PC·휴대폰에 기본 설치된 한글 폰트로 보입니다.)

## 2. 무료로 인터넷에 올리기 (3가지 중 하나만 하면 됩니다)

### 방법 A. Netlify Drop — 가장 쉽고 빠름 (가입 없이 1분)

1. <https://app.netlify.com/drop> 접속
2. `smart-gonggu-site` **폴더째** 화면에 끌어다 놓기
3. `https://랜덤이름.netlify.app` 주소가 바로 생깁니다
4. 사이트 이름을 바꾸려면 가입 후 Site settings → Change site name (예: `smart-gonggu` → `https://smart-gonggu.netlify.app`)

### 방법 B. Cloudflare Pages — 속도가 빠르고 무료 (가입 필요, 신용카드 불필요)

1. <https://dash.cloudflare.com> 가입 → 왼쪽 메뉴 **Workers & Pages** → **Create** → **Pages** → **Upload assets**
2. 프로젝트 이름 입력(예: `smart-gonggu`) → `smart-gonggu-site` 폴더 안의 파일들을 업로드 → **Deploy site**
3. `https://smart-gonggu.pages.dev` 주소가 생깁니다

### 방법 C. GitHub Pages — 코드 관리까지 함께

1. GitHub에서 새 저장소(Public)를 만들고 `index.html`, `logo.png` 등 파일을 업로드
2. 저장소 **Settings → Pages → Build and deployment → Source: Deploy from a branch**, Branch: `main` / `/ (root)` 선택 후 저장
3. 1~2분 뒤 `https://아이디.github.io/저장소이름/` 에서 열립니다

## 3. 배포 후 꼭 해 주세요 (10분)

1. 🔴 **주소 확정 후 `index.html` 안의 주석 두 곳 수정** → 2026-11-30 배포 시 완료
   - `canonical` = `https://smartgs09.github.io/`
   - `og:image` · `twitter:image` = `https://smartgs09.github.io/og-image.png`
2. **네이버 서치어드바이저** <https://searchadvisor.naver.com> → 사이트 등록 → `naver-site-verification` 메타태그 값을 `index.html`의 주석 위치에 붙여넣기
3. **구글 서치콘솔** <https://search.google.com/search-console> → URL 접두어로 사이트 추가 → `google-site-verification` 메타태그 붙여넣기
4. **네이버 플레이스(스마트스토어/지도) 정보와 똑같이** 상호·주소·전화번호·영업시간을 유지하세요. 검색 노출에 가장 큰 영향을 줍니다.
5. `robots.txt`의 사이트맵 주소와 `sitemap.xml` → 배포 시 `https://smartgs09.github.io/`로 완료

## 4. 내용을 고칠 때 (자주 쓰는 위치)

| 바꾸고 싶은 것 | 파일 안에서 찾을 문자열 |
|---|---|
| 전화번호 | `0507-1467-9967` (전부 바꾸면 됩니다. `tel:0507-1467-9967` 포함) |
| 영업시간 | `06:30`, `18:00`, `12:00` (히어로 한 줄 안내·영업시간 표·FAQ에 반복) |
| 주소 | `가마산로 396`, `신길동 355-590` |
| 장비 목록 추가·삭제 | `var EQUIPMENT = [` 아래 목록 (이름 `n`, 태그 `tags`, 설명 `note`) |
| 강점 문구 | `<!-- ===================== 강점` 아래 카드들 |
| 네이버·카카오 지도 링크 | `map.naver.com`, `map.kakao.com` |

장비를 추가하면 검색·카테고리 탭·개수 표시가 자동으로 따라갑니다. (별도 수정 불필요)

## 5. 이 사이트에 들어간 기능

- 실시간 장비 검색 (이름·카테고리·태그 동시 검색) + 카테고리 탭 필터 + 결과 개수 표시 + 결과 없음 안내
- 히어로에 영업시간 한 줄 안내 (`월~금 06:30~18:00 · 토 06:30~12:00`, 시계 아이콘 + 텍스트) — 버튼 모양·배경 없음, 320px부터 한 줄 유지
- 모바일 하단 고정 `📞 전화 문의 0507-1467-9967` 바 + 길찾기 버튼
- 원터치 전화 연결(`tel:`) 링크 11곳
- 네이버 지도 / 카카오맵 / 카카오맵 길찾기 링크, 주소 복사 버튼
- '오시는 길' 섹션 상단에 매장 위치 지도(Google Maps iframe, `loading="lazy"`, 반응형) — 지도 데이터는 TMap 기준
- SEO: title·description·Open Graph·Twitter 카드·JSON-LD(LocalBusiness + FAQPage)·robots.txt
- 반응형: 320px 휴대폰부터 1920px 모니터까지 가로 스크롤 없음
- 접근성: 본문 최소 17~18px, 버튼 48~64px, 키보드 포커스 표시, `prefers-reduced-motion` 대응, 인쇄용 스타일

## 6. 참고

- 외부 의존성은 Google Fonts(Noto Sans KR) 하나뿐입니다. 폰트가 차단된 환경에서도 시스템 한글 폰트로 정상 표시됩니다.
- 이미지·글꼴·스크립트를 모두 포함해도 전체 용량이 1MB 미만이라 휴대폰 데이터로도 빠르게 열립니다.
- 사이트 내용은 매장에서 확인해 주신 정보(상호·주소·전화·영업시간·취급 장비·강점)만으로 구성했습니다. 배달·주차·결제 방법 등 확인되지 않은 내용은 넣지 않았습니다.


## 수정 이력

- **2026-11-30 (2차 수정)**: 히어로의 실시간 영업 상태 알약(`지금 영업 중` / `지금은 영업 종료` / `영업 준비 중` + `오늘 06:30 ~ 18:00`)을 완전히 제거하고, 그 자리에 시계 아이콘과 `월~금 06:30~18:00 · 토 06:30~12:00` 한 줄 텍스트로 정리(버튼처럼 보이지 않게). 관련 CSS·JS(한국 시간 계산·1분 갱신)도 삭제. 보이는 `영업시간` 라벨은 빼서 320~1920px 모두 한 줄로 유지하고, 화면 읽기용 라벨만 sr-only로 남김.
- **2026-11-30 (1차 수정)**:영업 상태에서 '남은 시간' 제거, '일 휴무' 색 강조 제거(모든 요일 동일 스타일), 요약 바 첫 칸 문구를 '넉넉한 반납 시간 · 오전 출고도 다음 날 같은 시간까지'로 변경, '고치다'를 '수리하다'로 통일, 선택 이유에 구매(신품 수량 무관·중고 전화 문의) 안내 추가, '매장 안'→'업체에 상주하는', '함께 정하는 수리'→'의논하는 수리', 특화 장비에 연삭기·고압세척기·발전기·동력분무기·수중펌프 추가, 보유 장비를 정사각형 사진 카드 그리드로 개편(모바일 2열·PC 4~5열), 수리 서비스 문구 정리(진동로라 언급 삭제), 수리 인용문 수정, 영업시간 표 '오늘'·'일 휴무' 하이라이트 삭제, 카드 결제·세금계산서(요청 시)·신품/중고 구매 안내 추가.
