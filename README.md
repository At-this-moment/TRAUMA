<p align="center">
  <a href="https://dlguswo.com/"><img src="./docs/images/trauma.jpg" width="270" alt="푸른 서울의 밤, 스쳐 가는 불빛 위에 남산과 TRAUMA 로고가 선명하게 남은 포스터"></a>
</p>

<h1 align="center">TRAUMA — Still Vivid</h1>

<p align="center">
  <a href="https://dlguswo.com/">dlguswo.com</a> &emsp;
  <a href="https://dlguswo.com/about/">About</a> &emsp;
  <a href="https://dlguswo.com/rss.xml">RSS</a> &emsp;
  <a href="#배경화면">배경화면</a>
</p>

어떤 노래는 첫 소절만 들어도 그날의 공기까지 생각난다. 책에 그어 둔 밑줄 하나에 그때의 내가 고스란히 남아 있기도 하다.

좋은 기억도 트라우마처럼 오래도록 생생하게 남을 수 있겠다는 생각이 들었다. 이곳에 **트라우마**라는 이름을 붙인 이유다.

트라우마는 이현재의 개인 블로그다. 2025년 3월부터 [일기](https://dlguswo.com/category/일기/)와 독서 기록, 그날 듣던 노래를 모으고 있다. 이전 이름은 **티끌**이다.

## 달력에서 그날 듣던 노래까지

[홈 달력](https://dlguswo.com/)에서 2026년 6월 15일을 누르면 그날 기록한 두 곡이 뜬다. 첫 곡은 aespa의 〈'Til We Die〉다. 가운데 목록에서도 같은 날짜의 두 곡이 강조된다.

[![6월 15일을 선택한 달력과 같은 날짜의 글이 강조된 목록](./docs/images/calendar.webp)](https://dlguswo.com/)

날짜보다 앨범 표지가 먼저 떠오르면 [Music](https://dlguswo.com/category/노래/)에서 같은 곡을 찾을 수 있다. aespa의 두 번째 정규 앨범 **LEMONADE**에 커서를 올리면 앨범이 뒤집히고 오른쪽 칸이 표지의 연두색으로 물든다.

[![LEMONADE의 뒷면과 가운데 목록에서 함께 강조된 aespa의 'Til We Die](./docs/images/music.webp)](https://dlguswo.com/category/노래/)

[**aespa — 'Til We Die**](https://dlguswo.com/category/노래/aespa-til-we-die/)를 열면 그 색이 메뉴와 목록까지 번진다. 영어 가사 바로 아래에 우리말 번역을 한 줄씩 붙였다.

[![표지 색으로 바뀐 세 칸과 'Til We Die의 제목, 앨범 정보, 영상 재생 버튼](./docs/images/til-we-die.webp)](https://dlguswo.com/category/노래/aespa-til-we-die/)

## 책에 남긴 밑줄

[Reading](https://dlguswo.com/category/독서/)에는 실제 판형에 맞춰 책을 세워 두었다. 책에 커서를 잠시 올려 두면 표지가 열리고 처음 밑줄 친 문장이 보인다. [『하늘과 바람과 별과 시』](https://dlguswo.com/category/독서/하늘과-바람과-별과-시/)를 펼치면 윤동주의 「길」부터 시작한다.

[![『하늘과 바람과 별과 시』가 펼쳐진 입체 서가와 독서 목록](./docs/images/reading.webp)](https://dlguswo.com/category/독서/하늘과-바람과-별과-시/)

## 그림으로 읽는 강의

공부한 내용은 과목별 지도에 모았다. [CHIPS](https://dlguswo.com/category/칩스/)에서는 컴퓨터 부품을, [VOLTS](https://dlguswo.com/category/볼츠/)에서는 회로 기호를, [FABS](https://dlguswo.com/category/팹스/)에서는 반도체 공정 그림을 누르면 해당 강의가 열린다. 강의는 달력과 전체 글 목록에서 제외했다.

[![컴퓨터 하드웨어 지도에서 17강 명령어 실행과 코어, 캐시 사이의 연결을 강조한 화면](./docs/images/chips.webp)](https://dlguswo.com/category/칩스/)

[CHIPS 17강](https://dlguswo.com/category/칩스/chip-20/)에서는 다음에 읽을 명령어의 주소를 직접 바꿔 볼 수 있다. 변위를 16바이트로 두고 분기 조건을 **거짓**에서 **참**으로 바꾸면 회로에 표시되는 경로가 `PC + 4`에서 `PC + 16`으로 바뀐다.

[![분기 조건이 참일 때 PC에 16바이트를 더하는 경로가 켜진 회로](./docs/images/branch.webp)](https://dlguswo.com/category/칩스/chip-20/)

## 글을 쓰고 발행하는 과정

읽을 때는 메뉴, 목록, 본문을 각각 스크롤한다. 휴대폰에서는 아래 탭으로 칸을 전환한다. 글을 쓸 때는 왼쪽에 미리보기, 가운데에 Markdown 편집기, 오른쪽에 그날의 일정과 사진을 둔다.

![소개글을 예시로 넣은 편집기. 미리보기, 마크다운 본문, 비어 있는 일정과 사진 보관함](./docs/images/editor.webp)

1. 편집기에서 글을 저장하면 GitHub API를 통해 비공개 저장소에 Markdown 파일로 기록한다.
2. Cloudflare Pages에서 빌드할 때 Sharp로 사진을 가로 1,400px 이내의 AVIF로 변환하고 GIF는 WebP로 바꾼다. 원본은 비공개 저장소에 남는다.
3. Astro 5가 달력, 목록, 글 본문을 HTML로 만든다. 표지가 없는 글에는 Satori와 resvg로 제목과 카테고리 색을 담은 1,200 × 630px 공유 이미지를 만든다.
4. 배포가 끝나면 자바스크립트를 꺼도 글을 읽을 수 있다. 좋아요 버튼과 로딩 표시에는 React 19와 React Bits를 쓴다.

GitHub나 Google로 로그인한 독자가 댓글을 달면 Cloudflare Pages Functions가 D1에 바로 저장한다. 댓글과 답글은 사이트를 다시 빌드하지 않아도 반영된다.

| 저장 위치 | 보관하는 내용 |
| --- | --- |
| 비공개 GitHub 저장소 | 글과 강의 원문, 업로드한 사진, 사이트 코드 |
| Cloudflare D1 | 계정과 로그인 세션, 댓글과 답글, 좋아요, 알림, 방문 통계 |
| localStorage | 테마, 글 정렬 순서, 소개 페이지 언어, 새 글 초안 |
| IndexedDB | Google 포토에서 골라 둔 사진 |

<details>
<summary><strong>로고와 글꼴</strong></summary>

Bangla MN의 획을 다듬어 두 가지 로고를 만들었다. 사이드바의 두 줄형은 R의 세로획이 U까지 이어지고 첫 A의 두 발이 M에 닿는다. 모바일 상단에 쓰는 가로형은 R의 사선과 첫 A가 맞닿는다.

라이트 모드에서는 짙은 파랑 `#041CA6` 위에 시안 `#00D5FF`으로, 다크 모드에서는 검정 위에 흰색으로 쓴다. 일반 본문에는 Pretendard, 독서 글에는 부크크명조, 코드에는 IBM Plex Mono를 쓴다.

</details>

## 배경화면

포스터 속 서울의 밤을 화면 비율에 맞춰 다시 담았다. 글자가 있는 버전에는 **TRAUMA**와 *Still Vivid*를 넣었다.

미리보기를 누르면 표의 첫 번째 해상도로 열린다. 다른 크기는 원하는 해상도를 눌러 원본 PNG를 저장하면 된다.

### iPhone

| 글자 없음 | 글자 있음 |
| :---: | :---: |
| [<img src="./docs/wallpapers/previews/iphone.webp" width="220" alt="iPhone용 서울 야경, 글자 없는 버전">][iphone-1320x2868] | [<img src="./docs/wallpapers/previews/iphone-logo.webp" width="220" alt="iPhone용 서울 야경, TRAUMA와 Still Vivid가 있는 버전">][iphone-1320x2868-logo] |
| [1320 × 2868][iphone-1320x2868] | [1320 × 2868][iphone-1320x2868-logo] |
| [1290 × 2796][iphone-1290x2796] | [1290 × 2796][iphone-1290x2796-logo] |
| [1284 × 2778][iphone-1284x2778] | [1284 × 2778][iphone-1284x2778-logo] |
| [1206 × 2622][iphone-1206x2622] | [1206 × 2622][iphone-1206x2622-logo] |
| [1179 × 2556][iphone-1179x2556] | [1179 × 2556][iphone-1179x2556-logo] |
| [1170 × 2532][iphone-1170x2532] | [1170 × 2532][iphone-1170x2532-logo] |

### MacBook

| 글자 없음 | 글자 있음 |
| :---: | :---: |
| [<img src="./docs/wallpapers/previews/macbook.webp" width="420" alt="MacBook용 서울 야경, 글자 없는 버전">][macbook-3840x2400] | [<img src="./docs/wallpapers/previews/macbook-logo.webp" width="420" alt="MacBook용 서울 야경, TRAUMA와 Still Vivid가 있는 버전">][macbook-3840x2400-logo] |
| [3840 × 2400][macbook-3840x2400] | [3840 × 2400][macbook-3840x2400-logo] |
| [3456 × 2234][macbook-3456x2234] | [3456 × 2234][macbook-3456x2234-logo] |
| [3024 × 1964][macbook-3024x1964] | [3024 × 1964][macbook-3024x1964-logo] |
| [2880 × 1864][macbook-2880x1864] | [2880 × 1864][macbook-2880x1864-logo] |
| [2560 × 1664][macbook-2560x1664] | [2560 × 1664][macbook-2560x1664-logo] |

### 울트라와이드

| 글자 없음 | 글자 있음 |
| :---: | :---: |
| [<img src="./docs/wallpapers/previews/ultrawide.webp" width="420" alt="울트라와이드용 서울 야경, 글자 없는 버전">][ultrawide-3840x1600] | [<img src="./docs/wallpapers/previews/ultrawide-logo.webp" width="420" alt="울트라와이드용 서울 야경, TRAUMA와 Still Vivid가 있는 버전">][ultrawide-3840x1600-logo] |
| [3840 × 1600][ultrawide-3840x1600] | [3840 × 1600][ultrawide-3840x1600-logo] |
| [3440 × 1440][ultrawide-3440x1440] | [3440 × 1440][ultrawide-3440x1440-logo] |
| [4032 × 1728][ultrawide-4032x1728] | [4032 × 1728][ultrawide-4032x1728-logo] |

[글자 없는 세로 원화 (1024 × 1536, PNG)](https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/TRAUMA-Original-1024x1536.png) / [TRAUMA 포스터 (810 × 1200, JPG)](https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/images/trauma.jpg)

[iphone-1320x2868]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1320x2868.png
[iphone-1320x2868-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1320x2868-Logo.png
[iphone-1290x2796]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1290x2796.png
[iphone-1290x2796-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1290x2796-Logo.png
[iphone-1284x2778]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1284x2778.png
[iphone-1284x2778-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1284x2778-Logo.png
[iphone-1206x2622]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1206x2622.png
[iphone-1206x2622-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1206x2622-Logo.png
[iphone-1179x2556]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1179x2556.png
[iphone-1179x2556-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1179x2556-Logo.png
[iphone-1170x2532]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1170x2532.png
[iphone-1170x2532-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/iphone/TRAUMA-iPhone-1170x2532-Logo.png
[macbook-3840x2400]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-3840x2400.png
[macbook-3840x2400-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-3840x2400-Logo.png
[macbook-3456x2234]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-3456x2234.png
[macbook-3456x2234-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-3456x2234-Logo.png
[macbook-3024x1964]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-3024x1964.png
[macbook-3024x1964-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-3024x1964-Logo.png
[macbook-2880x1864]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-2880x1864.png
[macbook-2880x1864-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-2880x1864-Logo.png
[macbook-2560x1664]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-2560x1664.png
[macbook-2560x1664-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/macbook/TRAUMA-MacBook-2560x1664-Logo.png
[ultrawide-3840x1600]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/ultrawide/TRAUMA-Ultrawide-3840x1600.png
[ultrawide-3840x1600-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/ultrawide/TRAUMA-Ultrawide-3840x1600-Logo.png
[ultrawide-3440x1440]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/ultrawide/TRAUMA-Ultrawide-3440x1440.png
[ultrawide-3440x1440-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/ultrawide/TRAUMA-Ultrawide-3440x1440-Logo.png
[ultrawide-4032x1728]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/ultrawide/TRAUMA-Ultrawide-4032x1728.png
[ultrawide-4032x1728-logo]: https://github.com/At-this-moment/TRAUMA/raw/refs/heads/main/docs/wallpapers/ultrawide/TRAUMA-Ultrawide-4032x1728-Logo.png
