---
name: 기지개스튜디오 (Kijige Studio)
description: 앱 하나를 성냥갑 하나로 보여 주는 사이트
colors:
  vermilion: "#d3301c"
  sky: "#9fc6f7"
  blue: "#0f4c81"
  plum: "#4a3a55"
  yellow: "#ffe83f"
  green: "#0d7a5f"
  navy: "#1b1c3a"
  mint: "#7fd0c0"
  orange: "#f08a24"
  striker: "#4a2418"
  striker-grit: "#5a3123"
  tray: "#ffffff"
typography:
  studio:
    fontFamily: "'Gasoek One', 'Gothic A1', sans-serif"
    fontSize: "min(7.5vw, 11.2vh, 122px)"
    fontWeight: 400
    lineHeight: 1.06
  app-name:
    fontFamily: "'Gasoek One', 'Gothic A1', sans-serif"
    fontSize: "min(84px, calc((100cqw - 56px) / var(--n) / .64))"
    fontWeight: 400
    lineHeight: 1.05
  about:
    fontFamily: "'Gothic A1', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "clamp(28px, 3.4vw, 48px)"
    fontWeight: 800
    lineHeight: 1.35
    letterSpacing: "-0.02em"
  line:
    fontFamily: "'Gothic A1', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "19px"
    fontWeight: 800
    lineHeight: 1.4
  link-primary:
    fontFamily: "'Gothic A1', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "20px"
    fontWeight: 800
    lineHeight: 1.6
  body:
    fontFamily: "'Gothic A1', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "17px"
    fontWeight: 500
    lineHeight: 1.6
  strike-label:
    fontFamily: "'Gothic A1', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "16px"
    fontWeight: 800
    lineHeight: 1.6
  notice:
    fontFamily: "'Gothic A1', 'Apple SD Gothic Neo', 'Malgun Gothic', sans-serif"
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.7
rounded:
  notch: "50%"
spacing:
  label-mobile: "20px"
  strike: "24px"
  label: "26px"
  label-large: "32px"
components:
  label-blue:
    backgroundColor: "{colors.blue}"
    textColor: "{colors.tray}"
  label-yellow:
    backgroundColor: "{colors.yellow}"
    textColor: "{colors.navy}"
  label-green:
    backgroundColor: "{colors.green}"
    textColor: "{colors.tray}"
  label-navy:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.tray}"
  label-mint:
    backgroundColor: "{colors.mint}"
    textColor: "{colors.navy}"
  label-orange:
    backgroundColor: "{colors.orange}"
    textColor: "{colors.navy}"
  studio-label:
    backgroundColor: "{colors.vermilion}"
    textColor: "{colors.tray}"
    typography: "{typography.studio}"
  strike:
    backgroundColor: "{colors.striker}"
    textColor: "{colors.tray}"
    typography: "{typography.strike-label}"
    height: "56px"
    padding: "0 24px"
  tray:
    backgroundColor: "{colors.tray}"
    textColor: "{colors.navy}"
    typography: "{typography.body}"
    padding: "28px 26px"
  notch:
    backgroundColor: "{colors.tray}"
    textColor: "{colors.navy}"
    rounded: "{rounded.notch}"
    size: "68px"
---

# Design System: 기지개스튜디오 (Kijige Studio)

## Overview

**Creative North Star: "다방 성냥갑 라벨"**

앱 하나가 성냥갑 하나다. 앱은 작고 쓰임이 하나인 물건으로 보인다. 방문자는 겉갑을 밀어 속갑을 열고, 설명을 읽고, 소개 페이지로 간다.

화면은 원색 라벨로 가득 찬다. 라벨 사이에는 틈이 없다. 라벨마다 두꺼운 도안 글자, 앱의 실제 그래픽, 갈색 마찰면 띠가 있다.

이 시스템은 모든 페이지에 적용된다. 파일의 역할은 다음과 같다.

- `assets/base.css`: 색, 글꼴, 마찰면, 링크, 라벨 색. 모든 페이지가 쓴다.
- `_layouts/studio.html`, `assets/home.css`: 홈(`/`, `/en/`).
- `_layouts/app.html`, `assets/page.css`: 앱의 소개 페이지와 문서 페이지. `snowtail`과 `policy` 레이아웃은 이 레이아웃을 부른다.
- `_layouts/home.html`, `assets/page.css`: 404.

라벨 그림은 각 앱의 실제 그래픽으로 만든다. 새로 지어낸 일러스트를 쓰지 않는다. 앱 화면 캡처는 소개 페이지에만 쓴다.

**Key Characteristics:**

- 틈 없이 붙은 원색 라벨
- 라벨 폭에 맞춰 크기가 정해지는 두꺼운 앱 이름
- 모든 라벨 아래에 있는 높이 56px의 갈색 마찰면
- 한 번에 하나만 열리는 흰 속갑
- 앱의 색과 그래픽을 그대로 쓰는 라벨 그림

## Colors

채도가 높은 라벨 색을 큰 면으로 쓰고, 글자는 흰색과 남색 둘 중 하나로 쓴다. 이름은 `assets/base.css`의 custom property 이름이다.

### Primary

- **주홍** (`vermilion`, #d3301c): 스튜디오 색이다. 스튜디오 라벨, 닫는 라벨, 404 라벨, 모든 페이지의 사업자 정보, 홈의 바탕과 `theme-color`에 쓴다. 흰 글자와의 대비는 4.99:1이다.

### Secondary

앱 라벨 색이다. `_data/apps.yml`의 `color`에 이름을 적는다.

- **하늘** (`sky`, #9fc6f7): 남색 글자. 현재 Snow Tail이 쓴다. 게임 아이콘의 하늘색이다.
- **파랑** (`blue`, #0f4c81): 흰 글자. 현재 10p가 쓴다. 앱의 주 색이다.
- **보라** (`plum`, #4a3a55): 흰 글자. 현재 Kurtain이 쓴다. 앱 커튼의 중간 색이다.
- **노랑** (`yellow`, #ffe83f): 남색 글자. 현재 Marginary가 쓴다. 아이콘의 바탕색이다.
- **초록** (`green`, #0d7a5f), **남색** (`navy`, #1b1c3a): 흰 글자. 라벨 색으로는 쓰지 않고 있다. 남색은 글자에 쓴다.
- **민트** (`mint`, #7fd0c0), **주황** (`orange`, #f08a24): 남색 글자. 새 앱을 위해 준비한 색이다.

### Neutral

- **마찰면 갈색** (`striker`, #4a2418): 마찰면 띠의 바탕이다. 흰 글자를 쓴다.
- **마찰면 알갱이** (`striker-grit`, #5a3123): 마찰면의 점 무늬에만 쓴다.
- **속갑 흰색** (`tray`, #ffffff): 속갑과 엄지 홈에 쓴다. 글자와 아이콘은 남색이다.

### Named Rules

**The 주홍은 스튜디오 Rule.** 주홍을 앱 라벨의 바탕색으로 쓰지 않는다. 주홍 면은 스튜디오가 말하는 자리다. 공용 성냥개비의 머리는 그림이므로 주홍을 쓴다. 404에서는 바탕이 주홍이므로 머리를 남색으로 그린다.

**The 이웃은 다른 색 Rule.** 옆이나 위아래로 닿는 라벨에는 서로 다른 색을 쓴다. 라벨 사이에 틈과 테두리가 없으므로, 색이 경계를 만든다.

**The 정해진 잉크 Rule.** 라벨 색이 글자 색을 정한다. 파랑, 보라, 초록, 남색에는 흰 글자를 쓴다. 하늘, 노랑, 민트, 주황에는 남색 글자를 쓴다.

## Typography

**Display Font:** Gasoek One (fallback: Gothic A1, sans-serif)
**Body Font:** Gothic A1 500, 800 (fallback: Apple SD Gothic Neo, Malgun Gothic, sans-serif)

Gasoek One은 획이 두꺼운 도안 글자다. 스튜디오 이름, 앱 이름, 404 숫자에만 쓴다. 나머지 글은 모두 Gothic A1이다. Gasoek One은 직접 호스팅하고, Gothic A1은 Google Fonts에서 받는다.

Gasoek One은 파일 2개로 나뉜다. `gasoek-one-core.woff2`에는 라틴 글자와 스튜디오 이름의 한글이 있다. `gasoek-one-hangul.woff2`에는 나머지 한글이 있다. 이름이 한글인 앱이 생기면, 브라우저가 두 번째 파일을 받는다.

### Hierarchy

- **Studio** (400, 최대 122px, 1.06): 스튜디오 이름이다. 넓은 화면에서 세로로 쓴다. 한국어는 글자를 한 자씩 쌓는다. 영어는 `writing-mode: vertical-rl`로 돌리고 최대 130px로 쓴다. 휴대폰에서는 가로로 쓰고 크기는 `min(104px, 13.2vw)`다.
- **App name** (400, 최대 84px, 1.05): 앱 이름이다. 최대 크기는 s 라벨에서 52px, 휴대폰에서 64px, 높이 830px 이하의 넓은 화면에서 l과 m 라벨은 64px다.
- **About** (800, 28–48px, 1.35, -0.02em): 닫는 라벨의 스튜디오 소개 한 문장이다. 최대 폭은 15em이다.
- **Line** (800, 19px, 1.4): 앱이 하는 일을 적은 한 줄이다. 넓은 화면의 l 라벨에서는 22px다.
- **Link primary** (800, 20px): 속갑의 첫 링크다. 넓은 화면의 l 라벨에서는 26px다.
- **Body** (500, 17px, 1.6): 속갑 설명이다. 최대 폭은 34em이다. 넓은 화면의 m, s 라벨에서는 16px, 1.55다. 넓은 화면의 l 라벨에서는 20px, 800이다.
- **Strike label** (800, 16px): 마찰면의 종류와 플랫폼이다. 스튜디오 라벨의 앱 개수는 18px다.
- **Page name** (400, 최대 150px, 1.05): 소개 페이지의 앱 이름이다. 휴대폰에서는 최대 84px다. 문서 페이지에서는 최대 64px, 휴대폰에서 38px다.
- **Page title** (800, 26px, 1.3): 문서 페이지에서 앱 이름 아래에 나오는 문서 이름이다. 휴대폰에서는 22px다.
- **Lead** (800, 25–36px, 1.4, -0.02em): 소개 페이지의 첫 문단이다.
- **Reading** (500, 17px, 1.75): 소개와 문서의 본문이다. 최대 폭은 41em이다. h2는 800, 25px이고 h3은 800, 19px다. 표는 16px다.
- **Notice** (500, 14px, 1.7): 제휴 고지와 사업자 정보다. 최대 폭은 46em이다.

### Named Rules

**The 이름은 라벨 폭에 맞춘다 Rule.** 앱 이름의 크기를 앱마다 손으로 정하지 않는다. 레이아웃이 글자 수로 `--n`을 계산하고, CSS가 라벨 폭을 `--n`으로 나눠 크기를 정한다. 한글이 들어간 이름은 글자 수에 1.6을 곱한다.

**The 단어를 끊지 않는다 Rule.** 본문은 `word-break: keep-all`을 쓴다. 세로로 쌓는 한국어 스튜디오 이름만 글자마다 끊는다.

## Layout

**넓은 화면 (860px 이상).** 왼쪽에 스튜디오 라벨이 있고, 오른쪽에 앱 라벨이 있다. 스튜디오 라벨의 폭은 `clamp(200px, 20.84vw, 340px)`다. 스튜디오 라벨은 화면 높이로 고정되고, 앱 라벨만 스크롤한다. 앱 라벨은 줄바꿈하는 flex 줄에 놓인다. 마지막 줄의 라벨은 남은 폭을 채운다.

라벨 크기는 3가지다.

- **l:** 한 줄 전체를 쓴다. 높이는 `max(420px, 50vh)`다. 속갑은 오른쪽에서 열린다.
- **m:** 한 줄에 최대 3개가 들어간다. 기본 폭은 28%, 최소 폭은 300px다. 높이는 l과 같다. 늘어나는 비율은 순서에 따라 4, 1, 6으로 다르다. 그래서 폭이 서로 다르다.
- **s:** 한 줄에 최대 4개가 들어간다. 기본 폭은 22%, 최소 폭은 230px, 높이는 360px다.

화면이 좁으면 한 줄에 들어가는 개수가 줄어든다. 예를 들어 폭 1024px에서 m은 한 줄에 2개다. 폭 1200px 이상에서는 l과 m의 높이가 `max(360px, 50vh)`다. 높이가 830px 이하이면 위쪽 여백과 앱 이름을 줄인다.

**휴대폰 (859px 이하).** 모든 라벨을 한 줄로 쌓는다. l과 m의 높이는 360px, s의 높이는 260px다. 속갑은 라벨 아래로 열린다.

**소개 페이지.** 홈의 라벨을 끝까지 연 모습이다. 넓은 화면에서 왼쪽 40vw는 앱 색 라벨이고, 화면 높이로 고정된다. 오른쪽은 흰 속갑이고 스크롤한다. 앱 화면은 라벨 색 띠 위에 놓는다. 휴대폰에서는 높이 430px의 라벨 아래에 속갑이 온다.

**문서 페이지.** 라벨의 폭을 `clamp(280px, 26vw, 420px)`로 줄이고, 속갑에 본문을 놓는다. 폭 1280px 이상이고 장이 6개 이상이면 본문 오른쪽에 목차를 고정한다. 휴대폰에서는 라벨에 그림을 넣지 않는다.

**여백.** 라벨 안쪽의 좌우 여백은 m과 s에서 26px, 넓은 화면의 l에서 32px, 휴대폰에서 20px다. 앱 라벨의 마찰면은 그 라벨의 글과 같은 여백을 쓴다. 스튜디오 라벨의 마찰면은 24px이고 휴대폰에서 20px다. 닫는 라벨의 여백은 `72px 40px 48px`이고 휴대폰에서 `56px 20px 40px`다.

### Named Rules

**The 틈 없음 Rule.** 라벨 사이에 `gap`, 바깥 여백, 테두리를 넣지 않는다.

## Elevation & Depth

라벨과 속갑에 그림자를 쓰지 않는다. 앱 그래픽 안의 명암은 원본대로 둔다. 깊이는 겹침으로만 나타난다. 겉갑이 위에 있고, 흰 속갑이 아래에 있다. 겉갑이 움직이면 속갑이 드러난다. 넓은 화면에서 l 속갑의 왼쪽에는 12px 남색 면이 있다. 이 면은 겉갑의 두께를 나타낸다.

움직임은 하나다. 겉갑이 `620ms cubic-bezier(.16, 1, .3, 1)`로 밀린다. m은 아래로 52%, s는 아래로 60% 밀린다. l은 `clip-path`로 오른쪽이 잘린다. 휴대폰에서는 속갑의 높이가 늘어난다. `prefers-reduced-motion: reduce`이면 모든 전환을 끈다.

### Named Rules

**The 움직임은 속갑 Rule.** 새 움직임을 더하지 않는다. 움직임은 홈에서만 쓴다. 겉갑이 밀리는 동작과, 그 동작에 딸린 엄지 홈의 반응뿐이다.

## Shapes

라벨, 마찰면, 속갑은 모서리가 직각이다. 둥근 모양은 엄지 홈 하나다. 엄지 홈은 지름 68px의 흰 원이고, 라벨 가장자리에서 절반이 잘린다. m과 s에서는 위쪽 가장자리에 있다. 넓은 화면의 l에서는 오른쪽 가장자리에 있다.

아이콘은 두께 4의 둥근 선으로 그린 화살표 하나다. 마찰면의 점 무늬는 6px 간격으로 반복한다.

## Components

### 앱 라벨 (Signature Component)

성냥갑 하나다. `<details class="box {size} {color}" name="box">`로 만든다. `name`이 같으므로 한 번에 하나만 열린다. 겉갑은 `<summary>`, 속갑은 `.tray`다.

- **구성:** 위에서 아래로 앱 이름, 하는 일 한 줄, 그림, 마찰면이 있다. 그림은 글이 쓰고 남은 높이를 쓴다. 그림의 최대 높이는 56%다. 넓은 화면의 l만 예외다.
- **Hover:** 엄지 홈이 1.1배로 커진다.
- **Focus:** 라벨 안쪽에 글자 색으로 4px 테두리가 나온다 (`outline-offset: -10px`).
- **Open:** 겉갑이 밀리고 화살표가 180도 돈다.

### 마찰면

모든 라벨의 바닥에 있는 갈색 띠다. 높이는 56px다. 앱 라벨에서는 왼쪽에 종류, 오른쪽에 플랫폼을 적는다. 출시 전인 앱은 종류 대신 상태를 적는다. 스튜디오 라벨에서는 문의 링크와 언어 링크가 있다.

### 속갑

흰 바탕에 남색 글자다. 설명 한 문단과 링크 목록이 있다. 첫 링크가 대표 링크이며 한 줄을 모두 쓴다. 나머지 링크는 16px이고, 넓은 화면의 m과 s에서는 15px다.

### 링크

버튼은 없다. 모든 링크는 글자 색을 그대로 쓰고 밑줄을 긋는다. 밑줄 두께는 2px이고 hover에서 4px다. 밑줄 간격은 `.28em`이다. focus에서는 글자 색으로 3px 테두리가 나온다 (`outline-offset: 5px`).

### 스튜디오 라벨

주홍 바탕에 스튜디오 이름, 앱 개수, 마찰면이 있다. 앱 개수는 `_data/apps.yml`의 항목 수로 계산한다. 직접 적지 않는다.

### 닫는 라벨

주홍 바탕에 스튜디오 소개, 제휴 고지, 사업자 정보가 있다. 스크롤의 끝이다.

### 소개 라벨

소개 페이지의 왼쪽 라벨이다. 홈과 같은 이름, 한 줄, 그림을 쓴다. 마찰면에는 `_data/apps.yml`의 `stores`가 링크로 나온다. 스토어가 없는 앱은 상태와 플랫폼을 적는다.

### 앱 화면 띠

라벨 색 띠에 `_data/apps.yml`의 `shots`를 3개 놓는다. 화면마다 한 줄 설명을 적는다. 파일은 `assets/shots/`에 폭 640px WebP로 넣는다. 광고 문구를 합성한 스토어 이미지와 다른 사람의 저작물이 보이는 화면은 쓰지 않는다. 이용을 허락한 저작물(CC BY)이 보이면, 띠 끝에 `credit`으로 출처를 적는다. 휴대폰에서는 옆으로 민다.

휴대폰 화면이 아닌 캡처는 `wide_shots`를 켜고 폭 800px WebP로 넣는다. 한 줄에 2개씩 놓는다. 화면의 언어가 페이지마다 다르면 `shots`를 `ko`와 `en` 안에 적는다. Marginary가 이 방식을 쓴다. 유튜브 로고가 나오지 않게 패널만 자른다.

### 소개 영상

앱 화면 띠의 맨 위에 `movie`를 하나 놓는다. 파일은 `assets/video/`에 1280×720 MP4와 같은 이름의 WebP 첫 그림으로 넣는다. 저절로 재생하지 않는다. 재생을 누르기 전에는 영상을 내려받지 않는다. 길이와 소리가 있는지를 설명에 적는다.

### 이동 줄

속갑 맨 위에 있다. 왼쪽에 스튜디오, 오른쪽에 그 앱의 페이지와 다른 언어가 나온다. 현재 페이지의 링크에는 밑줄이 없다. Snow Tail 소개처럼 본문이 두 언어인 페이지에는 영어 줄을 하나 더 놓는다(`bilingual`).

### 표

가로 선만 쓴다. 제목 줄 아래는 2px 남색, 나머지는 1px 회색이다. 휴대폰에서 폭이 넘치면 표만 옆으로 민다.

### 앱 추가

1. `_data/apps.yml`에 항목을 추가한다. 두 언어의 홈에 함께 나온다.
2. `size`에 `l`, `m`, `s` 중 하나를 적는다. 목록은 l, m, s 순서로 적는다.
3. `color`에 `sky`, `blue`, `plum`, `yellow`, `green`, `navy`, `mint`, `orange` 중 하나를 적는다. 이웃한 라벨과 다른 색을 고른다.
4. 전용 그림이 있으면 `_includes/labels/<id>.svg`로 넣고 `art: true`를 적는다. 없으면 `art`를 적지 않는다. 그러면 공용 성냥개비 그림(`_includes/labels/matches.svg`)이 나온다.
5. `kind`, `line`, `body`, `links`를 한국어와 영어로 적는다. 첫 링크에 소개 페이지를 적는다.
6. 출시 전이면 `status`를 적는다. 제휴 고지가 필요하면 `notice`를 적는다.

`open: true`는 앱 하나에만 쓴다. m의 폭 비율은 목록 순서로 정해지며, 맨 앞에 l이 1개인 목록에 맞춰져 있다. l을 더 추가하면 m의 폭을 화면에서 확인한다. 앱이 13개가 되면 종류별 묶음을 검토한다.

현재 라벨 그림의 출처는 다음과 같다. 래스터 파일은 `assets/art/`에 있다.

- **Snow Tail:** 게임의 눈덩이, 얼굴, 나무 스프라이트(`Snow Tail/Assets/Art`). 눈 언덕만 면으로 그렸다.
- **10p:** 스토어 이미지의 책장. 책등과 선반의 색과 비율은 `one_o_p/scripts/compose_store_screenshots.py`의 결과와 같다.
- **Kurtain:** 앱의 고양이(`cat_01_stretch.webp`)와 커튼. 커튼의 색과 주름은 앱 화면에서 뽑았다.
- **Marginary:** 아이콘의 캐릭터(`marginary/src/ui/mascot.json`).

전용 그림의 규칙은 다음과 같다.

- 앱이 실제로 쓰는 그래픽과 색을 쓴다. 앱에 없는 물건을 그리지 않는다. 라벨 색도 앱의 색에서 고른다.

- `class="art"`와 `aria-hidden="true"`를 적는다.
- 아래쪽에 맞춘다. m과 s는 `preserveAspectRatio="xMidYMax meet"`, l은 `xMinYMax meet`을 쓴다. 오른쪽 끝에 붙는 그림은 `xMaxYMax meet`을 쓴다.
- 바닥, 하늘, 커튼처럼 이어지는 면은 `viewBox` 밖까지 그린다. 라벨이 넓어져도 면이 끊기지 않는다.
- `pattern`의 `id`는 페이지에서 하나만 쓴다.

## Do's and Don'ts

### Do:

- **Do** 새 앱을 `_data/apps.yml`에 추가하고, 레이아웃은 그대로 둔다.
- **Do** 앱마다 l, m, s 중 하나를 고른다. 대표 앱에 l을 쓴다.
- **Do** 전용 그림이 없는 앱에는 공용 성냥개비 그림을 쓴다.
- **Do** 앱 이름을 Gasoek One으로 쓰고, 나머지 글을 Gothic A1 500 또는 800으로 쓴다.
- **Do** 새 라벨을 폭 390px, 1024px, 1280px, 1440px에서 확인한다. 앱 이름이 엄지 홈에 닿지 않는지 본다.

### Don't:

- **Don't** 앱 라벨의 바탕에 주홍(#d3301c)을 쓰지 않는다.
- **Don't** 앱을 같은 크기의 아이콘 카드 격자로 바꾸지 않는다.
- **Don't** 라벨에 틈, 둥근 모서리, 그림자를 넣지 않는다.
- **Don't** 낡은 종이 질감과 담배를 떠올리는 그림을 쓰지 않는다.
- **Don't** 받지 않은 앱 화면 캡처와 아이콘을 만들어 내지 않는다.
- **Don't** 홈이 아닌 페이지에 `assets/home.css`를 연결하지 않는다. 홈에는 `assets/page.css`를 연결하지 않는다. 두 파일은 `.tray`, `.line`을 다르게 정한다.
- **Don't** 처리방침과 고객지원의 마크다운 본문을 디자인 때문에 고치지 않는다. 모양은 레이아웃과 CSS에서 바꾼다.
