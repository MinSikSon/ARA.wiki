> react 학습 글입니다. (출처: https://velopert.com/reactjs-tutorials)

### react?
* 프론트엔드 라이브러리
> 정적 웹 페이지를 만드는 거라면 -> javascript 필요 없이도 그냥 html 과 css 로 만들 수 있다.

> 여기에, javascript를 더해주면, 유저의 행동흐름에 따라 동적 화면을 보여줄 수 있게 된다.

### 요즘 웹?
* 웹 페이지가 사용자와 별 인터랙션이 없다면 사실상 프론트엔드 라이브러리 필요 없다.
* 그러나 요즘 웹은, 단순히 웹 페이지가 아니라 **웹 어플리케이션**이다.
* 브라우저 상으로 자연스러운 흐름 나타내기 -> UI를 동적으로 나태내기 -> 수 많은 상태 관리를 해줘야함

### ex
* html 코드가 있고, 표시되는 값을 바꿔주려면 DOM Element에 대한 reference를 찾고, 해당 DOM에 접근하여 원하는 작업을 해줘야 한다.
> DOM : https://github.com/MinSikSon/ARA/wiki/0__DOM

### 그래서 여러 웹 라이브러리나 프레임워크 들이 하는 역할이?
* 웹 개발할 때 귀찮은..
* DOM 관리와 상태값 업데이트 관리를 최소화 -> 오직 기능 개발, 그리고 UI 구현에 집중할 수 있도록 도와준다.
* 대표적인 라이브러리 / 프레임워크로 **
Angular (<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/ca/AngularJS_logo.svg/440px-AngularJS_logo.svg.png" width="15%"/>), 
Ember (<img src="https://upload.wikimedia.org/wikipedia/en/6/69/Ember.js_Logo_and_Mascot.png" width="12%"/>), Backbone (<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/20/Backbone.js_logo.svg/400px-Backbone.js_logo.svg.png" width="15%"/>), 
Vue (<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/9/95/Vue.js_Logo_2.svg/440px-Vue.js_Logo_2.svg.png" width="5%"/>), 
React (<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a7/React-icon.svg/440px-React-icon.svg.png" width="8%"/>) ** 등이 있다.

### 프론트엔드 3 대장 : React, Angular, Vue 의 특징
* React : "컴포넌트"라는 개념에 집중되어 있는 Library. 
> cf. 컴포넌트 : 데이터를 넣으면 우리가 지정한 UI를 조립해서 보여주는 역할
* Angular : 라우터, http client 등 웹 프로젝트에 필요한 대부분의 도구들이 프레임워크 안에 내장
* Vue : 입문자가 사용하기에 정말 쉽다. 공식 라우터, 상태관리 라이브러리가 존재한다.

