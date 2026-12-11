# 모바일 청첩장 테마 6종

![테마 미리보기 — 메인 터미널 편과 별빛·이순신·클래식·동화·일본](docs/preview.jpg)

**[English](#english)** · 한국어

빌드도, 프레임워크도 없는 **HTML 한 파일짜리 모바일 청첩장**입니다.
마음에 드는 테마를 골라 내용만 바꾸고 GitHub Pages로 무료 배포하세요.

**데모** → https://naturalflavo.github.io/mobile-wedding-invitation/

| 테마 | 폴더 | 분위기 |
|---|---|---|
| ✦ 별빛 | `star/` | 밤하늘, 반짝이는 별, 별똥별, 은하 |
| ☾ 이순신 | `sunsin/` | 밤바다, 보름달, 대포 쏘는 거북선 |
| ❀ 클래식 | `classic/` | 핑크 카드, 꽃잎 낙하, 필기체 |
| ⚜ 동화 | `dream/` | 황혼의 성, 떠오르는 등불, 조각배 |
| ⛩ 일본 | `japan/` | 와시 종이, 후지산, 벚꽃 |
| `>_` 개발자 | `dev/` | 터미널에 명령어를 입력하는 청첩장, 달리기 게임 |

공통 기능은 달력과 D-day 카운트다운, 갤러리(3열 썸네일 + 라이트박스 + 스와이프), 지도(구글 지도 + 카카오맵·네이버지도·티맵 바로가기), 계좌번호 복사, 연락하기, 배경음악, 스크롤 애니메이션입니다.

## 사용법

1. 이 저장소를 **Use this template** 또는 **Fork** 합니다.
2. 쓸 테마의 `index.html`을 열어 내용을 바꿉니다.
   - `<script>` 안의 `CONFIG`: 이름, 혼주, 연락처, 예식 일시, 장소, 계좌
   - 인사말(`<!-- 인사말 -->` 아래), 교통 안내(`<dl class="transport">`)
   - `<title>`과 `og:` 태그(카카오톡 미리보기에 쓰입니다)
   - 개발자 편은 화면 문구가 JS 안에 있고, 캘린더 파일 `dev/wedding.ics`도 따로 있습니다.
3. `photos/`의 사진을 바꿉니다. 파일 이름은 그대로 두세요.
   - `main.webp`: 밝은 커버(이순신·클래식·일본, 랜딩) / `main-night.webp`: 어두운 커버(별빛·동화)
   - `main.jpg`, `main-night.jpg`: 카카오톡 미리보기용
   - `gallery/p01.webp` ~ `p19.webp`: 갤러리. 장수를 바꾸려면 각 테마의 `<div id="galSource">` 목록을, 개발자 편은 `CONFIG.photoCount`를 고칩니다.
   - 원본 사진은 너무 크니 줄여서 넣으세요. macOS: `sips -Z 1600 원본.jpg --out p01.jpg`
4. **Settings → Pages**에서 Branch를 `main` / `(root)`로 지정하면 `https://<아이디>.github.io/<저장소>/`에 배포됩니다.

쓰지 않는 테마는 폴더를 지우고 루트 `index.html`에서 해당 카드를 지우면 됩니다. 하객에게는 `…/star/`처럼 테마 주소를 바로 보내도 됩니다.

> ⚠️ **개인정보 주의**: 공개 저장소에 올린 계좌번호·전화번호·사진은 누구나 볼 수 있고 커밋 기록에도 남습니다. 결혼식이 끝나면 저장소를 비공개로 돌리는 것을 권합니다(비공개 저장소의 Pages는 유료 플랜에서만 됩니다).

### 개발자 편 랭킹 (선택)

달리기 게임의 글로벌 랭킹은 Firebase Firestore를 씁니다. 비워 두면 랭킹만 꺼지고 나머지는 그대로 동작합니다.

1. Firebase 프로젝트를 만들고 Firestore를 켭니다.
2. `dev/firestore.rules` 내용을 Firestore 규칙에 붙여넣고 게시합니다.
3. `dev/index.html`의 `FB.projectId`, `FB.apiKey`에 값을 넣습니다.

`tools/`는 달리기 게임 스테이지가 깰 수 있는지 검증하는 Node 스크립트입니다. 스테이지를 고치지 않으면 필요 없습니다.

## 음악

| 파일 | 곡 | 라이선스 |
|---|---|---|
| `music/star.m4a` (별빛·동화) | Amberlight — Scott Buckley | CC BY 4.0 |
| `music/sunsin.m4a` | With These Hands — Scott Buckley | CC BY 4.0 |
| `music/classic.m4a` | Echoes of Home — Scott Buckley | CC BY 4.0 |
| `music/japan.m4a` | Ishikari Lore — Kevin MacLeod (incompetech.com) | CC BY 4.0 |
| `music/dev.m4a`, `dev2.m4a` | 파헬벨 캐논, 바그너 혼례의 합창 8bit 편곡 (원곡은 퍼블릭 도메인) | CC0 |
| `music/dev-oneday.m4a`, `dev-journey.m4a` | 자작곡 One Day, Journey | CC0 |

CC BY 곡은 출처 표기가 조건이라 각 테마 하단의 BGM 표기를 지우지 마세요.
청첩장은 공개 배포이므로 **상업 음원(가요·OST 등)을 넣으면 저작권 침해**가 됩니다. 바꾸고 싶다면 [Scott Buckley](https://www.scottbuckley.com.au), [incompetech](https://incompetech.com)처럼 출처 표기만 하면 되는 곡을 쓰세요.

## 라이선스

코드는 [MIT](LICENSE)입니다. 클래식 테마는 [juhonamnam/wedding-invitation](https://github.com/juhonamnam/wedding-invitation)(MIT)을 참고했으며, 원저작권 고지는 LICENSE 하단에 있습니다. 음악 파일은 위 표의 라이선스를 따릅니다.

## English

![Theme preview: the main Developer theme plus Starlight, Night Sea, Classic, Fairytale and Japan](docs/preview-en.jpg)

**Mobile wedding invitation templates: 6 themes, one HTML file each, no build step.**
Pick a theme, edit the `CONFIG` block at the top of its `index.html` (names, date, venue, accounts), swap the photos in `photos/`, and deploy for free on GitHub Pages.

- **Developer (`dev/`)**: the main theme. Guests read the invitation by typing terminal commands (`info`, `dday`, `gallery`, `location`), with tab completion, hidden commands (`sudo`, `git log`, `matrix`) and a one-button runner game (`run`). The optional leaderboard needs a Firebase project; leave it empty and the leaderboard stays off.
- **Starlight (`star/`)**, **Night sea (`sunsin/`)**, **Classic (`classic/`)**, **Fairytale (`dream/`)**, **Japan (`japan/`)**.
- Included: calendar and D-day, gallery with lightbox, map links, account copy buttons, background music. Every track is CC BY or synthesized from public-domain pieces (see the music table above).
- The UI text is in Korean, and map/navigation links target Korean services (Kakao, Naver, T map).

Demo: https://naturalflavo.github.io/mobile-wedding-invitation/ · License: MIT
