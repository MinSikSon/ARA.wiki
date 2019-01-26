# [React.js 환경설정]
* ### https://pro-self-studier.tistory.com/19

# [React.js 유료 영상 강좌]
* ### 링크 (https://www.inflearn.com/course/react-velopert/)

# [React.js 글 강좌] 
* ### 참고 (https://velopert.com/3613)
>누구든지 하는 리액트 정리글입니다.
* ### 누구든지 하는 리액트 1편: 리액트는 무엇인가 (https://velopert.com/3612)

> React 는 프론트엔드 라이브러리 / 프레임워크
1. 웹 개발을 하게 될 때, 귀찮은 DOM 관리와 상태값 업데이트 관리를 최소화하고, 오직 기능 개발, 그리고 사용자 인터페이스를 구현하는 것에 집중 할 수 있도록 하기위해서 정말 여러 라이브러리들 혹은 프레임워크들이 만들어졌습니다.
대표적으로 Angular, Ember, Backbone, Vue, React 등이 있죠.
1. 프레임워크들은 데이터단을 담당하는 모델(Model), 사용자의 화면에서 보여지게 되는 뷰(View), 그리고 사용자가 발생시키는 이벤트를 처리해주는 컨트롤러 (Controller) 로 이뤄진 MVC 패턴, 그리고 MVC 에서부터 파생된 MVVM(View Model), MVW(Whatever) 등의 패턴들로 이뤄져있죠.
1. 여기서 공통점은 바로 모델입니다. 
1. 방금 언급했던 프레임워크들의 모델은, 대부분, 양방향 바인딩을 통하여 모델에 있는 값이 변하면, 뷰에서도 이를 변화시켜줍니다. 
1. 여기서 핵심적인 부분은 변화시켜준다는 부분입니다. 일단 첫 화면을 보여주고, 변화에 따라 필요한곳을 바꿔주는거죠.
1. **”변화(Mutation)”**라는것은 상당히 복잡한 작업입니다. 특정 이벤트가 발생했을때, 모델에 변화를 일으키고, 변화를 일으킴에 따라 어떤 DOM 을 가져와서 어떠한 방식으로 뷰를 업데이트 해줄 지 로직을 정해줘야 하는데요, 페이스북에서는 리액트를 만들기전에 이러한 발상을 했습니다:

> 그냥 Mutation 을 하지 말자. 그 대신에, 데이터가 바뀌면 그냥 뷰를 날려버리고 새로 만들어버리면 어떨까?
1. 그렇게 하면 진짜 간단하겠죠? 
1. 그런데 브라우저가 무슨 게임 엔진도 아니고, DOM 기반으로 작동하는 이 페이지는 그때 그때 새로 뷰를 만들어버리라고 하면 성능적으로 엄청난 문제가 있을 것입니다.
1. 그래서 사용하는게 바로, Virtual DOM 입니다.

> React and the Virtual DOM (https://www.youtube.com/watch?v=muc2ZF0QIO4)

> 리액트를 특별하게 만드는 점은?
1. 엄청난 생태계
1. 사용하는곳이 많다 (https://github.com/facebook/react/wiki/Sites-Using-React)
1. 한번 사용해보면, 좋아하게 된다!

* ### 누구든지 하는 리액트 2편: 리액트 프로젝트 시작하기 (https://velopert.com/3621)
1. 2 번째 편에서는 환경 설정에 관한 설명을 한다.
1. node.js 설치 시, $ nvm install --lts 했는데 반응 없을 때 참고 (https://gist.github.com/falsy/8aa42ae311a9adb50e2ca7d8702c9af1)
1. OS X CLI 에서 $ yarn start 하고 나서 멈출 때.. control + c 해주면 된다....

* ### 누구든지 하는 리액트 3편: JSX (https://velopert.com/3626)
> JSX 는 html 이 아니라 javascript
1. HTML 과 비슷한 문법으로 작성을 하면 이를 React.createElement 를 사용하는 자바스크립트 형태로 변환시켜줍니다.
> 예제에서 사용하는 html tag (참고: https://opentutorials.org/course/1058)
1. \<div\> : 태그자체는 특별한 의미가 없으며 문서의 영역을 지정하는데 사용합니다.
1. \<input\>
> JSX 에서 꼭 지켜야 하는 규칙
1. 꼭 닫혀야 하는 태그
1. 감싸져 있는 엘리먼트 : 두 개 이상의 엘리먼트는 무조건 하나의 엘리먼트로 감싸져있어야 합니다. 
1. JSX 안에 자바스크립트 값 사용하기 : 값을 선언 후 바꿔야 할 땐 let, 그리고 바꾸지 않을 땐 const 를 사용하시면 됩니다.
1. 조건부 렌더링 : JSX 내부에서 조건부 렌더링을 할 때는 보통 삼항 연산자를 사용하거나, AND 연산자를 사용합니다. 반면에 if 문을 사용 할 수는 없어요 (사용하려면 IIFE(즉시 실행 함수 표현) 을 사용해아합니다.) 삼항연산자는 true 일 때와 false 일 때 다른것들을 보여주고 싶을 떄 사용하는 반면, AND 연산자의 경우 단순히 우리의 조건이 true 일 때만 보여주고 false 경우 아무것도 보여주고 싶지 않을 때 사용합니다.
1. style 과 className
1. 주석
