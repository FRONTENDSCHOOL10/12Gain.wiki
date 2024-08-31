- ***공통***
    - 폴더 명은 카멜 케이스를 기본으로, 컴포넌트 폴더일 경우에만 파스칼 케이스로 사용
        - ex) 카멜 케이스: camelCase / 파스칼 케이스: PascalCase
    - 절대 경로 (@) 사용
    - ESLint, Prettier 사용


- ***HTML & CSS***
    - HTML class 속성 : BEM 방식 (block__element--요소 상태)
    - CSS 중첩은 3단계까지만
    - CSS 크기 단위 : rem
    - CSS 속성 순서
        1. display (관련속성:visibility)
        2. position (관련속성:top,right,bottom,left,z-index)
        3. width & height
        4. margin & padding
        5. border
        6. background
        7. font
        8. animation
        9. 기타


- ***JS***
    - 모듈 내보내고 가져오기(하단 export default 로 통일)
    - 변수 및 함수는 카멜케이스를 사용
    - 이벤트 핸들러 : handle + 함수명
    - Boolean을 반환하는 함수 : is + 조건