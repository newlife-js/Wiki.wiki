인스턴스 : 
```js
new Vue(){
    el: '#app'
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