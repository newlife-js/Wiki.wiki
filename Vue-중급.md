### FONTAWESOME
[Website](https://fontawesome.com/)  
icon을 무료로 이용할 수 있는 사이트  
start for free에서 email 등록 후 kit code를 받아 index.html head 안에 삽입  
원하는 icon 검색 후 <i class="fas fa-plus addBtn"></i> 와 같은 코드를 사용  
free 버전에서는 free filter 잘 적용해서 찾아 쓰기로 하자...

***

### style scoped
해당 컴포넌트에만 해당하는 style을 적용하기 위해서는 **scoped** 키워드 사용
```js
<style scoped>

</style>
```

***
### local storage
브라우저 세션 간 공유되는 데이터 저장하는 곳 [MDN](https://developer.mozilla.org/ko/docs/Web/API/Window/localStorage)
```js
addTodo: function() {
  console.log(this.newTodoItem);

  localStorage.setItem(this.newTodoItem, this.newTodoItem);
  this.newTodoItem = '';

  // 접근 방법
  var item = localStorage.key(i);
  // 제거
  localStorage.removeItem(todoItem);
}
```

application tab의 Storage에서 확인 가능  
<kbd><img src="https://user-images.githubusercontent.com/86472107/138975759-4e04d774-9fa4-4e45-b26c-21d5ce86073f.png" /></kbd>

***
### created
vue lifecycle 중 instance가 생성될 때 호출되는 로직
```js
export default {
  created: function() {
    
  }
}
```

***
### v-for
for문을 돌면서 list에 있는 item을 사용  
v-bind:key는 vscode에서만 필요..  
index도 같이 넘길 수 있음.
```js
<ul>
  <li v-for="(todoItem, index) in todoItems" v-bind:key="todoItem">
    {{ todoItem }}
  </li>
</ul>
```

***
### slot
component 안의 내용을 사용할 때 재정의할 수 있도록 하는 tag  
예) default header -> 등록?  
<kbd><img src="https://user-images.githubusercontent.com/86472107/139004005-0960d092-f676-46f5-8346-fc21ef77c1c1.png" /></kbd>
<kbd><img src="https://user-images.githubusercontent.com/86472107/139004119-67950548-b5b3-4cb8-b3d4-2fc6d1d97015.png" /></kbd>
<kbd><img src="https://user-images.githubusercontent.com/86472107/139004205-e0f1d21f-85d3-434d-911f-a502b53cd1ad.png" /></kbd>

***
### transition
[transition animation](https://vuejs.org/v2/guide/transitions.html)  
<kbd><img src="https://user-images.githubusercontent.com/86472107/139007405-7ca414c4-3f67-4c6f-9231-ff2a6551f2d6.png" /></kbd>

***
## ES6
ES6 = ECMAScript2015 : js 코딩을 간편하게 해주는 문법

※ Babel([Website](https://babeljs.il): ES6의 문법을 각 부러우저의 호환 가능한 ES5로 변환하는 컴파일러(transpiling)  
vue-cli에서 기본적으로 설정해줌.

### 1. const & let : 새로운 변수 선언 방식
#### 기존(ES5)
 - {}에 상관없이 스코프 설정됨
 - Hoisting : 선언한 함수와 변수를 해석기가 가장 상단에 있는 것처럼 인식(라인 순서와 관계 없이 함수선언식과 변수를 위한 메모리 공간을 먼저 확보함)
#### ES6
 - 블록 단위 {}로 변수의 범위가 제한
 - const : 한번 선언한 값에 대해서 변경할 수 없음  
   하지만, 객체나 배열의 내부는 변경 가능
 - let : 한번 선언한 값에 대해서 다시 선언할 수 없음(재할당은 가능)


### 2. Arrow Function
 - 함수를 정의할 때 function 키워드를 사용하지 않고 **=>** 로 대체(콜백 함수의 문법 간결화)
 - 콜백 인자가 하나일 경우에는 괄호( ) 생략 가능  
예 1)
```js
// ES5
var sum = function(a, b) {
  return a + b;
}
// ES6
var sum = (a, b) => {
  return a + b;
}
```

예 2)
```js
// ES5
arr.forEach(function(value) {
  console.log(values);
});
// ES6
arr.forEach(value => console.log(value));
```

### 3. Enhanced Object literals
 - 객체의 속성을 메서드로 사용할 대 function 예약어를 생략하고 생성 가능
```js
// ES5
var dictionary = {
  lookup: function() {
    console.log('');
  }
};
// ES6
var dictionary = {
  lookup() {
    console.log('');
  }
}
```
 - 객체의 속셩명과 값 명이 동일할 때 축약 가능
```js
var figures = 10;
var dictionary = {
  // figures: figures
  figures
};
```

### 4. Modules
 - JS 모듈 로더 라이브러리(AMD, Commons JS) 기능을 js 언어 자체에서 지원
 - 호출되기 전까지는 코드 실행과 동작을 하지 않음
 - export -> import


***
## Vuex
 - 복잡한 애플리케이션의 컴포넌트들을 효율적으로 관리하는 라이브러리

#### Flux
 - MVC 패턴의 복잡한 데이터 흐름 문제를 해결하는 개발 패턴(Unidirectional data flow)
 - Action(화면에서 발생하는 이벤트) -> Dispatcher(데이터 변경 방법) -> Model(화면에 표시할 데이터) -> View(화면) -> Action

### Vuex
 - State : 컴포넌트 간에 공유하는 데이터 data()
 - View : 데이터를 표시하는 화면 template
 - Action : 사용자의 입력에 따라 데이터를 변경하는 methods  
<kbd><img src="https://user-images.githubusercontent.com/86472107/139020326-d4a09615-65fd-4d4e-a225-d8bbf6ca6151.png" /></kbd>  

 - 컴포넌트 -> 비동기 로직 -> 동기 로직 -> 상태  
<kbd><img src="https://user-images.githubusercontent.com/86472107/139020390-4f6c2c9a-947e-4391-a389-94ed654f011d.png" /></kbd>

***
### 사용법
1. 설치 : ```sh npm install vuex --save```
2. @store.js
```js
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex); // 전역에서 Vuex 사용한다는 의미

export const store = new Vuex.Store({

});
```
3. @main.js
```js
import { store } from './store/store'

new Vue({
  store,
  render: h => h(App),
}).$mount('#app')
```

***
### Vuex 기술 요소
#### 1. state
- 여러 컴포넌트에 공유되는 데이터 data
```js
state: {
  message: 'hello'
}
<p>{{ this.$store.state.message }}</p>
```

#### 2. getters
- 연산된 state 값을 접근하는 속성 computed
```js
state: {
  num: 10
},
getters: {
  getNumber(state) {
    return state.num;
  },
  doubleNumber(state) {
    return state.num * 2;
  }
}
<p>{{ this.$store.getters.getNumber }}</p>
<p>{{ this.$store.getters.doubleNumber }}</p>
```

#### 3. mutations
- state 값을 변경하는 이벤트 로직, 메서드 methods(state 변경하는 유일한 방법)
- method의 첫번째 인자 무조건 **state**
- commit('mutation 이름')으로 동작
- 여러 값을 넘겨주고 싶을 때는 객체 형태로 전달(payload)
**※ state를 직접 변경하면 어떤 컴포넌트에서 state를 변경했는지 추적하기 어렵기 때문에 mutation을 이용함**
```js
state: { num: 10 },
mutations: {
  printNumbers(state) {
    return state.num
  {,
  sumNumbers(state, anotherNum) {
    return state.num + anotherNum;
  }
}
this.$store.commit('printNumbers');
this.$store.commit('sumNumbers', 20);
```

### 4. actions
- 비동기 처리 로직을 선언하는 메서드 async methods  
※ 언제 어느 컴포넌트에서 state를 호출하고 변경했는지 확인 어렵기 때문에 actions 사용
```js
mutations: {
  addCounter(state) {
    state.counter++;
  },
  setData(state, data) {
    state.product = fetchedData;
  }
},
actions: {
  delayAddCounter(context) { // context로 store의 메서드와 속성 접근
    setTimeout(() => context.commit('addCounter'), 2000);
  },
  fetchProductData(context) {
    return axios.get(url).then(response => context.commit('setData', response));
  }
}
this.$store.dispatch('delayAddCounter');
this.$store.dispatch('fetchProductData');
```

***
## Helper
Vuex의 속성들을 쉽게 사용하는 방법(map~)  
store.js의 속성들을 .vue에서 import하여 쉽게 사용  
함수의 parameter를 선언할 필요도 없음 (parameter를 지정하지 않기 때문에 v-on parameter 넘길 때도 객체 형태로 되어있는지 확인해야 함)
```js
import { mapState, mapGetters, mapMutations, mapActions } from 'vuex'

export default {
  computed() { ...mapState(['num'], ...mapGetters(['countedNum']) },
  methods: { ...mapMutations(['clickBtn', 'addNumber']), ...mapActions(['asyncClickBtn']) }
}
```
※ ...(Object Spread Operator) : 해당 객체의 속성:값 들을 그대로 넣는 것을 뜻하는 operator

#### 예) mapState
```js
import { mapState } from 'vuex'

computed() {
  ...mapState(['num'])
  // num () { return this.$store.state.num; }
}
state: {
  num: 10
}
<!-- <p>{{ this.$store.state.num }}</p> -->
<p>{{ this.num }}</p>
```

※ 해당 vue에서 사용하는 이름이 다를 경우에는  
...mapGetters({ 컴포넌트 속성명 : 'store 속성명'}) 와 같이 객체로 나타냄

예)
```js
export default {
  methods: {
    ...mapMutations({
      // (parameter를 지정하지 않기 때문에 v-on parameter 넘길 때도 객체 형태로 되어있는지 확인해야 함)
      removeTodo : 'removeOneItem', 
      toggleComplete: 'toggleOneItem'
    })
    // removeTodo(todoItem, index) {
    //   // this.$emit('removeItem', todoItem, index);
    //   this.$store.commit('removeOneItem', {todoItem, index});
    // },
    // toggleComplete(todoItem, index) {
    //   // this.$emit('toggleItem', todoItem, index);
    //   this.$store.commit('toggleOneItem', {todoItem, index});
    // }
  },
  computed: {
    ...mapGetters(['storedTodoItems'])
    // storedTodoItems(): {
    //   return this.$store.getters.storedTodoItems;
    // }
  }
}
```

*** 
### store 모듈화
getters, muations, actions를 각각의 파일에 정의한 후 export { } 해줌
const와 arrow function으로 정의해야 함

modules를 이용해 각각의 모듈을 하나의 js파일로 합칠 수 있음