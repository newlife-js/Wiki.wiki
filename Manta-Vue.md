## 1) Vuex
state, getters, mutations 등등에서 마지막 변수 or 함수 뒤에도 꼭 ,를 붙여줘야 끝까지 인식함...  

### 모듈화
@module  
namespaced: true 설정해줘야 함
```
const commonStore = {
  namespaced: true,
  state,
  getters,
  mutations,
  actions
}
export default commonStore;
```

@vue
```
computed: {
   ..mapGetters('모듈명', {
    user : 'getUser',
   })
  },
```

@js
```
router.afterEach(() => {
  store.commit('모듈명/END_LOADING', null, {root:true});
})
```

***
## 2) 기타
 
#### * window.addEventListener에서 callback 함수를 화살표함수로 쓰지 않으면 this.~ 가 안 먹힘
```js
window.addEventListener('keyup', (event) =>{
  if (this.getModalName && (event.key === "Escape" || event.key === "Enter")) {
    this.hideModal();
  }
})
```
