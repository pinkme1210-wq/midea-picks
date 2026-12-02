# 미대엄마 교육톡방 · 추천템 &amp; 공구 안내 🎨

교육톡방에서 나누는 **공구 일정**과 **추천템**을 모은 공개용 정적 페이지입니다.
외부 라이브러리나 빌드 과정 없이 파일만 올리면 바로 열립니다.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 전체 화면 (HTML · CSS · JS 포함, 외부 CDN 없음) |
| `hero.jpg` | 상단 일러스트 (1600×878, 약 290KB — 카톡 미리보기·og:image용) |
| `hero.webp` | 같은 그림의 webp (약 180KB, 지원 브라우저에서 우선 사용) |
| `icon.png` | 홈 화면 추가용 아이콘 (`apple-touch-icon`) |

## 화면에 담긴 것

1. **🛍️ 진행 중 · 예정 공구 안내** — 공구 이름과 기간, 오늘 날짜 기준 남은 기간(`진행 중 · N일 남음` / `D-N` / `종료`) 자동 표시
2. **🎁 교육톡방 추천템 & 오늘의 특가** — 검색과 카테고리 필터(`전체` · `미술·교구` · `도서` · `생활·특가` · `시즌 기획전`), 쿠팡파트너스 링크, `링크 복사` 버튼

쿠팡파트너스 대가성 문구가 하단에 들어 있습니다:
"이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다."

## 배포 방법

### Netlify Drop (가장 쉬움)
1. https://app.netlify.com/drop 열기
2. `midae-picks-public.zip` 파일을 끌어다 놓기 (또는 이 폴더째로)
3. 나오는 주소가 공개 주소가 됩니다.

### 새 GitHub 저장소 + Pages
1. 새 **public** 저장소를 만들고 `index.html`, `hero.jpg`, `hero.webp`, `icon.png`를 루트에 올리기
2. Settings → Pages → Source `Deploy from a branch` → `main` / `/ (root)` 저장
3. `https://<아이디>.github.io/<저장소>/` 로 열립니다.

## 고칠 때

- **공구 일정**: `index.html`의 `#gonggu` 안 `.gg` 한 줄을 복사해 이름과 `data-start`, `data-end`, 보이는 날짜만 바꾸면 됩니다.
- **배너 그림**: 같은 이름(`hero.jpg`·`hero.webp`)으로 바꿔 올리면 카톡 미리보기(og:image)도 그대로 새 그림으로 바뀝니다. og:image는 절대 주소라 파일 이름을 바꾸면 `index.html`의 `og:image`도 같이 고쳐야 합니다.
- **상품**: `.pick` 카드 하나를 복사해 `data-cat`, `data-text`, 이름·가격, `href`, `data-link`만 바꾸면 검색·필터에 자동으로 잡힙니다.
- `data-cat` 값: `art`(미술·교구) · `book`(도서) · `life`(생활·특가) · `season`(시즌 기획전)
