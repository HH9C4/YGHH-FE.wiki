## ✨ 전역상태관리 라이브러리 변경

* 목적 : 불필요한 전역 state 사용이 너무 많고, redux-toolkit thunk 사용으로 인한  보일러 플레이트가 너무 많아 개선하고자 함
* 선택지 : 
1. 전체 Local State로 변경
2. React-query로 서버 State 관리
3. Local State 기반으로 관리하되,  일부 전역 상태가 필요한 경우 Recoil 활용

* 의사결정 : 전역 상태를 지양하고, Local State로 리팩토링을 한 뒤, <br>컴포넌트 구조에 따라 전역관리가 필요한 몇가지 state를 useState와 비슷하게 사용이 가능한 <br>Recoil의 Atom 단위로 관리하도록 개선