# Atlas---Province-Game
Alpha Version.

## 계정과 자동 업데이트
- 계정 로그인: 메인 메뉴에서 구글 계정으로 로그인합니다.
- 망치 버튼: 최신 버전을 내려받아 적용합니다.
- 파일 버튼(상급 관리자 전용): `index.html`을 버전·설명과 함께 올립니다. Firebase 규칙 파일도 따로 올릴 수 있으며, 창작 마당 관리자 탭에서 복사해 콘솔에 직접 게시합니다.

## 서버 설정
Firebase Realtime Database 규칙의 `rules` 안에 추가합니다.

    "upd": { ".read": true, ".write": "상급 관리자 조건" }

`.write`에는 `admin/check`를 읽게 해 주는 조건을 그대로 넣습니다. `true`로 두면 안 됩니다.

`rulenew`, `verlog` 항목도 필요합니다(함께 제공한 규칙 파일에 들어 있습니다).

## 배포
- 로그인은 `https` 사이트에서만 됩니다.
- 직접 배포할 때는 `window.PW_BUILD` 값을 현재 시각(`Date.now()`)으로 바꿉니다.
- 업데이트에 문제가 있으면 주소 뒤에 `?noupd`를 붙입니다.
