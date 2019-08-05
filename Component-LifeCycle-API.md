# Component LifeCycle API

![스크린샷 2019-08-03 오후 9 46 24](https://user-images.githubusercontent.com/16306672/62412537-1dc2a080-b63f-11e9-890e-893ec758d3ef.png)

* constructor
  * 컴포넌트가 처음 만들어질 때 실행
  * 기본 state 설정할 수 있음

* componentWillMount
  * 컴포넌트가 DOM 위에 만들어지기 전에 실행

* componentDidMount
  * 첫 render 함수 이후 실행
  * 여기서 다른 javascript framework 연동 
  * setTimeout, setInterval 및 Ajax 사용
  * DOM 처리

* componentWillReceiveProps
  * props를 받을 때 실행
  * props 에 따라 setState로 state를 업데이트하기 유용

* shouldComponentUpdate
  * props/state 가 변경되었을 때 return true 혹은 false 로 리렌더링 여부를 정한다.

* componentWillUpdate
  * 컴포넌트가 업데이트되기 전에 실행
  * ※ 주의) 여기서는 setState를 절대 사용하지 않는다.(무한루프에 빠지게 된다)

* componentDidUpdate
  * 컴포넌트가 리렌더링을 마친 후 실행
  * ※ 주의) 여기서는 setState를 절대 사용하지 않는다.(무한루프에 빠지게 된다)

* componentWillUnmount
  * 컴포넌트가 DOM 에서 사라진 후 실행