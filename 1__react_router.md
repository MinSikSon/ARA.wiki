> react router 학습 글입니다. (출처: https://velopert.com/3417)

### SPA (Single Page Application)
* 말 그대로, 페이지가 1개인 어플리케이션이란 뜻
* 전통적인 웹 어플의 구조는, **여러 페이지**로 구성되어 있다
> 전통적인 웹 어플... **유저가 요청 할 때마다 페이지가 새로고침**되며, 페이지를 로딩 할 때마다 서버로부터 리소스를 전달받아 해석 후 렌더링 한다.

> html 파일, 테믈릿 엔진 등을 사용해서 어플의 뷰가 어떻게 보여질지도 **서버**에서 담당 했다.

### 그래서 전통적인 웹 어플의 문제점이..?
* 요즘은 웹에서 제공되는 정보가 정말 많다. 속도 측면에서 문제 있다.
* 이를 해소하기 위해 캐싱과 압축을 하여 서비스 제공된다.
* 모던 웹 어플 -> 사용자와 인터랙션이 많다
* 렌더링을 서버쪽에서 담당? -> 렌더링을 위한 서버 자원 낭비 -> 불필요한 트래픽 낭비

> 읽어볼만한1) Traditional Web Page (https://poiemaweb.com/js-spa) 
> <img src="https://poiemaweb.com/img/traditional-webpage-lifecycle.png" width="50%"/>


> 읽어볼만한2) 서버 사이드 렌더링 (https://subicura.com/2016/06/20/server-side-rendering-with-react.html)

### 뷰 렌더링을 유저의 브라우저에서!!
* 리액트 라이브러리 혹은 프레임워크를 사용!
* 웹 어플을 브라우저에 로드한 이후에는, 정말 필요한 데이터만 서버에서 전달 받는다.

### 싱글 페이지라고 한 종류의 화면만 있는건 아니다
* ex. 블로그 : 홈 + 포스트 목록 + 포스트 + 글쓰기 등의 화면
* 화면에 따라 주소도 필요 -> 주소가 있어야 유저들이 북마크도 할 수 있고, 구글 통해 유입될 수 있다.

### 라우팅 == 화면(뷰)에 따라 다른 화면을 보여 주는 것
* 리액트 자체에는, 라우팅 기능이 내장되어 있지 않다.
* 따라서, 직접 브라우저의 API를 사용하고 상태를 설정하여 다른 뷰를 보여줘야 한다.
* react-router 가 대표적인 3rd-party router library
* react-router 는 가장 많이 사용되는 라우팅 라이브러리
* react-router 는 클라이언트 사이드 라우팅을 간단하게 해준다.
* 게다가 react-router 는 서버 사이드 렌더링도 도와주는 도구들이 함께 딸려온다.
* 추가적으로 react-router 는 react-native 에서도 사용 될 수 있다.
> react-router 는 여러 화면으로 구성된 웹 어플을 만든다면 필수로 사용되는 라이브러리다.

> 잠시 눈 정화~
> <img src="https://github.com/MinSikSon/ARA/blob/master/img/Shizuoka__wasabi_icecream.jpeg?raw=true" width="40%"/>


### SPA 단점
* 웹 어플 규모가 커지면 -> 자바스크립트 파일 사이즈 너무 커진다
* 유저가 실제 방문하지 않을 수도 있는 페이지에 대한 렌더링 관련 스크립트도 불러온다.
* 이를 어떻게 극복하나...
> Code Splitting 으로 극복!

> Route 별로 파일들을 나눠서 트래픽과 로딩속도 개선 할 수 있다.