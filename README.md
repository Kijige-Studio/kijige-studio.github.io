# kijige-studio.github.io

기지개스튜디오(Kijige Studio)의 GitHub Pages 사이트다. 앱 소개, 개인정보처리방침, 고객지원 페이지를 호스팅한다.

## 페이지 출처

- Snow Tail 원본은 `Snow-Tail/site`에 있다. 그곳에서 고친 뒤, 이 저장소의 같은 경로로 복사한다.
- 10p 페이지와 Kurtain 페이지는 원래 `hevinxx/10p-link`, `hevinxx/kurtain-site`에서 옮겼다.
- Marginary 페이지 문구의 원본은 `hevinxx/marginary` 저장소의 `docs/store/`에 있다. 그곳에서 먼저 고친 뒤, 이 저장소로 복사한다.

## 홈에 앱 추가하기

1. `_data/apps.yml`에 항목을 추가한다. 한국어 홈(`/`)과 영어 홈(`/en/`)에 함께 나온다. 각 필드의 뜻은 파일 위쪽 주석에 있다.
2. 전용 그림이 있으면 `_includes/labels/<id>.svg`로 넣고 `art: true`를 적는다. 없으면 공용 성냥개비 그림이 나온다.
3. 휴대폰에서 스토어로 바로 이동하는 소개 페이지에는 링크에 `?stay`를 붙인다.

홈의 언어별 문구는 `_data/home.yml`에, 스타일은 `assets/home.css`에 있다. 다른 페이지는 `assets/site.css`를 쓴다.

## 주의 사항

- 예전 `hevinxx.github.io` 주소는 스토어 URL을 교체한 뒤에도 리다이렉트 스텁으로 영구 유지한다. 삭제하지 않는다.
- 사업자 정보는 `_data/business.yml` 한 곳만 수정한다. 모든 페이지 푸터에 반영된다.
- `app-ads.txt`는 AdMob용이다. 스토어 개발자 웹사이트를 이 도메인으로 바꾼 뒤에 유효하다.
