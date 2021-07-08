## 카테고리 보기
### Request
`GET /categories`  
### Response
```json
[
    {
      "id": 1,
      "name": "Java",
      "description": "스프링의 기초가 되는 언어",
      "cardCount": 20,
      "logoUrl": "botobo.io"
    },
    {
      "id": 2,
      "name": "Javascript",
      "description": "프론트엔드의 기초가 되는 언어",
      "cardCount": 15,
      "logoUrl": "botobo.io"
    },
    {
      "id": 3,
      "name": "React",
      "description": "프론트엔드의 요즘 기술",
      "cardCount": 8,
      "logoUrl": "botobo.io"
    }
]
```
## 퀴즈 생성 
### Request
`POST /quizzes` 
```json
{
  "categoryIds": [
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
      "categoryName": "Java"
    },
    ...
]
```
## 특정 카테고리의 모든 카드 모아보기  
### Request
`GET /categories/{id}/cards`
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

## 어드민
### Request
`POST /admin/categories`
### Response
```
{
    "category": {
        
}
```



## 예외
```json
{
    "message": "예외 메시지"
}
```