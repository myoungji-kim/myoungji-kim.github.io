# ddingji.com

띵지의 미니 실험실 홈 화면입니다. `main`에 푸시하면 https://ddingji.com 에 바로 반영됩니다.

| 위치 | 내용 |
|---|---|
| `index.html` | 홈 화면 |
| `about/` | 띵지 소개(ddingji.com/about) |
| `season/` | 계절마다 하나씩 더하는 콘텐츠를 모아 보는 화면(ddingji.com/season) |
| `season/2027/sheep/` | 2027년 1월 붉은 양의 해(ddingji.com/season/2027/sheep) |
| `season/2026/snowball/` | 2026년 12월 스노우볼(ddingji.com/season/2026/snowball) |
| `season/2026/`, `season/2027/` | 연도까지만 친 주소를 `season/`으로 넘깁니다 |
| `snowball/` | 옛 스노우볼 주소. 새 주소로 넘기고 공유 미리보기를 남겨 둡니다. 지우지 않습니다 |
| `404.html` | 없는 주소에서 나오는 화면. `ddingcut` 저장소에도 같은 파일이 있어 같이 고칩니다 |
| `img/` | 화면에 쓰는 그림. `og.png`, `og-snowball.jpg`, `og-sheep.jpg`는 링크를 공유할 때 나오는 그림 |
| `fonts/` | 원티드 산스와 라이선스(SIL OFL 1.1) |
| `brand/` | 로고 PNG(흰 배경, 투명 배경). SVG 원본은 `img/ddingji-logo.svg` |
| `DESIGN.md` | 적용된 디자인: 색, 글자 크기, 부품 |
| `CNAME` | ddingji.com 연결. 지우면 주소 연결이 끊어집니다 |
| `robots.txt`, `sitemap.xml` | 검색 로봇에게 알려 주는 페이지 주소 목록 |
| `google6862821d70cc0252.html` | Google 검색 도구의 소유 확인 파일. 지우면 확인이 풀립니다. 네이버 확인 태그는 `index.html`의 `<head>`에 있습니다 |

## 새 작업물 넣기

- 작은 게임이나 실험: 폴더를 만들고 그 안에 `index.html`을 둡니다. 폴더 이름이 주소가 됩니다(`timer/` → `ddingji.com/timer/`).
- 큰 프로그램: 저장소를 따로 만들고 GitHub Pages를 켭니다. 저장소 이름이 주소가 됩니다.
- `ddingcut` 폴더는 만들지 않습니다. `ddingji.com/ddingcut/`은 [ddingcut](https://github.com/myoungji-kim/ddingcut) 저장소가 씁니다.

## 계절 콘텐츠 넣기

1. `season/연도/이름/index.html`을 만듭니다. 새 연도면 `season/연도/index.html`도 지난 연도 것을 복사해 둡니다.
2. 홈의 계절 카드에서 링크, 이름, 설명, 그림만 새 콘텐츠로 바꿉니다. 카드를 더 늘리지 않습니다.
3. `season/index.html`에서 새 콘텐츠를 큰 카드에 두고, 있던 것은 "지난 계절" 맨 위로 내립니다.

지난 것을 바꿔서 다시 쓰면 그해 폴더에 복사해 고치고 옛것은 기록으로 남깁니다. 그대로 다시 쓰면 복사하지 않고 홈 카드만 옛 주소로 연결합니다.

## 확인할 것

페이지

- [ ] `KO | EN` 전환을 넣고 글을 두 언어로 씁니다. 방법은 `DESIGN.md`의 "언어"에 있습니다
- [ ] 홈으로 가는 링크를 넣습니다
- [ ] 제목, 설명, 공유 그림(1200×630, `img/og-이름.jpg`)을 `<head>`에 적습니다
- [ ] 저장소를 따로 만들었으면 그 저장소에도 `404.html`을 넣습니다

홈과 문서

- [ ] `index.html`에 카드를 추가합니다. 아이콘과 실제 화면 그림은 `img/`에 두고, 이름과 한 줄 설명은 두 언어로 씁니다
- [ ] `sitemap.xml`에 새 페이지의 전체 주소(`https://ddingji.com/…/`)를 더합니다. 옮긴 옛 주소는 넣지 않습니다
- [ ] 위의 파일 표와 `DESIGN.md`에 새 페이지를 적습니다

확인

- [ ] 새 페이지와 홈을 `DESIGN.md`의 "확인"대로 봅니다
- [ ] 푸시한 뒤 실제 주소에서 다시 열어 봅니다

공개 저장소라 완성본만 넣습니다. 시안, 메모, 비밀번호, 키는 넣지 않습니다.
