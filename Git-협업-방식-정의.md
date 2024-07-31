## Commit
### Commit 단위

### Commit 메시지
commit 메시지 규칙은 다음과 같이 정의한다.

- title / detail 의 경우 한국어로 기록한다.
    - 모두 명령형으로 기록한다. 예를 들어 `게시판을 구현하였습니다` → X `게시판 구현`

```
<scheme>: <title>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

```
feat: onUrlChange 이벤트

$browser 에 이벤트 추가:
- 가능한 경우 popState 이벤트 전달
- popState 사용할 수 없는 경우 hashChange 이벤트 전달
- popState hashChange 모두 사용할 수 없는 경우 폴링 수행

Closes #18
```

https://gist.github.com/stephenparish/9941e89d80e2bc58a153

https://meetup.nhncloud.com/posts/106

## Branch
- Git flow 방식을 사용하도록 한다.
  - main : 실제 배포 가능한 상태
    - develop : 개발이 완료된 기능들
      - { feature | fix | chore | refactor }/#issueNumber : 해당 이슈를 해결하는 브랜치 
- Fork 해서 각자 fork repository에서 develop 에서 이슈에 대한 브랜치를 분기하고 작업이 완료되면 PR을 develop 으로 요청합니다

## PR
- PR 에는 다음과 같은 내용을 명시합니다.
  1. 변경 내용 명시
  2. 주목해야하는 코드/커밋 명시

- PR 시 1 명 이상의 Approve 가 필요합니다.
