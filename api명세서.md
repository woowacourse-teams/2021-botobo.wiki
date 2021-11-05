* 개발단계에 반영된 API 명세서는 [여기](https://api.dev.botobo.kr)에서 확인하실 수 있습니다.
* 상용단계에 반영된 API 명세서는 [여기](https://api.botobo.kr)에서 확인하실 수 있습니다.

## 로그인
### POST /login/{socialType}
### Path Parameter
|name|Description|
|:------:|:-----------:|
|socialType|소셜 로그인 종류 (github, google)|

#### Request
```json
{
  "code" : "githubCode"
}
```
#### Response
```json
Cookie: BTOKEN_REFRESH=botobo.new.refresh.token

{
  "accessToken" : "botobo.access.token"
}
```

## access token과 refresh token 재발급
### GET /token
#### Request
```json
Cookie: BTOKEN_REFRESH=botobo.valid.refresh.token
```
#### Response
```json
Cookie: BTOKEN_REFRESH=botobo.new.refresh.token

{
  "accessToken" : "botobo.access.token"
}
```

## 로그아웃
### GET /logout
#### Request
```json
Cookie: BTOKEN_REFRESH=botobo.valid.refresh.token
```
#### Response
```
no-content
```

## 유저명 중복 조회
### POST /users/name-check
#### Request
```json
{
  "userName":"중복확인할_이름"
}
```
#### Response
* 성공 - 200 OK
* 실패 - 409 Conflict

## 내 정보 조회
### GET /users/me
#### Request
none
#### Response
```json
{
   "id": 1,
   "userName": "joanne",
   "profileUrl": "~~",
   "bio": ""
}
```

## 프로필 사진 수정
### POST /users/profile
#### Request
#### Request
```json
Content-Type: multipart/form-data
KEY: profile
VALUE: 새로운사진.png
```

요청 예시 이미지
![image](https://user-images.githubusercontent.com/48412963/128155944-7364d79b-d502-4397-b5bd-f0487ea5bf3d.png)


#### Response
```json
"profileUrl": "https://xxxxx.cloudfront.net/file"
```

## 프로필 수정 api 
### PUT /users/me/{id}
#### Request
```json
"userName": "수정된조앤",
"profileUrl": "여기서는 수정 불가",
"bio": "수정된 바이오"
```

#### Response
```json
"id": 1,
"userName": "수정된조앤",
"profileUrl": "여기서는 수정 불가",
"bio": "수정된 바이오"
```

## 문제집 추가
### POST /workbooks
#### Request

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
#### Response
```json
{
  "id" : 1,
  "name" : "Java 문제집",
  "opened" : true,
  "cardCount" : 0,
  "heartCount" : 0,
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

## 다양한 문제집 보러가기
### GET /workbooks/public
### Request
none
### Response
최대 100개의 응답
```json
[
    {
     "id": 1,
     "name": "workbook",
     "author": "joanne",
     "cardCount": 1
    },
..
]
```

## 로그인한 유저의 문제집 보기
### GET /workbooks
#### Request 
none
#### Response
```json
[
    {
      "id": 1,
      "name": "Java",
      "cardCount": 20,
      "heartCount" : 0,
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
### PUT /workbooks/{id}
#### Request
 
```json
{
  "name" : "Java 문제집 수정",
  "opened" : false,
  "cardCount" : 0,
  "heartCount" : 0,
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
#### Response
```json
{
  "id" : 1,
  "name" : "Java 문제집 수정",
  "opened" : false,
  "cardCount" : 0,
  "heartCount" : 0,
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
### DELETE /workbooks/{id}
#### Request
none

#### Response

## 퀴즈 생성 
### POST /quizzes
#### Request

```json
{
  "workbookIds": [
    1,
    2,
    3
  ],
  "count": 10
}
```
#### Response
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
### GET /quizzes/guest
#### Request
none
#### Response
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
### GET /workbooks/{id}/cards 
#### Request
none
#### Response
```json
{
  "workbookId": 1,
  "workbookName": "문제집명",
  "workbookOpened": True,
  "cards": [
    {
      "id": 1,
      "question": "Spring의 IoC에 대해 설명해주세요",
      "answer": "답변은 ~",
      "isBookmark": true,
      "encounterCount": 3,
      "bookmark" : true,
      "nextQuiz" : false
    },
    ...
  ]
}
```

## 공유 문제집 상세
### GET /workbooks/public/{id}
#### Request
none
#### Response
```json
{
     "workbookId":1,
     "workbookName": "workbook",
     "cardCount": 1,
     "heartCount" : 0,
     "heart" : true,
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
### POST api/workbooks/{workbookId}/cards
#### Request

```json
{
  "cardIds": [1, 2, 3]
}
```

#### Response
HTTP status: 201 created
Location Header: /workbooks/{workbookId}/cards


## 퀴즈 바로풀기
### GET api/quizzes/{workbookId}
#### Request
none
#### Response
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
### POST /cards
#### Request

```json
{
  "question": "질문",
  "answer": "답변",
  "workbookId": 1
}
```
#### Response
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
### PUT api/cards/{id}
#### Request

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
#### Response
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
## 문제집 검색 
## 문제집명만 검색
### GET api/search/workbooks?keyword=JAVA
### GET api/search/workbooks?keyword=자바 도커

자바 도커 
자바
도커

## 문제집명 JAVA와 태그 필터링
### GET api/search/workbooks?keyword=JAVA&tags=1
### GET api/search/workbooks?keyword=JAVA&tags=1,2,3

## 문제집명 JAVA와 태그와 작성자 필터링
### GET api/search/workbooks?keyword=JAVA&tags=1&users=1

## 문제집 검색 및 정렬
### GET api/search/workbooks?keyword=JAVA&tags=1&users=1&criteria=date&start=0&size=10

### URI Parameters
|name|Value|Required|Default|Description|
|:------:|:--------:|:----:|:----:|:-----------:|
|criteria|date, name, count, heart|false|date|정렬 기준|
|keyword|-|true|-|검색어|
|tags|tag id|false|-|태그 필터|
|users|user id|false|-|유저 필터|
|start|-|false|0|페이징 시작 인덱스|
|size|-|false|20|가져올 수|

### Response
```json
[
    {
     "id": 1,
     "name": "workbook",
     "cardCount": 1,
     "heartCount": 10,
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


### sample
```json
{
"search": [
    {
     "id": 1,
     "name": "workbook",
     "cardCount": 1,
     "heartCount": 10,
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
],
"tags": [
  {
    "id": 1,
    "name": "java"
  },
  {
    "id": 2,
    "name": "javascript"
  }
],
"users": [
  {
    "id": 1,
    "name": "ggyool"
  },
  {
    "id": 2,
    "name": "ggyoolog"
  }
]
}
```
## 검색어에 해당하는 문제집의 태그 가져오는 api (필터)
### GET api/tags?workbook=검색어
#### Response
```json
```json
[
  {
    "id": 1,
    "name": "java"
  },
  {
    "id": 2,
    "name": "javascript"
  }
]
```


## 검색어에 해당하는 문제집의 작성자 가져오는 api (필터)
### GET api/users?workbook=검색어
#### Response
```json
[
  {
    "id": 1,
    "name": "ggyool"
  },
  {
    "id": 2,
    "name": "ggyoolog"
  }
]
```



## 검색어 추천용 태그 검색 api (자동완성)
### GET api/search/tags?keyword=java
#### Response
```json
[
  {
    "id": 1,
    "name": "java"
  },
  {
    "id": 2,
    "name": "javascript"
  }
]
```

## '또 보기' 카드 등록
### PUT api/cards/next-quiz
#### Request

```json
{
  "cardIds": [ 1, 2, 3]
}
```

## 문제집 하트 토글
### PUT api/workbooks/{id}/hearts
#### Request
없음
#### Response
```json
{
  "heart": true
}
```

## 문제집 순위 가져오기
### GET /ranks/workbooks
#### Request
none
#### Response
```json
[
    {
        "id": 50,
        "name": "좋아요 가장 많은 문제집",
        "cardCount": 39,
        "heartCount": 50,
        "author": "joanne",
        "tags": [
            {
                "id": 12,
                "name": "java"
            }
        ]
    },
    {
        "id": 13,
        "name": "두 번째로 좋아요 많은 문제집",
        "cardCount": 39,
        "heartCount": 30,
        "author": "oz",
        "tags": [
            {
                "id": 13,
                "name": "javascript"
            }
        ]
    },
    {
        "id": 14,
        "name": "두 번째로 좋아요 많은 문제집인데 2등보다 늦게 만들어짐",
        "cardCount": 39,
        "heartCount": 30,
        "author": "middlebear",
        "tags": [
            {
                "id": 14,
                "name": "spring"
            }
        ]
    }
]
```

## 검색어 순위 가져오기
### GET /ranks/search
#### Response
```json
[ 
  {
    "keyword" : "java",
    "rank" : 1,
    "change" : 1
  }, 
  {
    "keyword" : "react",
    "rank" : 2,
    "change" : -1
  }, 
  {
    "keyword" : "spring",
    "rank" : 3,
    "change" : null
  }
]
```