인스턴스 : 
```js
new Vue(){
    el: '#app',
    data: {
        message: 'hi',
        num: 10
      }
};
```

Component : 
```js
new Vue({
      el: '#app',
      // 지역 컴포넌트 등록 방식
      components: {
        // '컴포넌트 이름': 컴포넌트 내용,
        'app-footer': {
          template: '<footer>footer</footer>'
        }
      },
});
```

Props :
```js
<div id="app">
    <app-header v-bind:propsdata="message"></app-header>
</div>

var appHeader = {
      template: '<h1>{{ propsdata }}</h1>',
      props: ['propsdata']
}
```