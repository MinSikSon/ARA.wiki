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

# DOM
### DOM
> 출처 : https://ko.wikipedia.org/wiki/문서_객체_모델
* 문서 객체 모델(DOM; Document Object Model)은 객체 지향 모델로써 **구조화된 문서를 표현하는 형식**
* DOM은 플랫폼/언어 중립적으로 구조화된 문서를 표현하는 W3C의 공식 표준
* DOM은 또한 W3C가 표준화한 여러 개의 API의 기반이 된다
* 문서의 구조적 형태를 제공하므로, javascript와 같은 스크립트 언어를 사용하여 **문서 내용과 시각적 표현을 수정할 수 있다.**
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/DOM-model.svg/440px-DOM-model.svg.png" width="50%"/>

### DOM
> 출처 : http://codingnuri.com/javascript-tutorial/html-dom-document-object-model-overview.html
* DOM(Document Object Model)은 **HTML 문서의 모든 요소에 접근하는 방법을 정의한 API**다.
* DOM 객체는 텍스트와 이미지, 하이퍼링크, 폼 엘리먼트 등의 각 문서 엘리먼트를 나타낸다. 자바스크립트 코드에서는 동적인 HTML을 만들어내기 위해 DOM 객체에 접근해서 조작할 수 있다.

