# 배포 메모 — gyul0123/matchday-guide (GitHub Pages)

최초 배포: 2026-12-06 17:47 (KST)

- 저장소: https://github.com/gyul0123/matchday-guide (public)
- 실제 주소: **https://gyul0123.github.io/matchday-guide/** — HTTP 200, HTTPS 강제, 커밋 `3078f89`
- Pages 설정: **Source = `gh-pages` 브랜치 / (root)**, build_type `legacy`
  - Pickle의 GitHub App 토큰은 Pages 쓰기 권한이 없어 API로 켤 수 없었다. 대신 `gh-pages` 브랜치를 push하자 GitHub이 자동으로 Pages를 켰다(레거시 동작). 이후 소스 변경도 API로는 안 된다(403).
- 브랜치: `main`(원본) / `gh-pages`(배포본) — 현재 둘 다 같은 커밋.

## 사이트를 고칠 때

```bash
# 1) 원본 페이지 재생성
cd projects/matchday-guide && python3 build.py

# 2) 배포 폴더로 복사 (index.html, assets/, README.md 만)
cp index.html ../matchday-guide-deploy/index.html
cp -R assets ../matchday-guide-deploy/
cp README.md ../matchday-guide-deploy/README.md

# 3) 커밋 후 main·gh-pages 양쪽에 push (Pages는 gh-pages만 빌드한다)
cd ../matchday-guide-deploy
git add index.html assets README.md
git commit -m "update: ..."
git push origin main
git push origin main:gh-pages
```

push 후 30~60초 안에 https://gyul0123.github.io/matchday-guide/ 가 갱신된다.
상태 확인: `gh api repos/gyul0123/matchday-guide/pages --jq '.status'`

## 주의

- `.github/workflows/`에 파일을 push하면 GitHub App 권한(`workflows`)이 없어 거부된다. Actions 배포는 쓰지 않고 `gh-pages` 브랜치 방식을 유지한다.
- 이 메모 파일은 저장소에 올리지 않는다(`git add` 대상에서 제외).

## 검증 (2026-12-06 추가)

- `tests/test_persons.py` — 인원 1·2·3·4인에서 항공·숙박·티켓·식비·총액·비중 바·요약줄이 기대값과 같은지 3개 가이드 전부 확인(161건). `tests/test_v02.py`(57건)·`tests/test_extra.py`(12건)는 회귀 검사.
- 이 작업 환경의 playwright chromium은 시스템 라이브러리(nspr·nss·atk·xkbcommon 등)가 빠져 있어 그대로는 실행되지 않는다. `/workspace/.libs/root`에 필요한 .deb를 풀어 두었으니 아래처럼 실행한다.

```bash
cd projects/matchday-guide
LD_LIBRARY_PATH=/workspace/.libs/root/usr/lib/x86_64-linux-gnu:/workspace/.libs/root/lib/x86_64-linux-gnu \
  python3 tests/test_persons.py
```

## 2026-12-06 19:24 — UI 개선(버튼 위계) 배포

- 커밋 `8115228` — main·gh-pages 동시 push. 라이브 `https://gyul0123.github.io/matchday-guide/` 응답 200,
  올린 `index.html`과 라이브 바이트 md5 동일(`7929af80ba5bdfc9c53cb9c91df4e894`).
- 배포 전 확인: `test_v02.py` 57 · `test_extra.py` 12 · `test_persons.py` 161 = 230건 전부 통과.
- 배포본 폴더에도 `README.md`(UI 규칙 절 추가)와 `index.html`을 같이 올렸다. `assets/`는 변경 없음.
- `projects/matchday-guide.zip`도 같은 바이트로 재생성(31개 항목: index.html·README·assets 29).

### 미니앱 동기화 주의

`mini-app update aba23431-7c9d-49de-9354-118b20e7dac2 --file projects/matchday-guide/index.html`를 실행하면
**페이지 폴더 안의 이미지 파일을 최대 80개까지 같이 올린다.** `tests/shots/*.png`에 검수 스크린샷이 쌓여 있으면
그것들이 자리를 차지하므로, 스크린샷은 프로젝트 밖(`/workspace/work/ui-shots/`)에 두고 update 한다.
(2026-12-06에는 그렇게 정리해 assets 29 + src 2 = 31개만 올렸다.)

## 2026-12-06 19:36 — 종목 2단 선택 · 3단계 반응형 배포

- 커밋 `9460a8f` — main·gh-pages 동시 push. 라이브 `https://gyul0123.github.io/matchday-guide/` 응답 **200**,
  올린 `index.html`과 라이브 바이트 md5 동일(`1c99822a4095610a7fca43504f5112f5`).
- `#guides` 1단 = 스포츠 종목 3카드(`.gcard.sport[data-sport]`), 2단 = 경기 버튼(`.mbtn[data-guide]`).
  기존 종목 필터(`.fbtn`) 제거 → 오른쪽 잘림 원인 제거. NBA 선택 시 `#guide-nba` 준비중 패널.
- 반응형: ≤767 1열 / 768–1180 패드(3카드 한 줄·2열 카드) / ≥1181 컨테이너 1280 + 오른쪽 sticky 계산기 412px.
  `.ggrid`가 `.glayout > .gmain > .ggrid` 두 덩어리로 나뉘었고, 좁은 화면에서는 `display:contents` + `order`로
  기존 순서(= 계산기가 숙소/교통 다음)를 유지한다. 계산기 카드는 `#calc-{key}` 위치만 옮겼고 id는 그대로.
- 검증: `test_v02.py` 57 · `test_extra.py` 12 통과(셀렉터 수정 없음 — `[data-guide=...]`가 이제 경기 버튼).
  `tests/shot_ui.py`만 `.gcard[data-guide]` → `.mbtn[data-guide]`로 고쳤다.
  폰 390 / 패드 768·1024 / PC 1440에서 `scrollWidth == clientWidth`(가로 넘침 없음) 확인.
- 미니앱 `aba23431-7c9d-49de-9354-118b20e7dac2` update 완료(31개 파일). `projects/matchday-guide.zip`도 같은
  내용으로 재생성(31항목).
- 대표 스크린샷: `downloads/matchday-guide-v03/` (pad-1024 · phone-390 · pc-1440 · pad-epl).

## 2026-12-09 15:5x — 의견 보내기(Formspree) 추가 배포

- 커밋 `496bc2d` — main·gh-pages 동시 push. Pages status `built`, 라이브 `https://gyul0123.github.io/matchday-guide/` 200.
  올린 `index.html`과 라이브 바이트 md5 동일(`e5a6db06eca3539c49a15402d05addb1`, 1,391,033 bytes).
- 추가: 헤더 오른쪽 `의견 보내기` 아웃라인 버튼(`.opbtn`, data-opinion) + 푸터 하단 링크, `#opinionModal`
  (유형 4종·내용 필수·회신처 선택) → `https://formspree.io/f/mjyrgvrr`로 JSON POST.
- 실패 문구는 공개 사이트용 `"전송에 실패했어요. 잠시 후 다시 시도해 주세요."`(github.io 언급 없음).
- `.topbar-right`에 `margin-left:auto`를 넣어 데스크톱에서도 버튼 묶음이 헤더 오른쪽 끝에 붙게 정렬.
- 폼 숨김은 `#opinionForm[hidden]{display:none!important}` — `.mform{display:grid}`가 hidden 속성을 이겨서 필요했다.
- 검증: 브라우저 자동 테스트 30/30(모달 열림·필수검증·payload 키/헤더·성공 패널·ESC·바깥클릭·다크·390px),
  레거시 `test_v02.py` 57 · `test_extra.py` 12 통과. JS는 esprima 파싱 OK. Formspree ID는 GET 405(정상 POST 전용),
  존재하지 않는 ID는 404 → 폼은 살아 있음. 실제 제출 1건은 아직 안 보냈다(임의 테스트 POST 금지 지시).
