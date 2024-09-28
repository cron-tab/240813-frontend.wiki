

Execution Contexts(실행 컨텍스트) 구성요소

1. Variable Environment (변수 환경)
- 실행 컨텍스트 내에서 정의된 변수 정보 보관


2. Lexical Environment (렉시컬 환경)
- 실행 컨텍스트 내에서 변수와 함수의 유효 범위를 정의
- let, const 선언 변수는 블록 스코프에 적용
- Lexical Environment 의 구성요소
-- Envrionment Record: 변수, 함수 식별자에 대한 정보를 보관하는 객체
-- Outer Environment Reerences: 외부 렉시컬 환경에 대한 참조로 현재 컨텍스트에서 외부 스코프를 찾을 때 사용


3. This Binding
- 현재 실행 컨텍스트에서 this 값을 정의



활성 객체



전역 컨텍스트









## References
- https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide/In_depth#javascript_execution_contexts