### *React의 animation
애니메이션에 포함할 모든 컴포넌트를 래핑하여 컴포넌트 수명주기와 연관된 특정한 시점에 CSS 애니메이션과 트랜지션을 트리거하는 간단한 요소.

* ReactCSSTransitionGroup
            ㄴ  react-addons-css-transition-group
    * transitionName - 실제 애니메이션 정의를 포함하는 CSS 클래스 이름
    * transitionEnterTimeout - 시작시간
    * transitionLeaveTimeout - 밀리초 단위 지속 시간
    * transitionAppear - 초기 마운팅 할 때 적용되는 초기 트랜지션 단계 추가 여부{false}
    * transitionAppearTimeout

참조))
* https://facebook.github.io/react/docs/animation.html
* https://velopert.com/2597

### *React의 Drag and Drop

Dom 조작 x / 단방향 데이터 흐름 수용, 시작점과 드롭대상 논리를 순수 데이터 저장 
내부적으로 이용가능한 API에 플로그인 방식으로 연결하고 문제가 될 수 있는 호환되지 않는 부분이나 특이성을 관리하고 구현 세부사항을 숨긴다.

* 고차 (higher-order) Component
         ㄴ 컴포넌트를 매개변수로 받고 기능을 추가한 향상된 버젼의 컴포넌트를 반환하는 스크립트함수
         ㄴ type : 컴포넌트의 이름 / spec - 반응하는 방법 지정( 상호작용이 수행될 때 호출될 함수)  / 콜렉팅 함수  
    * DragSource - “드래그 원본” 요소로 만드는 기능을 추가한 향상된 버젼의 컴포넌트 반환
    * DropTarget - 드래그 대상으로 작동 할 수 있는 향상된 버젼의 컴포넌트 반환
    * DragDropContext - DnD 상호작용이 수행되는 부모 컴포넌트를 래핑하고 내부적으로 공유되는 DnD 상태 설정

* 데코레이터

ES7을 사용할 계획이 없더라도 _.flow와 같은 funtional composition을 사용하여 ES5 또는 ES6에서 여러 DragSource 및 DropTarget 선언을 결합 할 수 있기 때문에 부분 응용 프로그램이 여전히 유용 할 수 있습니다. ES7에서는 데코레이터를 쌓아서 동일한 효과를 얻을 수 있습니다.

참조))
* https://facebook.github.io/react/docs/higher-order-components.html
* https://react-dnd.github.io/react-dnd/docs-overview.html

#칸반 앱 애니메이션과 드래그 앤드 드롭 지원
1.카드 토글 애니메이션
* Card 컴포넌트에 ReactCSSTransitionGroup을  import cardDetails를 래퍼로 감싼다.

2.카드 드래그
*  카드 정렬을 위해 react-dnd@2.x.x react-dnd-html5-backedn@1.x.x  설치
* kanbanAppContailner 컴포넌트에 추가
    * 카드 상태(카드가 속한 리스트)를 update <updateCardStatus>
    * 카드 위치를 update <updateCardPosition>
    * 새로운 메서드에 대한 참조 <cardCallbacks> 
* cardCallbacks 속성을 받고 List로 전달하는 kanbanBoard 에 cardCallbacks함수 추가
* cardCallbacks 속성을 받고 Card로 전달하는 List 에 cardCallbacks함수 추가

3.다른 리스트 사이로 드래그
* DragSoruce 설정 -> Card component spec에 beginDrag 설정
* DropTarget 설정 -> List component
            ㄴ 사용자가 리스트 위로 드래그하는 동안 List 사양의 hover 메서드로 Card의 콜백을 호출 즉시 상태 업데이트하며 빠른 피드백 제공
* Context -> kanbanBoard
            ㄴ Card와 List의 공통부모 역할
            ㄴ export default DragDropContext(HTML5Backend)(kanbanBoard);
* 사용자가 한 요소 위로 드래그 할 때 hover 핸들러로 어떤 요소로 드래그하는지 감지하고 위치 변경 가능

4.카드정렬
* Card component 
    * DropTarget 설정 <CollectDrop>함수 / <cardDropSpec -  hover 함수>  추가
    * updatePosition - connectDropTarget 콜백을 호출 해 두 카드의 위치를 서로 바꾼다
    * DropTarget 고차 컴포넌트를 이용해 적절하게 Card를 DropTarget으로 보낸다
    * 카드를 다른 카드 위로 드래그 - updatePosition 호출
    * 다른 리스트 위로 드래그  - updateStatus 호출

5.콜백에 스로틀 적용
* 스로틀 함수 ? 콜백 호출로 인한 성능저하를 막기 위해 함수 호출 횟수제한 
            ㄴ 적용하려는 원래 function과 대기 시간 wait의 두 매개 변수를 받고 반복적 호출되면
                wait 밀리초당 최대 한 번만 원래 함수를 호출하는 스로틀 적용 버전의 함수 반환 / 
                호출 인수가 변경되면 즉시 원래 함수 호출
    * KanbanBoardContiner에 updateCardPosition / updateCardStatus 에 적용
    * render에  cardcallbacks에서 kaban component로 전달

6.새로운 카드 위치와 상태 저장
* 사용자가 드래그를 시작할 때 원래 카드 iD와 상태를 등록한 다음, 사용자가 드래그를 끝내면 서버를 호출, 
            작업이 실패하면 저장해둔 원래 카드 상태로 되돌리는것 
* KanbanContainer
    * persistCardDrag - 카드의 새로운 상태와 위치로 칸반 api 호출 

Tips))
* https://github.com/facebook/react/wiki/Sites-Using-React
