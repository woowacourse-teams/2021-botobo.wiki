## Git branch 전략
|브랜치|역할|규칙|
|--|--|--|
|main|주요 브랜치(운영 환경)|단일 브랜치. 삭제하지 않는다.|
|develop|개발 환경(베타 배포용)|최신 main 브랜치에서 만든다. main 브랜치에 머지하면 최신화된 상태를 유지한다.|
|feature|신규 기능 개발|최신 develop 브랜치에서 만든다. develop 브랜치에 머지하면 삭제한다.|
|fix|개발 환경 버그 수정|최신 develop 브랜치에서 만든다. develop 브랜치에 머지하면 삭제한다.|


## Commit Convention
### type
* feat: 새로운 기능 추가
* fix: 버그 수정  
* refactor: 코드 리팩토링  
* docs: 문서 관련  
* test : 테스트 추가 및 수정
* etc: 빌드 관련, CI 설정, 스타일 설정, 그 외   

## PR Convention
* 제목 : 제목은 이슈와 동일하게  
* 내용 : 1. 작업내용 2. 주의사항
* PR 작성 시 리뷰어 할당  
* 프로젝트 할당  
* approve, request change 등의 리뷰를 남길 때에는 남기고 나서 카톡에 알려주기
* 모두에게 리뷰를 받으면 직접 본인의 PR 머지, 브랜치 삭제
