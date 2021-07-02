## Backend Conding Convention
### 진행 방법
0. 어떤 리소스들을 주고받을지에 대해 설계
1. 키워드 맞추기
2. 프론트엔드와 API URI 요청 & 응답 설계
3. 브랜치 전략 맞추기
4. 처음 전반적인 BE(도메인, DB 등)설계는 다같이 회의를 잡아서 한다.
5. 요구사항 목록 작성 후 기능 단위로 브랜치 분리해서 Pair or 개인으로 개발한다.

--- 

- Code Review  
    브랜치가 상위 브랜치로 머지되기 위해서는 무조건 코드리뷰를 한다.
    리뷰 요청을 할 때에는 본인 제외 모두를 리뷰어로 등록한다. (페어의 경우 상대 페어에게)
    리뷰 요청 후 반영 시에는 코멘트로 반영 내용을 요약해서 태그 후 남긴다.

- TDD  
    TDD는 자율,

- Pair
### 페어에 대한 의견
#### Pk
1. 언제나 Pair로 진행하는 것이 좋다.
2. 페어로 하되, 도메인에 따라 세부적으로 업무는 나눠서 할 수 있다.

#### 중간곰
시작은 Pair로 하는 것이 좋다.

#### 오즈
Pair하는 것 좋다!!

#### 조앤
1. Pair로 하는 것이 좋다.
2. develop <- develop/quiz, develop/member

퀴즈
- 퀴즈를 보여준다. - 01
- 퀴즈를 수정한다. - 02

develop <- develop/quiz <- develop/quiz-01
                         <-develop/quiz-02
                        <-develop/quiz-03

---

### 코드 스타일
1. Code formatting, Settings  
    Intelli Default

2. Final은 어디까지 사용할 것인가?  
    - final이 붙어있는 경우 변수 이름은 소문자
    - final은 필요한 경우(final을 붙인 이유에 대해 설명이 가능할 때)에 사용
    - 필드로 static인 경우에는 대문자

3. DisplayName 내부 메시지 형식  
    - `@DisplayName({행위}-{결과})`
        성공의 경우에는 성공, 실패의 경우에는 이유와 함께 명시  
        ex. `노선 생성 - 성공`,`노선 생성 - 실패, {이유}`

4. Test 메서드
    - 메서드 명에는 언더바 없이, Camel Case로 작성
        ex. `addSection()`, `addSectionWith~()`

---

### Test
- 테스트의 범위
    테스트 - 도메인(단위), 인수테스트, 서비스, dao 테스트

---

### 문서화
- Swagger
- RestDocs

---

### 브랜치 전략


