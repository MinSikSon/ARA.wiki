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

* ### 누구든지 하는 리액트 3편: JSX (https://velopert.com/3626)
1. JSX ??



