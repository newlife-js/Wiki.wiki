# 개발 노트

## 개발 환경
VS Code  
vue + firebase + webpack + bootstrap

### 1. vue
``` vue create manta-test ```

### 2. webpack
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

### 3. bootstrap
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

## Git 등록
[Github Manta](https://github.com/newlife-js/manta)