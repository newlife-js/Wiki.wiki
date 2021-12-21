#### firebase 배포
```firebase deploy --only hosting```
dist 폴더가 public 폴더 안에 있어야 하네...  
왜인지는 아직 잘 모르겠음...  

***
### Authentification
photoURL이 null일 때는 update 안됨  

updateProfile 후에는 onAuthChanged 작동 안함(signin, signout에만 작동하는 듯)  

user를 state에 그냥 넣으면 vuex mutations 에러 남... -> user.toJSON() 해서 넣어줘야 함.  


### FireStore
collection을 통째로 지우는 법은 없고, doc을 다 지우면 collection이 지워짐  
document를 지워도 하위 collection은 안 지워짐  
