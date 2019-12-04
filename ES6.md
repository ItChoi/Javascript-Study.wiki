# ES6
- ES6 브라우저 호환성
- ES6 문법 비교

### 1. ES6 브라우저 호환성
- ECMAScript 호환성 체크 사이트 (참조 1)
- ES6 호환 사용
  - 크롬, 사파리, 파이어 폭스 등 에버그린 브라우저(사용자 업데이트 없이 자동 최선 업데이트를 수행하는 모던 브라우저)는 대부분의 ES6을 호환하고 있지만 IE의 경우 
  - babel, traceur, shim, ...등을 이용
    - babel
      - 트랜스 컴파일러 역할
        - 같은 레벨의 다른 언어로 변환
        - 프로그램의 소스 코드를 다른 언어로 변환하는 특수한 유형의 컴파일러.
        - 이전 버전의 프로그래밍 언어로 작성된 프로그램을 처리하여 동일한 언어의 최신 버전으로 변환하는 데 사용할 수도 있습니다.
      - 바벨을 사용하여 IE8까지 ES6 문법을 그대로 사용 가능
      - 언어 설계의 차이로 ES5를 ES6으로 전부 커버는 불가능
      - 실제 배포는 ES5 파일
  
### 2. ES6 문법 비교
- ES6 추가 문법
  - let과 const
    - let은 blcok-level scope
    - let은 중복 선언 불가, 값 변경 가능

    ```javascript
    let a = "123";
    let a = "12345"; // x
    a = "12345"; // o
    ```

### 참조
1. [http://kangax.github.io/compat-table/es6/](http://kangax.github.io/compat-table/es6/ "ECMAScript 브라우저 호환 체크")
2. [https://www.computerhope.com/jargon/t/transcompiler.htm](https://www.computerhope.com/jargon/t/transcompiler.htm "트랜스 컴파일러 설명")