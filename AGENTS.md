<!-- repo-navigation:begin -->
# mmark 작업 지침

윈도우에서 설치 없이 쓰는 초간단 마크다운 뷰어. `mmark.exe` 파일 하나가 전부입니다.

먼저 `README.md`를 읽는다. 더 필요하면 `docs/CODE.md`(파일별 역할과 핵심 로직), `docs/ARCHITECTURE.md`(설계와 모듈 연결), `docs/USAGE.md`(실행, 검사, 배포 방법), `docs/code-atlas.md`(데이터 흐름과 바꿀 때 영향받는 곳)를 본다. 고칠 파일이 있는 폴더에 `AGENTS.md`가 따로 있으면 그 규칙을 먼저 따른다.

## 고치는 곳

- `assets/icon.svg`: `//go:embed` 대상이 아니다. README 이미지 전용. favicon은 `pageTmpl`에 data URI로 별도 작성(512×512 대 100×100 viewBox). 같은 도안의 두 사본이므로 …
- `main.go`: 시작 파일
- `assets/app.js`: 시작 파일
- `assets/help.md`: 자료와 설정
- `math.go`: 주요 함수 `parseBackslashMath`, `parseDollarMath`, `Parse`
- `os_other.go`: 주요 함수 `attachConsole`, `fatalUI`, `canChooseMarkdownFile`
- `os_windows.go`: 주요 함수 `attachConsole`, `fatalUI`, `canChooseMarkdownFile`
- `assets/github-markdown-dark.css`
- `assets/github-markdown-light.css`

## 일하는 규칙

- 질문에는 답만 한다. 고치라는 말이 있을 때 고치고, 시킨 범위만 바꾼다.
- 시작할 때 `git status --short`를 본다. 내가 바꾸지 않은 변경은 그대로 두고, 내 파일만 골라 커밋한다.
- 파일 이름, 명령, 숫자는 기억이 아니라 파일을 열어 확인하고 쓴다. 확인하지 못한 것은 확인하지 못했다고 적는다.
- 비밀번호, 토큰, 개인 자료는 커밋과 출력에 넣지 않는다. 커밋 문구와 파일에 AI 도구 이름이나 서명을 넣지 않는다.

## 끝내는 기준

1. 바꾼 파일을 다시 열어 내용을 확인했고, 실행할 수 있는 파일은 직접 실행해 결과를 봤다.
2. 커밋하고 push한 뒤 `git ls-remote origin HEAD`가 내 커밋과 같은지 확인했다.
3. 보고에 바뀐 점, 실행한 명령과 결과, 하지 못한 확인을 적었다.
<!-- repo-navigation:end -->

<!-- guide-maintenance:begin -->
## 작업 지침을 갱신할 때

- 입력과 변환 결과를 짝지어 검사하고 수식과 일반 문장이 함께 있는 문서에서 원문이 빠지지 않는지 확인한다. (`main.go`, `main_test.go`)
- 원본이나 생성 경로가 바뀌면 이 문서의 해당 경로와 검증 방법을 갱신한다. 실행 명령은 작업 위치와 통과 기준을 함께 적고 배포 단계가 있으면 반영 대상까지 확인한다.
- 새 저장소를 만들면 그 코드와 설정을 조사해 첫 커밋에 루트 `AGENTS.md`를 포함한다. 목적, 편집 원본과 생성물, 검증한 명령과 통과 기준, 해당하는 배포 절차를 적고 첫 푸시 후 원격 파일을 확인한다.
<!-- guide-maintenance:end -->

<!-- local-model:begin -->
## 로컬 모델에 맡겨 볼 일

새 PC에서 Muse Glimmer 30B나 Qwen4-35B-A3B 같은 로컬 모델로 작업할 때 이 목록에서 고른다. 두 모델은 글과 이미지를 읽고 글만 쓴다. 이 저장소에서 돌려 본 기록은 아직 없으니(2026-12-29) 한 번에 한 가지만 맡기고, 위 규칙과 검사로 결과를 확인한다.

- `math.go`의 `parseDollarMath`에서 금액 표기와 수식을 구분하지 못하는 입력 찾기와 `main_test.go`에 시험 추가
- `math.go`의 `parseBackslashMath`에서 닫히지 않은 수식과 표 안 수식 처리 점검
- `main.go`의 UTF-16·CP949 판별에서 짧은 한글 파일이 깨지는 사례를 `main_test.go`로 확인
- `main.go`의 한글 제목 앵커에서 같은 제목과 기호가 있는 경우 링크 점검
- `assets/app.js`의 본문 검색에서 굵은 글씨나 링크로 나뉜 낱말을 놓치는 경우 찾기
- `assets/help.md`와 `docs/USAGE.md`의 기능·실행 방법 차이 찾기
- 어두운 화면 캡처를 읽고 표·코드·수식의 글자색 문제를 찾아 `assets/github-markdown-dark.css` 고치기

로컬 모델만으로 안 되는 일:

- Windows에서 실행 파일과 파일 연결 확인
- 실제 프린터·PDF 인쇄 결과 확인
- 실행 파일 빌드 배포와 서명
<!-- local-model:end -->
