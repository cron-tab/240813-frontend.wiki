# 스코프 체인 (Scope Chain)

## 개요
스코프 체인은 자바스크립트에서 변수와 함수의 접근 범위를 결정하는 메커니즘입니다. 현재 스코프에서 변수를 찾을 수 없을 때 상위 스코프로 탐색하는 과정을 통해 변수의 접근 가능 여부를 결정합니다. 이 개념은 **렉시컬 스코프 (Lexical Scoping)** 에 기반하여 동작합니다.

## 렉시컬 스코프 (Lexical Scoping)
렉시컬 스코프란 변수의 유효 범위가 코드 작성 시점에 정의된다는 의미입니다. 즉, 함수가 작성된 위치에 따라 어떤 변수에 접근할 수 있을지 결정됩니다. 함수는 자신이 정의된 스코프에 접근할 수 있으며, 이를 바탕으로 스코프 체인이 형성됩니다.

## 스코프 체인의 작동 방식
스코프 체인은 현재 렉시컬 환경의 **Outer Environment Reference (외부 환경 참조)**를 통해 상위 스코프를 탐색합니다. 변수를 찾기 위해 현재 실행 중인 컨텍스트에서 변수를 찾고, 없으면 상위 스코프로 계속 올라갑니다. 최종적으로 전역 스코프까지 도달했는데도 변수를 찾지 못하면 **`ReferenceError`**가 발생합니다.

### 예제
```javascript
let a = 10;

function outer() {
  let b = 20;

  function inner() {
    let c = 30;
    console.log(a + b + c);
  }

  inner();
}

outer();
```
```mermaid
graph TD
    A[Global Scope 전역 스코프]
    A --> B[Function Scope: outer 함수 스코프]
    B --> C[Function Scope: inner 함수 스코프]
    
    A --> a_var[변수 a (전역 변수)]
    B --> b_var[변수 b (outer 함수)]
    C --> c_var[변수 c (inner 함수)]
    C --> B
    B --> A
```
