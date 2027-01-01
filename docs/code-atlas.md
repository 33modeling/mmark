# mmark · 코드와 운영 흐름

[README](../README.md) · [SVG](./code-atlas.svg) · [Git `2a3c6f36a8`](https://github.com/33modeling/mmark/tree/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840)

대상 파일 6개 중 6개를 선택했습니다. 실행 기록은 수집하지 않습니다. 경로와 줄 번호를 누르면 분석한 버전으로 이동합니다.

![mmark · 소스에서 확인한 구조](./code-atlas.svg)

## 01 · 데이터가 드나드는 지점

각 단계에서 찾은 독립적인 코드 위치입니다. 같은 데이터가 모든 지점을 통과하는지는 호출부에서 확인하세요.

- **입력** · `input` [`main.go:151`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/main.go#L151) · `addEventListener` [`assets/app.js:54`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L54)
- **처리** · `buildThemeCSS` [`main.go:205`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/main.go#L205) · `encodeURIComponent` [`assets/app.js:14`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L14)
- **출력** · `renderer` [`main.go:40`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/main.go#L40) · `textContent` [`assets/app.js:44`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L44)

## 02 · 주요 호출 순서

[`assets/app.js:84`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L84) · `setupToc` · 함수 호출식

1. [`filter:89`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L89)
2. [`call:89`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L89)
3. [`createElement:94`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L94)
4. [`appendChild:106`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L106)
5. [`addEventListener:111`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L111)
6. [`updateActive:135`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L135)

소스에 나타난 순서입니다. 분기, 중첩 호출, 비동기 처리에 따라 실행 순서는 달라집니다.

## 03 · 변경 영향

파일 사이의 역참조를 찾지 못했습니다. 문자열로 조합하는 경로와 외부 소비자는 별도로 확인해야 합니다.

## 04 · 구성 요소와 경계

[구조도](./code-structure.svg)에서 모듈과 선언 위치를 확인할 수 있습니다.

- **화면** · `body` [`main.go:141`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/main.go#L141) · `document.querySelector` [`assets/app.js:5`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L5)
- **통신** · `fetch` [`assets/app.js:16`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L16)

- [`runSearch:403`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L403) → 호출식 [`cancelScheduledSearch:355`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L355) · 호출식 [`clearMarks:361`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L361) · 호출식 [`activate:442`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L442)
- [`onChange:62`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L62) → 호출식 [`applyTheme:27`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L27) · 호출식 [`renderMermaidDiagrams:307`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L307)
- [`setupMath:279`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L279) → 호출식 [`renderProtectedMath:260`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L260) · 호출식 [`protectInlineDollarMath:216`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L216)

## 05 · 다른 저장소와의 연결

검사한 코드·설정과 README에서 표시할 직접 참조를 찾지 못했습니다.

## 06 · 저장 구조와 관계

분석 범위에서 CREATE TABLE 선언을 찾지 못했습니다. 외부 DB나 ORM이 있을 수 있습니다.

## 07 · 빌드와 배포

파일별 선언 순서입니다. 배포 성공 여부는 원격 실행 기록으로 확인하세요.

- [`go.mod`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/go.mod) · [`go.mod:1`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/go.mod#L1)
- [`.github/workflows/release.yml`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/.github/workflows/release.yml) · [`Actions:1`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/.github/workflows/release.yml#L1) → [`actions/checkout:14`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/.github/workflows/release.yml#L14) → [`actions/setup-go:16`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/.github/workflows/release.yml#L16)

## 08 · 문서 갱신

소유자 PC의 갱신기가 기본 브랜치의 새 커밋을 확인하고 입력이 달라졌을 때 이 문서와 그림을 다시 만듭니다. 관리 영역을 직접 고치거나 브랜치가 바뀌면 자동 반영을 중단합니다.

## 09 · 테스트 근거

테스트 파일 후보 1개 · 테스트에서 직접 참조한 파일 0개. 이 수치는 실행 통과율이나 코드 커버리지를 나타내지 않습니다.

루트 또는 coverage 폴더에 사용할 수 있는 coverage-summary.json이 없어 줄 커버리지는 미확인입니다.

[`main_test.go`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/main_test.go)

## 10 · 유지보수 점검

순환 참조 그룹 0개 · 1 KiB 이상 동일 파일 그룹 0개. 정적 참조와 Git 파일 내용을 기준으로 확인했습니다.

Python과 JS·TS의 이름 있는 함수 33개 중 80줄 초과 1개, 분기 지표 15 초과 0개입니다. 지표는 1에 조건식, 반복, 예외 분기와 논리식 등을 더한 검토용 수치입니다.

- 길이 · [`setupSearch:341`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L341) (166) · [`setupToc:84`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L84) (53) · [`protectInlineDollarMath:216`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L216) (43)
- 분기 지표 · [`setupSearch:341`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L341) (8) · [`skipMathTextNode:206`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L206) (7) · [`applyTheme:27`](https://github.com/33modeling/mmark/blob/2a3c6f36a8ace0edb0df8b261a1466c0f9bee840/assets/app.js#L27) (6)
