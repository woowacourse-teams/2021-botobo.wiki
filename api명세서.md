* 개발단계에 반영된 API 명세서는 [여기](https://botobo.r-e.kr/api/docs/index.html)에서 확인하실 수 있습니다.
* 상용단계에 반영된 API 명세서는 [여기](https://botobo.kro.kr/api/docs/index.html)에서 확인하실 수 있습니다.

## 로그인
## Request
`POST /api/login`
```json
{
  "code" : "githubCode"
}
```
## Response
```json
{
  "accessToken" : "botobo.access.token"
}
```
## 문제집 추가
### Request
`POST /api/workbooks` 
```json
{
  "name" : "Java 문제집",
  "opened" : true,
  "tags": [
      {
        "id": 0,
        "name": "java"
      },
      {
        "id": 0,
        "name": "자바"
      }
   ]
}
``` 
### Response
```json
{
  "id" : 1,
  "name" : "Java 문제집",
  "opened" : true,
  "cardCount" : 0,
  "tags": [
      {
        "id": 1,
        "name": "java"
      },
      {
        "id": 2,
        "name": "자바"
      }
   ]
}
```
## 문제집 보기
### Request
`GET /api/workbooks`  
### Response
```json
[
    {
      "id": 1,
      "name": "Java",
      "cardCount": 20,
      "opened": true,
      "tags": [
        {
          "id": 1,
          "name": "java"
        },
        {
          "id": 2,
          "name": "자바"
        }
      ]
    },
    {
      "id": 2,
      "name": "Spring",
      "cardCount": 15,
      "opened": true,
      "tags": [
        {
          "id": 1,
          "name": "java"
        },
        {
          "id": 3,
          "name": "스프링"
        }
      ]
    },
    {
      "id": 3,
      "name": "React",
      "cardCount": 8,
      "opened": false,
      "tags": []
    }
]
```
## 문제집 수정
### Request
`PUT /api/workbooks/{id}` 
```json
{
  "name" : "Java 문제집",
  "opened" : true,
  "cardCount" : 0,
  "tags": [
      {
        "id": 1,
        "name": "java"
      },
      {
        "id": 2,
        "name": "자바"
      },
      {
        "id": 0,
        "name": "보또보"
      }
   ]
}
``` 
### Response
```json
{
  "id" : 1,
  "name" : "Java 문제집 수정",
  "opened" : false,
  "cardCount" : 0,
  "tags": [
      {
        "id": 1,
        "name": "java"
      },
      {
        "id": 2,
        "name": "자바"
      },
      {
        "id": 3,
        "name": "보또보"
      }
   ]
}
```
## 문제집 삭제
### Request
`DELETE /api/workbooks/{id}` 

### Response

## 퀴즈 생성 
### Request
`POST /api/quizzes` 
```json
{
  "workbookIds": [
    1,
    2,
    3
  ]
}
```
### Response
```json
[
    {
      "id": 1,
      "question": "Spring의 IoC에 대해 설명해주세요",
      "answer": "답변은~",
      "encounterCount": 1
      "workbookName": "Java"
    },
    ...
]
```

## 비회원 퀴즈 생성
### Request
`GET /api/quizzes/guest`
### Response
```
[
    {
        "id": null,
        "question": "HTTP Method의 종류에 대해 설명해주세요.",
        "answer": "GET, POST, UPDATE, DELETE, PUT",
        "workbookName": "비회원 문제집",
        "encounterCount": 0
    },
]
```


## 특정 문제집의 모든 카드 모아보기  
### Request
`GET /api/workbooks/{id}/cards`
### Response
```json
{
  "workbookId": 1,
  "workbookName": "문제집명",
  "cards": [
    {
      "id": 1,
      "question": "Spring의 IoC에 대해 설명해주세요",
      "answer": "답변은 ~",
      "isBookmark": true,
      "encounterCount": 3
    },
    ...
  ]
}
```

## 공유 문제집 검색 기능
### Request
`GET /api/workbooks/public?search=Javascript`
### Response
```json
[
    {
     "id": 1,
     "name": "workbook",
     "cardCount": 1,
     "author": "joanne",
     "tags": [
      {
        "id": 1,
        "name": "javascript"
      },
      {
        "id": 2,
        "name": "자바"
      }
     ]
    }
..
]
```

## 공유 문제집 상세
### Request
`GET /api/workbooks/public/{id}`
### Response
```json
{
     "workbookId":1,
     "workbookName": "workbook",
     "cardCount": 1,
     "tags": [
      {
        "id":1,
        "name": "오즈"
      }
    ],
     "cards": [
      {
      "id": 1,
      "question": "Spring의 IoC에 대해 설명해주세요",
      "answer": "답변은 ~"
      }
    ],
}
```

## 문제집으로 카드 가져가기
### Request
`POST api/workbooks/{workbookId}/cards`
```json
{
  "cardIds": [1, 2, 3]
}
```

## Response
HTTP status: 201 created
Location Header: /api/workbooks/{workbookId}/cards


## 퀴즈 바로풀기
### Request
`GET api/quizzes/{workbookId}`
### Response
```json
[
    {
      "id": 1,
      "question": "Spring의 IoC에 대해 설명해주세요",
      "answer": "답변은~",
      "encounterCount": 1
      "workbookName": "Java"
    },
    ...
]
```

## 카드추가
### Request
`POST /api/cards`
```json
{
  "question": "질문",
  "answer": "답변",
  "workbookId": 1
}
```
### Response
```json
{
  "id": 1,
  "question": "질문",
  "answer": "답변",
  "workbookId": 1,
  "bookmark": false,
  "nextQuiz": false
}
```

## 카드수정
### Request
`PUT api/cards/{id}`
```json
{
  "question": "바뀐 질문",
  "answer": "바뀐 답변",
  "workbookId": 1,
  "encounterCount": 1,
  "bookmark": true,
  "nextQuiz": true
}
```
### Response
```json
{
  "id": 1,
  "question": "바뀐 질문",
  "answer": "바뀐 답변",
  "workbookId": 1,
  "encounterCount": 1,
  "bookmark": true,
  "nextQuiz": true
}
```

## '또 보기' 카드 등록
### Request
`PUT api/cards/next-quiz`
```json
{
  "cardIds": [ 1, 2, 3]
}
```

## 어드민 - 문제집 추가
### Request
`POST /api/admin/workbooks`
### Response
```json
{
  "id": 1,
  "name": "문제집 이름"
}
```

## 어드민 - 카드추가
### Request
`POST /api/admin/cards`
### Response
```json
{
  "id": 1,
  "question": "질문",
  "workbookId": 1
}
```
## 어드민 - 답변 추가
### Request
`POST /admin/answers`
### Response
```json
{
  "id": 1,
  "content": "답변~",
  "cardId": 1
}
```

## 예외
```json
{
    "message": "예외 메시지"
}
```