## 1) bootstrap
#### bootstrap sizing
<kbd><img src="https://user-images.githubusercontent.com/86472107/142747068-17d6d7b9-5563-44f8-9a79-d7dd7e3c4b81.png"/></kbd>

#### bootstrap form-inline
v5부터 form-inline 대신 row col class사용

## 2) component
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

#### modal
[참고](https://euvl.github.io/vue-js-modal/Intro.html#dialogs)

#### star-rating
[vue-star-rating](https://github.com/craigh411/vue-star-rating)

#### Google map API
[vue2-google-maps](https://www.npmjs.com/package/vue2-google-maps)
[picker](https://dev.to/shreyasmalewar/using-google-maps-api-for-location-picker-with-vue-2-g60)
[info window](https://teunohooijer.com/2018/04/22/how-to-create-custom-markers-infowindows-with-vue2-google-maps/)

## 기타
#### ion-icons
[ionic.io/ionicons](http://ionic.io/ionicons)  
Unknown custom element라는 warning이 뜸  
 -> ```Vue.config.ignoredElements = ['ion-icon']``` 추가
```
<ion-icon name="flash" class="thin"></ion-icon>
<ion-icon name="flash-outline"></ion-icon>
<ion-icon name="flash-sharp" size="large"></ion-icon>

.thin {
  --ionicon-stroke-width: 8px;
}

### element 함수
#### myElement.focus() // input Tag에 커서 가도록
#### myElement.scrollIntoView({block:'start'}) // element 위치로 스크롤 이동(스크롤의 시작 위치가)
