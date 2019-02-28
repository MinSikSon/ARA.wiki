> react router 학습 글 2 입니다. (참조: https://velopert.com/3417)

### NODE_ENV 설정
* 코드 불러올 때, 아래 처럼 불러 올 수 있도록 프로젝트의 루트경로를 설정!
> '../components/Somthing' -> 'components/Something'

* package.json 파일의 script 부분을 수정!
<pre><code>
  "scripts": {
    "start": "cross-env NODE_PATH=src react-scripts start",
    "build": "cross-env NODE_PATH=src react-scripts build",
    "test": "react-scripts test --env=jsdom",
    "eject": "react-scripts eject"
  }
</code></pre>

### 컴포넌트 준비
* App.js : 어떤 주소로 왔을 때 무엇을 보여줄지 정의한다.
* Root.js : 웹 어플에 BrowserRouter를 적용한다. Redux 적용시, 여기서 Provider를 통하여 프로젝트에 Redux를 연결시켜준다.
* Home.js : 라우트 Home. 주소에 아무 path도 주어지지 않았을 때 기본적으로 보여주는 라우트? 컴포넌트?
* About.js : /about 경로로 들어왔을 때 보여줄 페이지
* index.js : ..!?




