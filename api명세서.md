## 카테고리 보기
`GET /categories`  
### Request
  
### Response
```json
{
  "categories": [
    {
      "id": 1,
      "name": "Java",
      "description": "스프링의 기초가 되는 언어",
      "logoUrl": "botobo.io"
    },
    {
      "id": 2,
      "name": "Javascript",
      "description": "프론트엔드의 기초가 되는 언어",
      "logoUrl": "botobo.io"
    },
    {
      "id": 3,
      "name": "React",
      "description": "프론트엔드의 요즘 기술",
      "logoUrl": "botobo.io"
    }
  ]
}
```
---
## 퀴즈 생성
`POST /quizzes`  
### Request
```json
{
  "categories": [
    1,
    2,
    3
  ]
}
```
### Response
```json
{
  "cards": [
    {
      "id": 1,
      "question": "Spring의 IoC에 대해 설명해주세요",
      "answer": {
        "id": 1,
        "content": "답변은~"
      },
      "category": {
        "id": 1,
        "name": "JAVA",
        "logoUrl": "botobo.io",
        "description": "~~~"
      }
    },
    ...
  ]
}
```
---
## 특정 카테고리의 모든 카드 모아보기
`GET /categories/{id}/cards`  
### Request
  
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