### Hacker News 구현
[Hacker News](https://news.ycombinator.com/show)  
[API](https://github.com/tastejs/hacker-news-pwas/blob/master/docs/api.md)  

※ 함수 내 this == (브라우저 this / 객체 인스턴스의 this) / 비동기 this  
함수 내 this는 해당 함수가 포함된 브라우저나 객체 인스턴스의 this와 같고,  
비동기 호출 내부의 this는 객체 내에 있더라도 비동기 객체를 가리킨다.  
단, 화살표 함수를 사용하면, 비동기 내부의 this도 객체의 인스턴스를 가리키게 된다.  
  