# 배프로 흑돼지 — 4개 국어 웹사이트 (SEO · AI 검색 최적화)

제주 서귀포 `배프로 흑돼지`의 소개·메뉴·예약 안내 원페이지 사이트입니다.
디자인·문구·메뉴 데이터는 작업 공간의 `src/site.template.html` 한 파일에 있고,
`tools/build_site.py`가 한국어·영어·중국어·일본어 정적 페이지와 검색 파일을 만듭니다.

> 이 GitHub 저장소에는 **배포본만** 올라가 있습니다(`index.html`·`en.html`·`zh.html`·`ja.html`·
> `llms.txt`·`robots.txt`·`sitemap.xml`·`images/`). 원본 `src/`와 빌드 도구 `tools/`는
> 작업 공간(`site/baepro-heukdwaeji/`)에 있으며, 고친 뒤 다시 빌드해 이곳으로 복사합니다.

## 파일 구성

```
src/site.template.html         원본 (HTML + CSS + JS, 4개 국어 문구·메뉴 데이터 전부)
tools/build_site.py            빌드: index/en/zh/ja.html + llms.txt + robots.txt + sitemap.xml
tools/render_preview.py        미리보기 스크린샷 재생성
tools/verify_site.py           빌드 결과 검증(JSON-LD 파싱·콘솔 오류·이미지·키워드)

index.html                     한국어 (빌드 결과물, 직접 수정 금지)
en.html                        English
zh.html                        中文
ja.html                        日本語
llms.txt                       AI 크롤러용 매장 요약 (4개 국어 메뉴·키워드)
robots.txt                     검색엔진·AI 크롤러 허용 + Sitemap 명시
sitemap.xml                    4개 페이지 + llms.txt, hreflang 상호 링크 포함

images/                        사진 11장
preview-*.png                  미리보기 스크린샷 (배포 제외)
```

## 빌드

```bash
cd site/baepro-heukdwaeji
python3 tools/build_site.py      # 페이지 4개 + llms.txt/robots.txt/sitemap.xml 생성
python3 tools/verify_site.py     # 검증 (JSON, 콘솔 오류, 이미지, 언어별 키워드)
python3 tools/render_preview.py  # 미리보기 PNG 다시 찍기
```

Playwright(Chromium)가 필요합니다. 이 작업 환경에서는 번들 라이브러리를 쓰므로
스크립트가 `LD_LIBRARY_PATH=/workspace/libs/usr/lib/x86_64-linux-gnu`를 자동으로 잡습니다.

빌드 방식: 템플릿을 headless Chromium 으로 열어 언어별로 `applyLang(lang)`을 실행한 뒤
DOM 을 그대로 정적 HTML 로 저장합니다. 그래서 화면에 보이는 본문·메뉴·원산지·FAQ 가
JS 없이도 HTML 에 그대로 들어 있습니다(검색엔진·AI 크롤러가 직접 읽음).

## 배포

```bash
rsync -a --delete \
  --exclude 'preview-*.png' --exclude 'tools/' --exclude 'src/' --exclude 'tmp-*' \
  site/baepro-heukdwaeji/ deploy/baepro-heukdwaeji/
cd deploy/baepro-heukdwaeji && git add -A && git commit -m "..." && git push origin main
```

GitHub Pages: `https://kenzo001bae.github.io/baepro-heukdwaeji/`

## SEO · AI 검색(GEO) 적용 내역

- 페이지마다 `<title>`, `<meta name="description">`, `<meta name="keywords">`,
  canonical, `hreflang`(ko·en·zh-Hans·ja·x-default) 상호 링크
- Open Graph(og:locale·og:image 1600×1067·og:image:alt) + Twitter Card
- geo 메타(`geo.region` KR-49, `geo.position`, `ICBM`) — 네이버 플레이스 좌표
  **33.2527637, 126.5117279** (place id 2061486829, 2026-12-01 확인)
- JSON-LD **Restaurant**: 상호 4개 국어 `alternateName`, 주소·좌표·전화·영업시간
  (월–토 16:00–24:00, 일요일 휴무), `servesCuisine`, `priceRange`, `availableLanguage`,
  `hasMenu`(19개 메뉴·가격), 편의시설, `sameAs`(네이버 플레이스·예약·구글 지도),
  `potentialAction`(네이버 예약)
- JSON-LD **FAQPage**: 9문9답 (위치·주차·영업시간·예약·직접 구워주는 서비스·외국어 메뉴·
  가격·워터에이징·현지인 맛집)
- `llms.txt`: 매장 요약, 좌표, 메뉴·가격, FAQ, 4개 국어 검색어, 출처
- `robots.txt`: 전체 허용 + GPTBot·OAI-SearchBot·PerplexityBot·ClaudeBot·
  Google-Extended 등 주요 AI 크롤러 명시 허용 + Sitemap
- 언어 전환은 페이지 이동 방식: 상단 버튼이 `index.html`·`en.html`·`zh.html`·`ja.html` 링크

### 대상 검색어

| 언어 | 핵심 검색어 |
|---|---|
| 한국어 | 제주도 흑돼지 · 서귀포 흑돼지 · 서귀포 맛집 · 서귀포 흑돼지 맛집 · 서귀포 신시가지 흑돼지 · 제주도 신시가지 맛집 · 제주도 맛집 · 서귀포 혁신도시 맛집 · 제주 워터에이징 흑돼지 · 제주도 현지인 맛집 · 서귀포 현지인 맛집 · 배프로 흑돼지 |
| English | Jeju black pork · Seogwipo black pork · Seogwipo restaurant · Seogwipo black pork restaurant · Seogwipo New Town black pork · Jeju New Town restaurant · Seogwipo BBQ · Jeju Island best restaurant · water-aged Jeju black pork · Jeju local favorite restaurant · Seogwipo local favorite |
| 中文 | 济州岛黑猪肉 · 西归浦黑猪肉 · 西归浦美食 · 西归浦黑猪肉餐厅 · 西归浦新市区黑猪肉 · 济州新市区美食 · 济州岛美食 · 水槽熟成济州黑猪肉 · 济州岛当地人美食 · 西归浦当地人推荐 |
| 日本語 | 済州島黒豚 · 西帰浦黒豚 · 西帰浦グルメ · 西帰浦黒豚レストラン · 西帰浦新市街黒豚 · 済州新市街グルメ · 済州島グルメ · 済州ウォーターエイジング黒豚 · 済州島地元グルメ · 西帰浦地元民おすすめ |

## 화면 구성

1. 첫 화면 — 홀 내부 사진 위에 상호·소개·예약 버튼
2. 영업시간·전화·주소 한 줄 요약
3. 왜 배프로 흑돼지인가 — 6가지 소개 카드
4. **불판 위의 흑돼지** — 음식 사진 6장 갤러리
5. 매장과 숙성고 — 홀·숙성고·야간 외관 3장
6. 메뉴 — 고기류 7 · 추가메뉴 12, 100g당 가격 병기
7. 매장 안내 — Wi-Fi, 리뷰 이벤트, 원산지 표시
8. **자주 묻는 질문** — 9개 (아코디언, 같은 내용이 FAQPage JSON-LD 로도 들어감)
9. 영업시간·오시는 길 — 지도 링크, 외관 사진, 예약 버튼

## 국어 전환

- 상단 오른쪽 **한국어 / English / 中文 / 日本語** 를 누르면 해당 언어 페이지로 이동합니다.
- 각 페이지는 `<html lang>`·제목·설명·본문·메뉴가 그 언어로 **정적으로** 출력되어,
  JS 를 실행하지 않는 검색엔진·AI 크롤러도 내용을 읽습니다.
- 한국어 이외의 페이지에서는 메뉴 이름 아래에 한국어 원문을 함께 보여 줍니다(주문 대조용).

## 들어간 실제 정보

출처: 네이버 플레이스(2026-12-01 확인), 사장님이 보내 주신 매장 칠판 메뉴판 사진(2026-12-01),
사장님이 보내 주신 매장·음식 사진(2026-12-01).

| 항목 | 값 |
|---|---|
| 상호 | 배프로 흑돼지 |
| 주소 | 제주특별자치도 서귀포시 신동로47번길 11, 1층 |
| 좌표 | 33.2527637, 126.5117279 (네이버 플레이스 2061486829) |
| 전화 | 010-6776-3392 |
| 영업시간 | 월–토 16:00–24:00, 라스트오더 23:30, 매주 일요일 정기휴무 |
| 예약 | 네이버 예약, 1~16명, 바로 확정 |
| 주차 | 무료 (가게 앞 3대, 앞 도로·주변 골목) |
| 편의 | 단체석 8~16명, 유아 의자, 대기 공간, 무선 인터넷, 남/녀 화장실 구분, 휠체어 출입·좌석 가능 |
| 결제 | 지역화폐(카드형·모바일형) |
| 반려동물 | 동반 불가 |
| 메뉴 | 19개 (고기류 7, 추가메뉴 12) — 매장 칠판 메뉴판 기준, 100g당 가격 병기 |
| 손님용 Wi-Fi | `cc32gg4364` (사이트에서 복사 버튼 제공) |
| 리뷰 이벤트 | 네이버·구글 리뷰 작성 시 **작성자 1인당** 젓갈 1종(명란젓·어리굴젓·씨앗젓갈 중 선택) 서비스 — 사진 3장 이상 + 글자 100자 이상 |
| 원산지 | 돼지고기·황게 제주·국내산 / 닭발 스웨덴·브라질 / 배추·김치(고춧가루)·쌀 국내산 / 두부 외국산 |

플레이스 ID: `2061486829` · 네이버 예약 사업장 ID: `1777665`

## 사진

- 모든 사진은 매장에서 직접 찍은 실제 사진입니다.
- 음식·외관 사진은 3:2(1600×1067)로 잘라 두었습니다.
- `exterior-night.jpg` — 오픈기념 배너가 없는 야간 외관으로 교체한 사진.

## 자주 고칠 곳

- **메뉴·가격**: `src/site.template.html` 안의 `const MENU = [...]` 배열.
  항목마다 `price`, `weight`(중량), `per100`(100g당 가격), `tag`(도민추천·필수 추천·한정판매),
  `badge`(BEST·HIT)와 언어별 `n`(이름)·`d`(설명)을 고친 뒤 **다시 빌드**합니다.
- **문구**: 같은 파일의 `const T = { ko: {...}, en: {...}, zh: {...}, ja: {...} }`.
- **FAQ**: `id="faq"` 섹션의 `<details>` 목록 + 위 `T` 의 `faq.q1`~`faq.q9`·`faq.a1`~`faq.a9`.
- **검색용 제목·설명·키워드**: `tools/build_site.py` 의 `PAGES` 사전.
- **Wi-Fi 비밀번호**: 템플릿의 `<code id="wifiPw">cc32gg4364</code>`.
- **원산지**: `const ORIGIN = [...]` 배열(4개 국어).
- **사진 교체**: `images/` 안의 파일을 같은 이름으로 바꾸면 됩니다.
- **지도·예약 링크**: `https://map.naver.com/p/entry/place/2061486829`,
  `https://m.booking.naver.com/booking/17/bizes/1777665/items/8214064`.

고친 뒤에는 반드시 `python3 tools/build_site.py` → `python3 tools/verify_site.py` 순서로
다시 빌드·검증하고, 위 배포 명령으로 올립니다.
