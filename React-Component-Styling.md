작성중 ...
***


### 출처
https://velog.io/@velopert/react-component-styling

# CSS
### CSS 를 작성하게 될 때 가장 중요한점은 중복되는 클래스명 생성하지 않기

### 클래스명이 중복되는것을 방지하기 위해선 꽤 다양한 방식이 있는데, 하나는 **BEM Naming**이고 하나는 **CSS Selector** 의 활용

### CSS Unit (CSS 7가지 단위)
1. https://webclub.tistory.com/356

### vh & vw (viewport height & viewport width)
1. viewport? 뷰포트를 대략 정의하자면,
컴퓨터나 휴대 단말기 등 장치에 Display 요소가 표현되는 영역을 말한다
모바일 웹의 경우 아이폰 사파리 브라우저에서 웹 페이지가 표시되는 영역으로 해석할 수 있다. (https://m.mkexdev.net/34)
1. 반응형 웹디자인 테크닉은 퍼센트 값에 상당히 의존
1. CSS의 너비 값은 가장 가까운 부모 요소에 상대적인 영향을 받습니다.

### 컴포넌트의 최상위 html 요소에는 컴포넌트 이름과 동일한 이름으로 클래스명을 지으시고

### flex
1. 출처 (https://opentutorials.org/course/2418/13526)
2. flex를 사용하기 위해서는 컨테이너 태그에 display:flex 속성을 부여해야 합니다. 
3. 또한 flex-direction을 이용해서 정렬방향을 바꿀 수 있습니다.

### Sass 
1. Sass (Syntactically Awesome Style Sheets: 문법적으로 짱 멋진 스타일시트) 는 CSS pre-processor 로서, 복잡한 작업을 쉽게 할 수 있게 해주고, 코드의 재활용성을 높여줄 뿐 만 아니라, 코드의 가독성을 높여주어 유지보수를 쉽게해줍니다.
1. Sass 강좌 (https://velopert.com/1712)
1. Sass 가이드 (https://sass-guidelin.es/ko/)
1. Sass 에서는 두가지의 확장자 (.scss/.sass) 를 지원
* .scss 와 .sass 는 아주 다르다고..
1. sass-loader 설정 커스터마이징

### .scss
1. 우선, node-sass 라는 라이브러리를 설치해야합니다. 이 라이브러리는 Sass 를 CSS 로 변환해줍니다.
> $ yarn add node-sass

2. sass-loader 설정 커스터마이징하기 : 이 부분은 Sass 를 사용 할 때 필수적인 작업은 아니지만, 해두면 좋을 수도 있는 작업입니다! 예를들어서, 방금 우리가 SassComponent 에서 styles/utils.scss 를 불러올 때, @import '../styles/utils.scss';
이런식으로 구현을 했었는데요, 만약에 프로젝트에 디렉토리를 깊숙한 구조로 만든다면, (예: src/components/somefeature/ThisComponent.js) import '../../../styles/utils.scss' 이런식으로 한참 거슬러올라가야 한다는 **단점**을 보완!!
3. 이 문제점를 해결하는 방법은 Webpack에서 Sass 를 처리하는 sass-loader 의 설정을 커스터마이징하여 해결 할 수 있습니다. 그렇지만, create-react-app 으로 만든 프로젝트는 프로젝트 구조의 복잡도를 낮추기 위하여 세부 설정들이 모두 숨어있습니다. 이를 커스터마이징 하기 위해서는 **yarn eject 명령어를 통하여 세부설정을 다시 밖으로 꺼내주어야** 합니다.
4. create-react-app 으로 만든 프로젝트는 기본적으로 .git 설정도 되어있는데요, **yarn eject 는 아직 git 에 커밋되지 않은 변화가 있다면 진행이 되지 않으니, 먼저 커밋을 해주어야 합니다**.

***
