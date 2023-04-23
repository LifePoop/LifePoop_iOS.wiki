## Git Flow

<img width="908" alt="CleanShot 2023-04-23 at 12 40 43@2x" src="https://user-images.githubusercontent.com/57667738/233818571-7ac3dd75-98b3-4575-8e72-a394da3154ab.png">  

- 브랜치명
  - main(master)
  - dev
  - feat/이슈번호-작성자명-이슈명

<br>

## Commit Convention

```
#이슈번호 커밋메세지 커밋제목

- 변경사항
```
- 커밋 메세지 목록
  - feat: 새로운 기능 또는 파일 추가
  - refactor: 리팩토링 작업 (로직에는 변경X, 구조나 코드 흐름, 성능 등을 개선)
  - fix: 버그 수정
  - test: 테스트 코드의 추가나 테스트 코드에 대한 리팩토링 작업 (메인 코드는 변경 X)
  - env: plist, build number, 기타 설정 관련 수정 사항
  - move: 파일의 디렉토리 위치를 변경한 경우
  - rename: 파일, 폴더, 패키지 등의 이름만 변경한 경우
  - remove: 파일, 폴더, 패키지, 코드를 삭제한 경우
  - chore: 빌드와 관련된 내부 파일, 세팅 파일 등 수정, 주석의 작성이나 변경
  - docs: 문서 수정(readme)


<br>

## Issue, Pull Request
- Issue
  ```
  제목: #Issue번호 작업내용
  내용: 구현 및 변경된 사항에 대한 상세 설명, 필요시 사진 또는 영상 첨부
  ```
  - Assignee 설정
  - Task 단위 이슈 작성 및 branch 분기

- Pull Request
  - 코드 리뷰 및 개선
  - 완료시 dev 브랜치에 merge



