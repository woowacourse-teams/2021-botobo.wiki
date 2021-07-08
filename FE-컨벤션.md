# 디토 & 카일

## 페어 컨벤션
- 페어 턴 전환: 커밋 단위(하나의 커밋이 너무 길어질 경우 넘기기)
- 시간: 오후 10시 넘어서도 OK
- 휴식: 필요할 때마다 정하기

## 코드 컨벤션
- 패키지 매니저: yarn
- prettier
  - printWidth: 80
  - singleQuote: true
  - arrowParens: 'always'
- 컴포넌트: 함수형
- props: 인자 구조 분해 할당으로 사용하기 `export const MyComponent = ({ myProp1, myProp2, myProp3 }) => {}`
- 인자: 항상 객체로 전달
- 핸들러: on-* prefix
- 함수표현식 사용

