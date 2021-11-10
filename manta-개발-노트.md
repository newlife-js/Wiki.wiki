# 개발 노트

### 개발 환경
VS Code  
vue + firebase + webpack + bootstrap

### 1. vue
``` vue create manta-test ```

### 2. webpack
webpack dev server 사용하기로 함  

1) npm install
``` npm i webpack webpack-cli webpack-dev-server vue-loader -D ```

2) webpack.config.js
[예시 파일](https://github.com/joshua1988/LearnWebpack/blob/master/exercise/webpack.config.js) 참고
 + vue-loader 설정 필요

```
const VueLoaderPlugin = require('vue-loader/lib/plugin');

plugins: [new VueLoaderPlugin()]
```

* ico -> png로 변경(favicon) 해야 함

3) index.html에
```html
<script> src="./dist/bundle.js"></script> 추가
```

### 3. bootstrap
```
npm i bootstrap @popperjs/core jquery -D
```

@main.js
```
import 'bootstrap'
```

@App.vue
```
<style>
@import'~bootstrap/dist/css/bootstrap.css'
</style>