> 참고: [Udacity Git Commit Message Style Guide](https://udacity.github.io/git-styleguide/)

**협업을 진행할 때 누적되는 커밋을 상호간의 코드 리뷰와 이전 로그 탐색을 위해 커밋 메세지에 통일성을 부여해 가독성을 높이자!!!**

## 메세지 구조

- 메세지는 **제목**, **본문**, **꼬리말**로 나누고 각각 공백을 두어 구분하자!!! 
```bash
<type>: <subject>  // => 제목

<body>             // => 본문

<footer>           // => 꼬리말
```
- `type`    : 어떤 의도로 커밋했는지 명시한다.
- `subject` : 최대 50글자를 넘어가지 않게 하고 마침표는 생략한다. 영문 표기시 동사를 가장 앞에 두고 첫 글자는 대문자로 표기한다.
- `body`    : 긴 설명이 필요할 때 작성한다. **어떻게 했는지가 아닌, 무엇을 왜 했는지** 작성한다.
- `footer`  : issue tracker ID를 명시하고 싶은 경우 작성한다. (권장)

## `type`

- 타입은 태그와 제목으로 구성되며, 태그는 영어로 쓰고 첫 글자는 대문자로 작성한다.
`태그: 제목` 의 형태이며 제목 앞에만 띄어쓰기가 있다.


|태그 이름|설명|
|------|---|
| Feat | 새로운 기능을 추가할 경우
| Fix | 버그를 고친 경우
| Design | CSS 등 사용자 UI 디자인 변경
| !BREAKING CHANGE | 커다란 API 변경의 경우
| !HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우
| Style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
| Refactor | 프로덕션 코드 리팩토링
| Comment | 필요한 주석 추가 및 변경
| Docs | 문서를 수정한 경우
| Test | 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)
| Chore | 빌드 태스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)
| Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
| Remove | 파일을 삭제하는 작업만 수행한 경우


## 태그 작성 방법

### 1. 기능

- Feat, Fix, Design, !BREAKING CHANGE 태그가 기능 태그의 종류다.

```bash
Feat: 새로운 기능을 추가할 경우
Fix: 버그를 고친 경우
Design: CSS 등 사용자 UI 디자인 변경
!BREAKING CHANGE: 커다란 API 변경의 경우 (ex API의 arguments, return 값의 변경, DB 테이블 변경, 급하게 치명적인 버그를 고쳐야 하는 경우)
```
- 추가적인 문맥 정보를 제공하기 위한 목적으로 괄호 안에 적을 수도 있다.
  - e.g 
  ```bash
  "Feat(navigation): "
  "Fix(database): "
  ```

### 2. 개선

- Style, Refactor, Comment 태그가 개선 태그의 종류다.

```bash
Style: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
Refactor: 프로덕션 코드 리팩토링, 새로운 기능이나 버그 수정없이 현재 구현을 개선한 경우
Comment: 필요한 주석 추가 및 변경
```

Style의 경우 오타 수정, 탭 사이즈 변경, 변수명 변경 등에 해당하고, Refactor의 경우 코드를 리팩토링 하는 경우에 적용할 수 있다. 

### 3. 그 외

- Docs, Test, Chore, Rename, Remove 태그가 그 외 태그의 종류다.

```bash
Docs: 문서를 수정한 경우
Test: 테스트 추가, 테스트 리팩토링 (프로덕션 코드 변경 없음)
Chore: 빌드 태스크 업데이트, 패키지 매니저 설정할 경우 (프로덕션 코드 변경 없음)
Rename: 파일 혹은 폴더명을 수정하는 경우
Remove: 사용하지 않는 파일 혹은 폴더를 삭제하는 경우
```

Docs의 경우 README.md 수정 등에 해당하고, Test는 test 폴더 내부의 변경이 일어난 경우에만 해당한다.

Chore의 경우 package.json의 변경이나 dotenv의 요소 변경 등, 모듈의 변경에 해당된다. 

## 제목 작성법





