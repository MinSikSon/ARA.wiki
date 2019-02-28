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


* ### 누구든지 하는 리액트 4편: props 와 state (https://velopert.com/3629)
1. 새 컴포넌트 만들기
1. defaultProps
1. 함수형 컴포넌트 : 함수형 컴포넌트와 클래스형 컴포넌트의 주요 차이점은, 우리가 조만간 배우게 될 state 와 LifeCycle 이 빠져있다는 점입니다. 그래서, 컴포넌트 초기 마운트가 아주 미세하게 빠르고, 메모리 자원을 덜 사용합니다. 미세한 차이이니, 컴포넌트를 무수히 많이 렌더링 하게 되는게 아니라면 성능적으로 큰 차이는 없습니다
1. state : 동적인 데이터를 다룰 땐 어떻게 할까요? 바로 state 를 사용합니다.
1. 메소드 작성
1. setState : state 에 있는 값을 바꾸기 위해서는, this.setState 를 무조건 거쳐야합니다. 리액트에서는, 이 함수가 호출되면 컴포넌트가 리렌더링 되도록 설계되어있습니다.
1. 비구조화 할당(또는, 구조 분해 할당)
1. 이벤트 설정
리액트에서 이벤트 함수를 설정할때 html 과 다음과 같은 사항이 다릅니다.
camelCase, 이벤트에 전달해주는 값은 함수 여야 한다

* ### 누구든지 하는 리액트 5편: LifeCycle API
(https://velopert.com/3631)
1. 컴포넌트 초기 생성 : constructor, componentWillMount, componentDidMount
1. 컴포넌트 업데이트 : componentWillReceiveProps, getDerivedStateFromProps, shouldComponentUpdate, componentWillUpdate, getSnapshotBeforeUpdate, componentDidUpdate
1. 컴포넌트 제거 : componentWillUnmount
1. 컴포넌트에 에러 발생 : componentDidCatch
1. 렌더링 부분에서 오류 발생하는 이유들 : 존재하지 않는 함수 호출, 객체나 배열 존재하지 않음

* ### 누구든지 하는 리액트 6편: input 상태 관리하기
(https://velopert.com/3634)
1. 프로젝트 생성하기
1. 첫번째 컴포넌트, PhoneForm 만들기 : input 다루기, 부모 컴포넌트에게 정보 전달하기

* ### 누구든지 하는 리액트 7편: 배열 다루기 (1) 생성과 렌더링
(https://velopert.com/3636)
1. 데이터 추가
1. 데이터 렌더링

