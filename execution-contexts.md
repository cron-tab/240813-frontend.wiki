# 실행 컨텍스트의 주요 구성 요소 (Components of Execution Context)

## 개요
실행 컨텍스트는 자바스크립트 코드가 실행되는 환경으로, 실행되는 동안 여러 요소와 단계로 코드의 실행을 관리합니다. 각 실행 컨텍스트는 여러 구성 요소로 이루어져 있습니다. 

## 실행 컨텍스트 구성 요소
- **Variable Environment (변수 환경)**
  - 변수와 함수 선언이 저장되는 공간입니다.
  - `var`로 선언된 변수와 함수 선언이 저장됩니다.
  
- **Lexical Environment (렉시컬 환경)**
  - **Environment Record (환경 레코드)**
    - 현재 컨텍스트 내의 변수, 함수 등의 정보가 저장되는 공간입니다.
  - **Outer Environment Reference (외부 환경 참조)**
    - 외부 렉시컬 환경을 참조하는 포인터로, 현재 컨텍스트에서 상위 스코프를 찾기 위해 사용됩니다.

- **This Binding (This 바인딩)**
  - 실행 컨텍스트 내에서 `this`가 가리키는 값을 저장합니다.
  - 함수 호출 방식에 따라 `this` 값이 달라집니다.

## 구성 요소 간의 관계
```mermaid
graph TD
    A[Execution Context 실행 컨텍스트]
    A --> B[Variable Environment 변수 환경]
    A --> C[Lexical Environment 렉시컬 환경]
    A --> D[This Binding This 바인딩]
    
    C --> E[Environment Record 환경 레코드]
    C --> F[Outer Environment Reference 외부 환경 참조]