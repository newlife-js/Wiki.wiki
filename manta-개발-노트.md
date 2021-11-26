## 개발 항목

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


## 세부 사항 및 참고
###[1. 환경 세팅](https://github.com/newlife-js/Wiki/wiki/Manta-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD)
###[2. vue](https://github.com/newlife-js/Wiki/wiki/Manta-Vue)
###[3. UI]()
###[4. firebase]()


</details>

<details>
 <summary>
  <h3></h3>
 </summary>




</details>

<details>
 <summary>
  <h3></h3>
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
  <h3></h3>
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













