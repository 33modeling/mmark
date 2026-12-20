> **작업 순서** · 이 문서와 [프로젝트 안내](./README.md)를 먼저 읽는다. 수정할 파일까지 경로를 따라 하위 지침을 확인하고, 기존 변경 사항과 이번 작업의 검증 범위를 구분한다.

<!-- repo-navigation:begin -->
# 에이전트 작업 가이드 · mmark

- 작업 전 읽을 문서 · `README.md`, `docs/ARCHITECTURE.md`, `docs/CODE.md`, `docs/USAGE.md`.

## 변경 지점 찾기

- 환경·빌드 설정 · `go.mod`. 버전과 작업 디렉터리를 확인하고 기존 잠금 파일을 유지한다.
- 진입 후보 — `main.go` · `renderMarkdown`, `loadRecentFiles`, `validTheme`, `buildThemeCSS`
- 진입 후보 — `assets/app.js` · `runSearch`, `renderMermaidDiagrams`, `setupPolling`, `setupTheme` · `requestAnimationFrame`, `fetch`, `setInterval`
- `math.go` · `parseBackslashMath`, `parseDollarMath`, `Parse`, `renderMathBlock`
- `os_other.go` · `attachConsole`, `fatalUI`, `canChooseMarkdownFile`, `chooseMarkdownFile`
- `os_windows.go` · `attachConsole`, `fatalUI`, `canChooseMarkdownFile`, `chooseMarkdownFile`
- `assets/github-markdown-dark.css` · `markdown-body`
- `assets/github-markdown-light.css` · `markdown-body`
- 자료·설정 — `assets/help.md` · `사용 방법`
- 작성 당시 변경 이력에서 함께 살펴볼 파일 · `main.go`, `main_test.go`, `math.go`. 작업 시점에는 `git log -5 --oneline -- .`에서 범위를 다시 확인한다.

## 작업 순서와 회귀 기준

- `assets/app.js` · `closeSearch` 정의 부근의 `cancelScheduledSearch`, `clearMarks`, `flushSearch`, `activate` 호출을 대조한다. 입력 가공과 결과 반영 중 어느 단계에서 값이 달라지는지 나눠 본다.
- `assets/app.js` · `click`, `change`, `scroll`, `input`, `keydown` 이벤트 등록 지점을 찾는다. 동일 동작에서 핸들러가 두 번 불리거나 화면 전환 후 남는지 확인한다.
- 대표 입력 한 건으로 변경 전 결과를 남긴다. 정상 입력과 빈 값, 경계값을 비교한다. 성공 후 같은 동작을 다시 수행했을 때 이전 결과와 상태가 섞이지 않는지 확인한다.
- 모바일 세로 화면과 넓은 화면에서 긴 제목, 키보드 포커스, 뒤로 이동과 다시 열기를 확인한다. 표시만 바꾼 경우 저장 형식과 원본 값이 유지되는지 대조한다.
- `assets/app.js` · 중지와 재진입에서 예약된 콜백이 누적되지 않는지 확인한다. 탭 복귀 직후의 시간 차도 검사한다.
- `assets/app.js` · 느린 응답, 실패 응답, 이전 요청이 나중에 도착한 경우를 대역으로 확인한다. 외부 연결 없이 재현 가능하게 한다.

## 검증과 인계

- 검사 후보 · `main_test.go` — `renderMarkdownBodyForTest`, `TestResolveKeepsPathsInsideBaseDir`.
- 자동화 정의 · `.github/workflows/release.yml`. 트리거와 작업 경로를 읽고 배포·외부 쓰기 단계를 로컬 테스트로 실행하지 않는다.
- 작업 전후 `git status --short`로 기존 변경을 구분한다. `git diff --cached --check`와 `git diff --cached --stat`으로 커밋 범위를 확인한다. 실행한 검사와 미실행 사유를 구분하고 인증값과 개인 자료는 제외한다.
<!-- repo-navigation:end -->
