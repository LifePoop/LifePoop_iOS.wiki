## 모듈 구조
  - App 🗂
  - Common 🗂
  - Coordinator 🗂
  - Data 🗂
  - Domain 🗂
  - Presentation 🗂

<br>

## Commit Convention

```
#이슈번호 커밋메세지 설명
```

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

## Git Flow

<img width="808" alt="CleanShot 2023-04-22 at 23 23 32@2x" src="https://user-images.githubusercontent.com/57667738/233790473-82030ac4-1eb7-45b4-b39f-1224b3fe111f.png">

- main
- dev
- feat/이슈번호-작성자명-작업명

<br>

## PR 형식
```
제목: #이슈번호 이슈명

기능 구현 내용 (변경된 사항에 대한 상세 설명)
```


