핸드폰으로 서버에 저장된 사진이나 문서들을 보기 위해
홈서버 WSL2 Ubuntu 환경에 드라이브를 세팅해 보았다.
서버와의 파일 공유를 위해서 WebDAV 프로토콜을 이용해 보았다.

***

## 0. WebDAV란?
  [출처 : Wikipedia](https://ko.wikipedia.org/wiki/WebDAV)
> WebDAV(Web Distributed Authoring and Versioning, 웹 분산 저작 및 버전 관리)는 하이퍼텍스트 전송 프로토콜(HTTP)의 확장으로, 월드 와이드 웹 서버에 저장된 문서와 파일을 편집하고 관리하는 사용자들 사이에 협업을 손쉽게 만들어 준다. \
> 국제 인터넷 표준화 기구(IETF)의 작업 그룹은 RFC 4918로 WebDAV를 정의한다. \
> WebDAV 프로토콜은 웹을 읽고 쓰기가 가능한 매개체로 만든다. \
> 또, 사용자가 서버(일반적으로 웹 서버나 웹 공유)의 문서를 만들고 변경하고 이동할 수 있는 프레임워크를 제공한다. \
> WebDAV 프로토콜의 가장 중요한 기능에는 만든이나 수정 날짜에 대한 속성 관리,이름 공간 관리, 정보 수집, 덮어쓰기 보호를 포함한다.

***

## 1. WSL2 포트포워딩
WSL2는 Windows 서버와는 또 다른 IP를 갖는다. \
뿐만 아니라, Ubuntu를 재시작할 때마다 IP가 바뀌는 유동IP를 가지기 때문에 포트포워딩이 더 어렵다. \
<kbd><img src="https://user-images.githubusercontent.com/86472107/124338649-1964e080-dbe4-11eb-87bc-f227fe48c702.png"/></kbd>\
WSL2 포트포워딩 관련 작업은 아래에 정리해 놓았다.
To be

***

## 2. Apache2 설치 및 WebDAV 설정
WebDAV는 Web기반이기 때문에 당연히 Web서버 설치가 필요하다.\
레퍼런스도 많고 가장 보편적인 Apache2를 설치하였다.\
아래 레퍼런스를 참고하여 WebDAV 설정도 완료하였다.\
[[Ubuntu]apache 서버로 webdav 적용하기](https://teserre.tistory.com/5)

***

## 3. 파일관리자 어플리케이션에서 접속


