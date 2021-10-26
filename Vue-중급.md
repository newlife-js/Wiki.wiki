### FONTAWESOME
[FONTAWESOME](https://fontawesome.com/)  
icon을 무료로 이용할 수 있는 사이트  
start for free에서 email 등록 후 kit code를 받아 index.html head 안에 삽입  
원하는 icon 검색 후 <i class="fas fa-plus addBtn"></i> 와 같은 코드를 사용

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