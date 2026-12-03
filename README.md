# 여백 노트 · Margin Notes

![Margin Notes — A little space for your thoughts.](margin-notes-slogan.svg)

여백 노트는 긴 글을 편하게 읽고, 읽던 곳을 쉽게 찾도록 만든 무료 티스토리 스킨입니다. 남색 양장 노트와 주홍 책갈피에서 가져온 색을 쓰고, 본문은 기기의 고딕 글꼴로 표시합니다.

[최신 버전 다운로드](https://github.com/hoon-e/margin-notes/releases/latest) · [버전별 변경 이력](CHANGELOG.md) · [버그 및 제안](https://github.com/hoon-e/margin-notes/issues)

[![밝은 테마에서 글 본문과 자동 목차를 함께 보여 주는 여백 노트 화면](preview560.webp)](preview1600.webp)

## 읽기 기능

- **자동 목차와 예상 읽기 시간** — 일반 게시글에 예상 읽기 시간이 표시됩니다. 자동 목차가 켜져 있고 `h2`·`h3` 소제목이 두 개 이상이면 목차가 표시되며, 스크롤 위치에 따라 현재 항목이 강조됩니다.
- **테마와 글자 크기** — 처음에는 기기의 라이트·다크 설정을 따릅니다. 테마는 상단에서, 글자 크기는 일반 게시글의 읽기 도구에서 바꿀 수 있습니다. 선택은 같은 브라우저에 저장됩니다.
- **코드와 표** — 코드 블록에서 줄바꿈을 켜고 끌 수 있고, 브라우저가 허용하면 코드를 복사할 수 있습니다. 일반 HTML 표가 본문 폭을 넘으면 표 영역 안에서 가로로 스크롤할 수 있습니다.
- **글 탐색** — 검색, 카테고리, 태그, 앞뒤 글 링크로 이어서 읽을 수 있습니다. 넓은 화면의 본문 폭은 최대 832px입니다.

## 티스토리에 설치하기

1. 기존 스킨은 **스킨 보관함**에 저장해 두세요.
2. [최신 릴리스](https://github.com/hoon-e/margin-notes/releases/latest)의 **Assets**에서 `Margin-Notes-<버전>.zip`을 내려받아 압축을 풉니다.
3. 블로그 관리에서 **꾸미기 → 스킨 변경 → 스킨 등록 → 추가**를 선택합니다. `skin.html`, `style.css`, `index.xml`, `preview.gif`, `preview256.jpg`, `preview560.jpg`, `preview1600.jpg`를 추가합니다.
4. **추가**를 한 번 더 눌러 `images` 폴더 안의 `reader.js` 파일을 선택합니다. 이름을 입력해 저장한 뒤 **스킨 보관함**에서 새 스킨을 적용합니다.
5. 모바일에서도 이 스킨을 사용하려면 **꾸미기 → 모바일**에서 **티스토리 모바일웹 자동 연결**을 **사용하지 않습니다**로 설정합니다.

[티스토리 스킨 등록 안내](https://notice.tistory.com/1776) · [티스토리 스킨 파일 규격](https://tistory.github.io/document-tistory-skin/common/files.html)

### 스킨 설정

- **자동 목차** — **꾸미기 → 스킨 편집 → 본문**에서 켜거나 끌 수 있습니다.
- **홈 왼쪽 광고** — **스킨 편집 → 홈 왼쪽 광고**에 애드센스 게시자 ID와 슬롯 번호를 입력하면, 화면 폭 1440px 이상인 홈 첫 페이지에서 광고를 요청합니다. 기본값은 비어 있습니다.

## 저장소와 배포

```text
.
├── skin.html
├── style.css
├── index.xml
├── preview.gif
├── preview256.webp
├── preview560.webp
├── preview1600.webp
├── images/
│   └── reader.js
├── margin-notes-slogan.svg
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .github/
│   └── FUNDING.yml
└── .gitignore
```

저장소의 미리보기는 WebP로 관리합니다. 설치용 ZIP에는 티스토리 파일 규격에 맞춘 JPG 미리보기와 `preview.gif`를 포함합니다. 새 버전을 배포할 때는 `index.xml`과 `CHANGELOG.md`를 갱신하고, 같은 번호의 `v<버전>` 태그에 `Margin-Notes-<버전>.zip`을 첨부합니다.

## 피드백과 후원

버그를 발견하면 사용한 스킨 버전, 브라우저, 문제가 발생한 페이지와 재현 순서를 알려 주세요. 기능 제안도 환영합니다. [GitHub Issues](https://github.com/hoon-e/margin-notes/issues/new)

여백 노트가 마음에 들었다면 커피 한 잔으로 개발을 후원할 수 있습니다. ☕ [Buy Me a Coffee](https://buymeacoffee.com/hoonee08)

오픈소스 [MIT 라이선스](LICENSE)로 배포합니다.
