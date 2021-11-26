<details>
 <summary>
  <h2>개발 항목</h2>
 </summary>

### 1. Auth
 1) login  
 2) register    
    - ~~register 시에 기본 photo로 업데이트하도록~~  
 3) update profile(displayName, photoURL)
    - 삭제 버튼 만들기
    - ~~photoname 변경(uid)~~ 
 4) refactoring
    - ~~userVue 따로 빼서 user 정보 관리하기~~  
    - vuex user 따로 빼기
### 2. LogBook
 1) register
    - ~~틀 구성~~  
    - ~~multiple 사진 업로드 및 preview~~  
### 3.
### 4. 
### 기타
   - ~~spinner 추가~~  
   - ~~vuex 적용(어려웠음 ㅜㅜ)~~  
   - ~~git 등록~~  
</details>

<details>
 <summary>
  <h2>세부 사항 및 참고</h2>
 </summary>


<details>
 <summary>
  <h3>1. 환경 세팅</h3>
 </summary>


### 개발 환경
VS Code  
vue + firebase + webpack + bootstrap

#### 1. vue
``` vue create manta-test ```

#### 2. webpack
webpack dev server 사용하기로 함  

``` npm i webpack webpack-cli webpack-dev-server vue-loader -D ```

@webpack.config.js
[예시 파일](https://github.com/joshua1988/LearnWebpack/blob/master/exercise/webpack.config.js) 참고  
위 참고 파일에서 사용하는 loader들은 설치해주자
 + vue-loader 설정 필요
```
const VueLoaderPlugin = require('vue-loader/lib/plugin');

plugins: [new VueLoaderPlugin()]
```

* ico -> png로 변경(favicon) 해야 함  
* mode: none이면 process is not defined 에러 뜸.. -> development로 해주자

@index.html
```html
<script> src="./dist/bundle.js"></script> 
```

#### 3. bootstrap
```
npm i bootstrap @popperjs/core jquery -D

// sass를 사용하기 위해서는
npm i sass-loader@10 node-sass -D
```

@webpack.config.js
```
{
      test: /\.(sass|css|scss)$/,
      use: [
        'vue-style-loader', 'css-loader', 'sass-loader'
      ]
},
```

@App.vue
```
// for css
<style>
@import'~bootstrap/dist/css/bootstrap.css'
</style>

// for sass
<style lang="scss">
$primary: #3782d8;
@import'~bootstrap/scss/bootstrap';
</style>
```
***

### Git 등록
[Github Manta](https://github.com/newlife-js/manta)


#### 절대경로 @ 설정
강의의 jsconfig.json 파일 수정 방법을 시도해보았지만 실패...  
webpack.config.js 파일의 resolve 속성에 추가하니 성공
```js
resolve: {
    alias: {
      'vue$': 'vue/dist/vue.esm.js',
      '@': path.join(__dirname, './src/')  <--- 여기
    },
    extensions: ['*', '.js', '.vue', '.json', '.scss']
},
```
</details>

<details>
 <summary>
  <h3>2. vue</h3>
 </summary>


### 1) vuex
state, getters, mutations 등등에서 마지막 변수 or 함수 뒤에도 꼭 ,를 붙여줘야 끝까지 인식함...  

</details>

<details>
 <summary>
  <h3>3. UI</h3>
 </summary>


### 1) bootstrap
#### bootstrap sizing
<kbd><img src="https://user-images.githubusercontent.com/86472107/142747068-17d6d7b9-5563-44f8-9a79-d7dd7e3c4b81.png"/></kbd>

#### bootstrap form-inline
v5부터 form-inline 대신 row col class사용

### 2) component
#### date picker
[https://vcalendar.io/?ref=madewithvuejs.com](https://vcalendar.io/?ref=madewithvuejs.com)  
```npm i v-calendar```

@main.js
```js
import VCalendar from 'v-calendar';

Vue.use(VCalendar, {
  componentPrefix: 'vc',  // Use <vc-calendar /> instead of <v-calendar />
});
```

#### spinner
[참고](https://www.npmjs.com/package/vue-spinner)

</details>

<details>
 <summary>
  <h3>4. firebase</h3>
 </summary>


#### firebase 배포
```firebase deploy --only hosting```
dist 폴더가 public 폴더 안에 있어야 하네...  
왜인지는 아직 잘 모르겠음...  

photoURL이 null일 때는 update 안됨  

updateProfile 후에는 onAuthChanged 작동 안함(signin, signout에만 작동하는 듯)  

user를 state에 그냥 넣으면 vuex mutations 에러 남... -> user.toJSON() 해서 넣어줘야 함.  

</details>

</details>













