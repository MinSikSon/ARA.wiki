> 그냥 [여기](https://velopert.com/3626) 글을 읽어보자

# JSX
* 자바스크립트
* html과 비슷한 문접으로 작성하면, 이를 React.createElement를 사용하는 자바스크립트 형태로 변환시켜준다.
* xml 형태의 코드를 js로 변환해야 하기 때문에, 몇 가지 규칙을 준수해야 한다.

### 꼭 닫혀야 하는 태그 + 감싸져 있는 엘리먼트
* <code>\<div\></code> 이렇게 태그 열었으면 당연히 <code>\<\/div\></code> 이렇게 닫아야..
* 그리고, 두 개 이상의 엘리먼트는 무조건 하나의 엘리먼트로 감싸져 있어야 한다.
* <code>\<div\>\<\/div\></code> 로 닫아주거나.. <code>\<Fragment\>\<\/Fragment\></code>로 닫아주면 된다.

### JSX 안에 js 값 사용하기
* <code>{name} 와 같이 중괄호 사용하면 된다.</code>

### 기타
* <code>const</code> : 한번 선언하고 바뀌지 않는 값을 설정할 때 사용
* <code>let</code> : 바뀌게 될 수 있는 값 설정할 때 사용
* <code>var</code> : let과 유사하지만, scope가 함수 단위
> const와 let은 scope가 블록 단위이다. <br/>
> ES6에서는, var은 쓸 일이 없다고 하네.. let이랑 const만 사용...!!
* static 은 언제 붙이나?
    * <code>DefaultProps = {}</code> 사용할 때, DefaultProps 앞에 static 안붙이면.. 아래 같은 경고 뜬다.
> index.js:2177 Warning: Setting defaultProps as an instance property on Counter is not supported and will be ignored. Instead, define defaultProps as a static property on Counter.
* props ..
    * <code>\<Counter onIncrement={handleIncrement} \/\></code> 요런식으로 사용할 때, Counter 컴포넌트 입장에서 전달받는, onIncrement가 props 이다..!
    * 아래 조금 더 긴 예시를..
<pre><code>
class ComponentA extends React.Componet {
    render(){
        return(){
            <code><</code>div<code>></code>
                {this.props.propsA} // Bstate 가 화면에 출력될 듯?
            <code><</code><code>/</code>div<code>></code>
        };
    }
}
</code></pre>

<pre><code>
class ComponentB extends React.Componet {
    const Bstate;
    render(){
        return(){
            <code><</code>ComponentA propsA={Bstate}<code>/></code>
        };
    }
}
</code></pre>