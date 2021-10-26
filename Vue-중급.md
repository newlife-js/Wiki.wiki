### style scoped
해당 컴포넌트에만 해당하는 style을 적용하기 위해서는 **scoped** 키워드 사용
```js
<style scoped>

</style>
```

### local storage
브라우저 세션 간 공유되는 데이터 저장하는 곳 [MDN](https://developer.mozilla.org/ko/docs/Web/API/Window/localStorage)
```js
addTodo: function() {
  console.log(this.newTodoItem);

  localStorage.setItem(this.newTodoItem, this.newTodoItem);
  this.newTodoItem = '';
}
```

application tab의 Storage에서 확인 가능  
<kbd><img src="https://user-images.githubusercontent.com/86472107/138975759-4e04d774-9fa4-4e45-b26c-21d5ce86073f.png" /></kbd>