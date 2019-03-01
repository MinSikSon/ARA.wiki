> React 학습 글입니다. (참조 : https://velopert.com/3612)

### react 매뉴얼에 적힌 글
* We built React to solve one problem: building large applications with data that changes over time.
> 번역: 우리는 지속해서 데이터가 변화하는 대규모 애플리케이션을 구축하기 위해 React를 만들었습니다

### 페북이 리액트 만들게 된 이유?
* 기존 프론트엔드 프레임워크들은.. -> **MVC 패턴**
* MVC 패턴은, 양방향 바인딩을 통해 모델에 있는 값이 변하면 -> 뷰에서도 이를 변화시켜준다.
> 양방향 바인딩 : https://velopert.com/3136
* 변화시켜준다는 것이 **상당히 복잡**한 작업이다.
* 변화(Mutation) : 특정 이벤트 발생 -> 모델에 변화 일으킴 -> 변화를 일으킴에 따라 어떤 DOM을 가져와서 어떠한 방식으로 뷰를 업데이트 해줄 지 로직을 정해야 함
* 이 때 페북의 발상은..
> 그냥 Mutation 을 하지 말자. 그 대신에, 데이터가 바뀌면 그냥 뷰를 날려버리고 새로 만들어버리면 어떨까?

* 뷰 날리고 새로 만들면 진짜 간단해 지겠지만 -> DOM 기반 페이지는 그때 그때 새로 뷰를 만들어버리라고 하면 성능적으로 엄청난 문제가 생길 수 있다 -> 그래서 사용하는게 바로 Virtual DOM

### Virtual DOM
* 변화가 일어나면 (실제로 브라우저의 DOM에 새로운걸 넣는게 아니라) -> javascript로 이뤄진 Virtual DOM에 한번 렌더링을 하고 -> 기존의 DOM과 비교 -> 정말 변화가 필요한 곳만 업데이트
* Virtual DOM을 사용함으로서, 데이터가 바뀌었을 때 더 이상 어떻게 업데이트를 할지 고려하는게 아니라..!
* 그냥 일단 바뀐 데이터로 새로운 뷰를 그려놓고 기존 뷰랑 비교를 한 다음에 바뀐 부분만 찾아서 바꿔준다.
> 참고할만한 : https://www.youtube.com/watch?v=muc2ZF0QIO4
* Virtual DOM은 DOM 변화를 최소화 시켜주는 역할을 한다.
> 참고할만한2 : https://velopert.com/3236
