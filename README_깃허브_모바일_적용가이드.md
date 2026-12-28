# 일일 루틴 (GitHub Pages + 모바일 PWA 패키지 v6.13)

사용자님의 최신 커스텀 일정(**07:00 기상 / 운동 2회(07:15, 14:00) / 이직 준비 3h(08:30, 12:00) / 점심 11:00 / 영어(12:30, 16:00) / 저녁 18:00 / 취침 23:00**)과 **2026-12-28 연말 근황·새해 계획 영어 예문**, 기존 저장소 키(`daily_routine_dashboard_v6_5` / `daily_routine_dashboard_v6_5_sync`)를 100% 그대로 보존한 GitHub Pages 모바일 PWA 패키지입니다.

## 포함된 파일
- `index.html` — 메인 앱 (`<title>일일 루틴</title>`, 모바일 비고정 슬림 헤더·`⋯` 메뉴 토글, `하루 비우기`/`MD 다운로드`/`백업`/`복원`/`연결 테스트` 버튼 정상 동작, PWA 설치 버튼 & `sw.js` 등록)
- `manifest.json` — 앱 이름(`일일 루틴`), 아이콘, `standalone` 설정
- `sw.js` — 오프라인 앱 셸 캐싱 (`script.google.com` 등 구글 시트 동기화 요청은 캐시 없이 네트워크 직통)
- `icons/` — `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`
- `.nojekyll` — GitHub Pages 정적 파일 누락 방지용 빈 파일
- `README_깃허브_모바일_적용가이드.md` — 지금 보시는 안내 문서

## GitHub (`hotdog1777-lang/daily-routine`) 적용 3단계
1. 이 ZIP 파일의 **압축을 풉니다**.
2. GitHub 저장소(`https://github.com/hotdog1777-lang/daily-routine`)의 **루트 경로**에서 **`Add file` → `Upload files`**를 누르고, 압축을 푼 파일/폴더 전체(`index.html`, `manifest.json`, `sw.js`, `icons/`, `.nojekyll`, `README_깃허브_모바일_적용가이드.md`)를 드래그해 업로드한 뒤 **`Commit changes`**를 누릅니다.
   - *이미 세팅이 끝나 있어 화면 파일만 바꾸고 싶다면 `daily_routine_v6_13_index.html`을 `index.html`로 이름 바꿔 덮어써도 됩니다.*
3. **Settings → Pages**에서 Branch가 `main` / `/ (root)`로 되어 있으면 1~2분 뒤 `https://hotdog1777-lang.github.io/daily-routine/`에 반영됩니다.

## 모바일(안드로이드) · PC Chrome 앱 설치 & 동기화
1. **안드로이드 Chrome**: 위 주소로 접속해 상단의 **`📲 앱 설치`** 버튼(또는 우측 상단 `⋮` → **`홈 화면에 추가`**)을 누르면 홈 화면에 `일일루틴` 앱이 추가됩니다.
2. **PC Chrome**: 주소창 오른쪽의 설치 아이콘(모니터+화살표)을 누르면 별도 앱 창으로 실행됩니다.
3. **구글 시트 동기화**: 상단 **`클라우드 연동`**(모바일은 `☁️`)에 기존 Apps Script 웹 앱 URL(`/exec`)을 붙여넣고 **`연결 테스트` → `설정 저장` → `시트에서 가져오기`**를 누르세요.
