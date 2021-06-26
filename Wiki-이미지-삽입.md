Wiki에 캡처한 이미지를 삽입하고 싶었다.

심플하게 아래 방법을 시도해보았지만..
1) Wiki Edit창에 캡처한 이미지를 Ctrl+v로 붙여 넣었지만 실패..
2) 그림 파일로 저장해 Edit창에 끌어 넣었는데도 실패..

그래서 Wiki에서 공식으로 제공하는 방법을 사용해보려고 했다.
Wiki에서 제공하는 이미지 삽입은 아래와 같이 그림 삽입 버튼을 눌러 할 수 있다.
<kbd><img src="https://user-images.githubusercontent.com/86472107/123499826-5f65f580-d674-11eb-90c0-67190a30bc20.png"></kbd>

하지만 이미지의 URL이 필요하다.\
<kbd><img src="https://user-images.githubusercontent.com/86472107/123499903-ee730d80-d674-11eb-982d-91272c10b649.png"></kbd>

URL을 얻기 위해서는 GitHub에 이미지를 업로드해야 하는데, 여러 시도를 해보았지만 실패하였다.

구글링을 해보고 찾은 방법..

### 1. Issues -> New Issue에서
 캡처한 이미지를 Ctrl+v로 붙여 넣기 or 그림 파일 끌어 넣기
  -> URL이 생성되는 것을 볼 수 있다.
<kbd><img src="https://user-images.githubusercontent.com/86472107/123499846-7d335a80-d674-11eb-98fa-b8b914a7c051.png"></kbd>
### 2. 생성된 URL을 그림 삽입 버튼에 입력한다.
<kbd><img src="https://user-images.githubusercontent.com/86472107/123500031-fb443100-d675-11eb-95ca-eaff8a8b0052.png"></kbd>\
  -> OK 클릭 시, 아래와 같이 본문에 이미지 태그가 삽입된다.
```
 ![테스트 이미지](https://user-images.githubusercontent.com/86472107/123499826-5f65f580-d674-11eb-90c0-67190a30bc20.png)
```

### 3. 다른 방법
 - 이미지의 크기를 조절하고 싶었지만, 위 방식에서는 크기를 조절하는 방법이 없는 듯했다.\
  하지만, 여기서도 html 태그를 지원한다고 해서, html의 img 태그를 사용해보았다.\
```
  <img src="https://user-images.githubusercontent.com/86472107/123499826-5f65f580-d674-11eb-90c0-67190a30bc20.png" width="500">
```
 결과 :

  <img src="https://user-images.githubusercontent.com/86472107/123499826-5f65f580-d674-11eb-90c0-67190a30bc20.png" width="500">

 - 이미지에 테두리도 씌우고 싶었다.\
  하지만, wiki에서 css 스타일 적용은 안 된다고 한다.\
  구글링을 해보았더니, kbd 태그를 편법으로 테두리 적용에 쓸 수 있다고 한다.\
  kbd 태그는 아래와 같이 키보드 입력 key를 나타내주는 태그인데, 기본적으로 테두리를 씌워준다.\

  복사 :  <kbd>Ctrl</kbd> + <kbd>C</kbd>\

 이미지 태그를 아래와 같이 kbd 태그로 씌워주면 테두리가 씌워진 이미지를 나타낼 수 있다.
```
<kbd><img src="https://user-images.githubusercontent.com/86472107/123499826-5f65f580-d674-11eb-90c0-67190a30bc20.png"></kbd>
```
 결과 : \
<kbd><img src="https://user-images.githubusercontent.com/86472107/123499826-5f65f580-d674-11eb-90c0-67190a30bc20.png"></kbd>
