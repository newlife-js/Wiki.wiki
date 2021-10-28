- 참고자료 : [캡틴판교 웹팩](https://joshua1988.github.io/webpack-guide/guide.html)

### NPM
NPM(Node Package Manager) : JS 언어를 위한 패키지 관리자  
[Website](https://www.npmjs.com/)

#### * npm 장점
library 간의 의존성, 버전 관리가 쉬움(package.json에서)

#### * npm init -y
package.json을 생성

#### * npm install '패키지명'
node_modules 폴더 안에 설치됨  
전역 설치(--global) 시에는 '%USERPROFILE%\AppData\Roaming\npm\node_modules' 에 설치됨  
package.json에 dependencies가 입력됨  
--save-dev(-D) -> package.json에 devDependencies로 입력됨

dependencies : 애플리케이션 동작에 필요한 배포용 라이브러리(jquery, vue 등)
devDependencides : 개발용 라이브러리(webpack 등)

***
#### Webpack
webpack : 프런트엔드 프레임워크에서 많이 사용되는 모듈 번들러
[실습 url](https://joshua1988.github.io/webpack-guide/getting-started.html#%EC%9B%B9%ED%8C%A9-%EB%A7%9B%EB%B3%B4%EA%B8%B0-%ED%8A%9C%ED%86%A0%EB%A6%AC%EC%96%BC)
```npm i webpack webpack-cli -D```

script 작성 후,  
package.json에 아래를 추가한 후 ```npm run build```로 빌드를 하면 dist폴더와 main.js가 생성됨
```js
"scripts": {
  "build": "webpack --mode=none"
}
```
npm run build를 실행하면 "build" : 에 있는 것들이 실행된다고 보면 됨  
프로젝트 루트 레벨에 webpack.config.js 파일을 만들어서 entry, output 등의 옵션을 설정할 수 있음
```js
var path = require('path');

module.exports = {
  mode: 'none',
  entry: './src/index.js',
  output: {
    filename: 'main.js',
    path: path.resolve(__dirname, 'dist')
  }
};
```

