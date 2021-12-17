## 개발 항목

### 1. Auth
 1) login  
 2) register    
    - ~~register 시에 기본 photo로 업데이트하도록~~  
 3) update profile(displayName, photoURL)
    - 삭제 버튼 만들기
    - ~~photoname 변경(uid)~~ 
    - 기본 사진들 선택할 수 있도록 목록 제공
 4) refactoring
    - ~~userVue 따로 빼서 user 정보 관리하기~~  
    - ~~vuex user 따로 빼기~~
 5) DB 저장
### 2. LogBook
 1) register
    - ~~틀 구성~~  
    - ~~multiple 사진 업로드 및 preview~~  
    - ~~new post button 위치 변경~~
    - ~~loading 표시~~
    - ~~별점(vue-start-rating)~~
    - ~~map 사용할지 클릭하도록~~
    - ~~위치정보 이미지로부터 가져올지 선택(drop-down? -> photo upload칸으로 이동)~~
    - ~~생물 엔터시 박스로 만들기~~
    - ~~등록 시에 tour document 만들고, collection에 기본 정보만 추가~~
    - edit 시에 tour collection 수정되도록 해야함.
 2) summary view
    - ~~logbook summary item 구현~~
    - ~~data load~~ 
    - ~~text ellipse~~
    - ~~datetime filter~~
    - ~~profile 표시~~
    - ~~삭제 버튼~~
    - ~~수정 버튼~~
    - ~~수정, 삭제시 cloud에서 사진 삭제~~
    - ~~좋아요 데이터 저장~~
    - ~~별점 안겹치게~~
    - ~~show more 기능~~    
 3) detail view
    - ~~logbook detail~~
    - 생물 도감 연동
### 3. Buddy 기능 구현
   - ~~database: user -> buddyList~~
   - ~~add 버튼 추가~~
   - ~~buddy 게시물 보기~~
   - ~~show, delete 추가~~
   - ~~add delete시 modal 띄우기~~
### 4. photo view 기능 구현
   - ~~spotlight.js 사용~~
   - ~~hover~~
   - ~~삭제 및 view button~~
   - ~~EXIF 사용해서 이미지 장소 정보 등 가져오기~~
### 5. map 기능 구현
   - ~~google map 가져오기(vue2-google-maps)~~
   - ~~검색(GmapAutocomplete)~~
   - ~~geocoding~~
   - ~~컴포넌트화~~
   - ~~customized marker: diving point 표시(이름, 별점)~~
   - ~~view 구현~~
   - ~~handleMapclick, handleMarkerdrag(using google maps api for location picker with vue 2)~~
### 6. sidebar 구현
   - ~~틀 구현~~
   - 스타일링
   - ~~map / logbook / buddy~~
### 7. Profile
   - profile summary
   - tour 및 로그북 보여주기
### 8. Tour
   - ~~register~~
   - ~~summary view~~
   - detail view
   - ~~log -> 추천 기능(별점 평균, log수 등)~~
   - cascade
   - tour meta정보 저장
### 9. Calendar
   - 연도별
   - 월별
### 10. 사진 view

### 11. refactoring
   - ~~like 공통함수로 만들기~~
   - ~~upload image 공통함수로 만들기~~
   - ~~naming 간소화(firebase 용량 위해)~~   
   - ~~image url 간소화(firebase 용량 위해)~~
   - ~~logbook은 공통, log / tour로 나눠지도록 수정~~
### 기타
   - ~~spinner 추가~~  
   - ~~vuex 적용(어려웠음 ㅜㅜ)~~  
   - ~~git 등록~~  
   - ~~router auth check 기능 추가~~  
   - ~~v-modal 만들기 [참고](https://www.npmjs.com/package/vue-js-modal)~~
   - ~~ionic 사용~~
   - ~~cookie 적용~~
   - logbook meta 데이터만 관리할 수 있도록.. firebase function 사용해야 할듯..?
   - scroll to top(window.scrollTo(0,0))
   - firebase rule 만들기
   - ~~router 정보 store에 저장~~
***


## 세부 사항 및 참고

### 1. [환경 세팅](https://github.com/newlife-js/Wiki/wiki/Manta-%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85)
### 2. [Vue](https://github.com/newlife-js/Wiki/wiki/Manta-Vue)
### 3. [UI](https://github.com/newlife-js/Wiki/wiki/Manta-UI)
### 4. [Firebase](https://github.com/newlife-js/Wiki/wiki/Manta-Firebase)