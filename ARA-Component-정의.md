# Loading.js
1. 기본 data를 loading 하고 몇 초 뒤에 App.js 로 이동한다.

# App.js (Main 화면)
1. Start.js 를 불러오는 역할

# Start.js
1. Main 화면
1. Map.js 와 List.js 를 불러온다.
1. Create 버튼 누르면 Create.js 으로 이동한다.

# MapAndList.js
## Map.js 와 List.js 를 화면에 나타낸다.
## UBER App 에서 처럼, Map 이 크게 보이고, 아래에서 위로 쓸어 올릴 경우 List 가 보이게 한다.
1. Create 버튼을 눌렀을 때, 로그인 상태일 경우 Create.js 이동한다.
1. Create 버튼을 눌렸을 때, 비 로그인 상태일 경우, Login.js 로 이동한다.
1. List 클릭 시 Content.js 로 이동한다.

# Create.js
1. 모임을 생성한 뒤 Map.js 및 List.js 에 (Controller -> Model -> View)나타낸다.

# Login.js
1. Map.js 에서 call.
1. 개인 정보를 이용해야 할 경우에 사용한다.
1. 인증을 simple 하게 할 수 있도록 해야 함.
1. 회원가입이 필요할 경우 Join.js 로 이동한다.

# join.js
1. 회원 가입을 하기 위한 페이지.

# Content.js
1. 연락? 을 하기 위해서는 Login 상태여야 한다.
1. Login 상태가 아닐 경우, Login.js 으로 이동한다.

# Message.js
1. 공지사항 및 이용약관 알림 등을 위해 사용한다.

# Chat.js
1. 추후 필요
