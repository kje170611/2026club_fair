# 경기자동차과학고 동아리발표회 안내 웹앱

휴대폰으로 동아리별 활동 내용, 장소, 교시, 위치를 확인하는 웹페이지입니다.

| 파일 | 내용 |
|---|---|
| index.html | 웹앱 본체. 동아리 목록이 들어 있어 이 파일만으로도 작동합니다 |
| campus.jpg | 본교 안내도(항공 사진) |
| floor.jpg | 층별안내도 |
| emblem.png | 학교 마크 |

## 1. GitHub Pages에 올리기 (10분)
1. github.com에 가입하고 로그인합니다.
2. 오른쪽 위 **+ → New repository**를 누르고 이름(예: `club-fair`)을 정한 뒤 **Public**으로 만듭니다.
3. **Add file → Upload files**에서 위의 4개 파일을 끌어다 놓고 **Commit changes**를 누릅니다.
4. **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)**로 고르고 **Save**를 누릅니다.
5. 1~2분 뒤 `https://아이디.github.io/club-fair/` 주소로 열립니다. 이 주소로 QR코드를 만들어 배포하세요.

## 2. 동아리 목록을 구글 시트와 연결하기
1. `동아리발표회_동아리목록.xlsx`를 구글 드라이브에 올리고 **구글 스프레드시트로 열기 → 파일 → Google Sheets로 저장**을 합니다.
2. **파일 → 공유 → 웹에 게시**에서 `동아리목록` 시트와 **쉼표로 구분된 값(.csv)**을 고르고 게시한 뒤 주소를 복사합니다.
3. GitHub에서 `index.html`을 열고 연필 아이콘(Edit)을 누릅니다.
4. `const CONFIG = { sheetCsv:'', ...` 줄을 찾아 `sheetCsv:''`의 따옴표 안에 주소를 붙여 넣고 **Commit changes**를 누릅니다.

이후에는 시트만 고치면 됩니다. 구글의 게시 방식 때문에 반영까지 최대 5분쯤 걸려요.
시트 연결이 끊겨도 index.html 안에 저장된 목록이 대신 나옵니다.

## 3. 사진 올리기 연결하기
1. 구글 폼을 새로 만들고 질문 두 개를 넣습니다.
   - `동아리명`: **단답형**, 필수
   - `사진`: **파일 업로드**, 이미지만, 최대 5개, 최대 10MB
2. 폼의 **응답 → 스프레드시트에 연결**로 응답 시트를 만듭니다. 그 시트 맨 오른쪽에 `숨김` 열을 추가합니다. 문제 있는 사진은 그 줄의 `숨김` 칸에 O를 적으면 앱에서 사라집니다.
3. 응답 시트도 **파일 → 공유 → 웹에 게시 → (응답 시트) · CSV**로 게시하고, 주소를 `photoCsv`에 넣습니다.
4. 폼 오른쪽 위 ⋮ → **미리 채워진 링크 가져오기**에서 동아리명에 아무 글자나 쓰고 **링크 가져오기**를 누른 뒤 링크를 복사합니다.
   - `…/viewform` 까지를 `formUrl`에 넣습니다.
   - 링크 안의 `entry.123456789` 부분(숫자는 폼마다 다름)을 `formEntry`에 넣습니다.
5. 구글 드라이브에 생긴 사진 폴더(`폼 이름 (File responses)`)를 **공유 → 링크가 있는 모든 사용자 → 뷰어**로 바꿉니다. 이렇게 해야 앱에서 사진이 보입니다.

> 학교 구글 계정 정책상 "링크가 있는 모든 사용자" 공유가 막혀 있으면 사진이 앱에 보이지 않습니다. 17일 테스트에서 꼭 확인하세요.

완성된 설정 예시:
```js
const CONFIG = { sheetCsv:'https://docs.google.com/spreadsheets/d/e/…/pub?gid=0&single=true&output=csv',
                 formUrl:'https://docs.google.com/forms/d/e/…/viewform',
                 formEntry:'entry.123456789',
                 photoCsv:'https://docs.google.com/spreadsheets/d/e/…/pub?gid=…&single=true&output=csv' };
```

## 4. 17일 확인 목록
- [ ] 아이폰과 갤럭시에서 QR로 열리는지
- [ ] 시트에서 한 동아리의 장소를 바꾸면 5분 안에 앱에 반영되는지
- [ ] 사진 올리기 → 앱 상세 화면에 사진이 보이는지
- [ ] 지도 핀이 실제 교실 위치와 맞는지
