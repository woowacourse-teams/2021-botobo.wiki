## 문제집 보기
### Request
`GET /workbooks`  
### Response
```json
[
    {
      "id": 1,
      "name": "Java",
      "cardCount": 20,
    },
    {
      "id": 2,
      "name": "Javascript",
      "cardCount": 15,
    },
    {
      "id": 3,
      "name": "React",
      "cardCount": 8,
    }
]
```
## 퀴즈 생성 
### Request
`POST /quizzes` 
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
퀴즈 생성과 동일


## 특정 문제집의 모든 카드 모아보기  
### Request
`GET /workbooks/{id}/cards`
### Response
```json
{
  "workbookName": "문제집명",
  "cards": [
    {
      "id": 1,
      "question": "Spring의 IoC에 대해 설명해주세요",
      "answer": "답변은 ~",
      "isBookmark": True
    },
    ...
  ]
}
```

## 공유 문제집 검색 기능
### Request
`GET /api/workbook/public?search=Javascript`
### Response
```json
[
    {
     "id": 1,
     "name": "workbook",
     "cardCount": 1,
     "author": "joanne"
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
     "id":1,
     "workbookName": "workkbook",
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

## 어드민 - 문제집 추가
### Request
`POST /admin/workbooks`
### Response
```json
{
  "id": 1,
  "name": "문제집 이름"
}
```

## 어드민 - 카드추가
### Request
`POST /admin/cards`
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

---

## 이전 API 명세서
## 특정 문제집의 모든 카드 모아보기  
### Request
`GET /workbooks/{id}/cards`
### Response
```json
{
  "cards": [
    {
      "id": 3,
      "question": "Spring의 IoC에 대해 설명해주세요",
      "answers": [
        {
          "id": 1,
          "content": "답변은~"
        },
        {
          "id": 2,
          "content": "답변은~"
        },
        {
          "id": 3,
          "content": "답변은~"
        },
        {
          "id": 4,
          "content": "답변은~"
        }
      ]
    },
    ...
  ]
}
```