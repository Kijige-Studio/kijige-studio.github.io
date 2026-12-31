# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

**주 방문자: 스튜디오를 알아보는 사람.** 협업자, 언론, 동료 개발자가 해당한다. 이 방문자는 기지개스튜디오가 누구이고 어떤 앱을 만들었는지 살펴본다.

아래 방문자는 현재 페이지 구성에서 확인된다. 주 방문자보다 우선순위가 낮다.

- 앱을 받으려는 사람: 공유 링크로 들어와 스토어로 이동한다.
- 기존 앱 이용자: 처리방침, 고객지원, 데이터 삭제 방법을 찾는다.
- 스토어·광고 심사자: 처리방침, 사업자 정보, `app-ads.txt`를 확인한다.

## Product Purpose

기지개스튜디오(Kijige Studio)의 공식 사이트다. 스튜디오와 앱을 소개하고, 앱 운영에 필요한 공개 문서를 호스팅한다.

주 방문자가 스튜디오의 성격과 앱 4개를 파악하면 성공이다. 정량 목표는 정하지 않았다.

## Positioning

작고 부담 없는 앱을 만드는 스튜디오다. 앱 하나는 기능 하나에 집중한다.

사이트의 기존 문구가 이 특징을 뒷받침한다.

- 스튜디오: "일상에 필요한 작은 앱을 만드는 1인 스튜디오입니다."
- 10p: "많이 읽지 않아도 괜찮아요. 오늘 읽은 만큼 기록해 보세요."
- Snow Tail: "한 판은 1~3분입니다."

## Operating Context

- GitHub Pages가 Jekyll로 사이트를 빌드한다. 별도 빌드 도구는 없다.
- Snow Tail 페이지의 원본은 `Snow-Tail/site`에 있다. 원본을 먼저 고친 뒤 이 저장소로 복사한다.
- Marginary 페이지 문구의 원본은 `hevinxx/marginary` 저장소의 `docs/store/`에 있다. 원본을 먼저 고친 뒤 이 저장소로 복사한다.
- 사업자 정보의 원본은 `_data/business.yml` 하나다. Jekyll 레이아웃을 쓰는 페이지의 푸터에 반영된다.
- 앱의 소개 페이지와 문서 페이지는 모두 `_layouts/app.html`을 쓴다.

## Capabilities and Constraints

### 앱

| 앱 | 설명 | 플랫폼 | 상태 |
|---|---|---|---|
| Snow Tail | 같은 색 눈덩이 3개를 모아 눈사람을 만드는 캐주얼 퍼즐 액션 게임 | Android, iOS | 스토어 링크 있음 |
| 10p | 오늘 읽은 만큼 기록하는 독서 기록 앱 | Android, iOS | 스토어 링크 있음 |
| Kurtain | 인스타그램 릴스와 탐색 피드를 가리는 앱. 검색은 그대로 쓴다 | Android | 스토어 링크 있음 |
| Marginary | 유튜브 영상 옆에서 이용자의 AI 계정으로 영상을 요약하는 확장 프로그램 | Chrome | 출시 준비 중(2026-12-30 기준) |

### 확정된 제약

- **기존 URL을 유지한다.** 스토어와 앱에 등록된 처리방침, 고객지원, 데이터 삭제 주소를 바꾸지 않는다.
- **스토어 이동을 유지한다.** `/snow-tail/`과 `/10p/`는 Android와 iOS에서, `/kurtain/app/`은 Android에서 스토어로 바로 이동한다. 쿼리에 `stay`가 있으면 페이지에 머문다.
- **한국어와 영어를 함께 제공한다.** 새 페이지와 바뀐 페이지에 적용한다.

### 저장소 문서에 적힌 제약

- `app-ads.txt`는 AdMob용이다. 사이트 루트에 둔다.
- 예전 `hevinxx.github.io` 주소의 리다이렉트 스텁은 삭제하지 않는다.
- Kurtain은 Instagram, Meta와 제휴하지 않았다. Marginary는 YouTube, OpenAI, Anthropic과 제휴하지 않았다. 이 고지를 유지한다.

### 미정

- Jekyll 구조의 유지 여부: 필수 조건으로 확정하지 않았다. 구조를 바꾸기 전에 확인한다.
- 한·영 제공 방식: 현재 한 페이지에 함께 쓰는 방식과 언어별 페이지로 나누는 방식이 섞여 있다.

## Brand Commitments

- 한국어 이름은 "기지개스튜디오", 영어 이름은 "Kijige Studio"다.
- 앱 이름은 Snow Tail, 10p, Kurtain, Marginary(마지너리)로 표기한다.
- Snow Tail의 태그라인은 "Every tail tells a tale."이다.

## Evidence on Hand

- 앱 아이콘: `10p/icon.png`(256×256), `kurtain/app/icon.png`(192×192)
- Snow Tail 공유 이미지: `snow-tail/og-image.png`(1024×500)
- 앱 그래픽: `assets/art/`와 `_includes/labels/`. 출처는 `DESIGN.md`에 있다.
- 앱 화면: `assets/shots/`의 Snow Tail, 10p, Kurtain, Marginary 화면. 스튜디오의 마케팅 폴더에 있는 실제 화면을 줄인 파일이다.
- 소개 영상: `assets/video/`의 Marginary 영상(한국어, 영어). 마케팅 폴더의 `002-snap` 가로 영상을 줄인 파일이다.
- 앱 설명과 기능 문구: 각 앱의 소개 페이지
- 사업자 정보: `_data/business.yml`

저장소에 없는 자료는 다음과 같다. 만들어 내지 않는다.

- 스튜디오 로고, 제작자 소개와 사진
- 이용자 후기, 다운로드 수, 평점, 언론 보도, 수상 이력

## Product Principles

1. 스튜디오를 처음 보는 사람이 누가 무엇을 만드는지 먼저 알게 한다.
2. 앱의 크기를 부풀리지 않는다. 작고 부담 없다는 특징을 그대로 전한다.
3. 등록된 주소와 공유 링크의 동작을 디자인보다 우선한다.
4. 한국어 방문자와 영어 방문자에게 같은 정보를 제공한다.
5. 확인된 사실만 쓴다. 앱마다 데이터 처리 방식이 다르므로 한 앱의 설명을 스튜디오 전체에 적용하지 않는다.
