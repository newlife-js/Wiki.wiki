## 1. WSL : 리눅스용 윈도우 하위 시스템(Windows Subsystem for Linux)
 - 윈도우에서 리눅스 os 환경에서 작업하기 위한 호환성 계층.
 - 기존에 윈도우에서는 virtual box를 사용하거나, 부팅 때 OS를 선택해 사용해 리눅스 환경에서 작업을 할 수 있었지만,
  WSL2를 이용해 더 빠르고 효율적으로 리눅스를 사용할 수 있게 되었다.
 - WSL1에서는 리눅스의 System Call을 Windows API로 변환하는 구조였지만, WSL2에서는 리눅스 커널을 포함하고 있어 리눅스의 
  API를 지원한다.

## 2. 설치 방법
 1) Windows Terminal 설치 : 리눅스에서의 terminal을 윈도우에서 사용할 수 있게 되었다.
   기존에는 Windows PowerShell에서 유닉스 기반 명령어들을 사용할 수 있었지만, 
   리눅스 터미널과 더 유사하고, 탭 형식도 지원이 되는 Windows Terminal을 사용해보도록 하겠다.
  - Microsoft Store에서 Windows Terminal을 설치할 수 있다. 
  ![Windows Terminal 설치](https://user-images.githubusercontent.com/86472107/123495001-cb3c6400-d65c-11eb-9f79-6ff5a69e4780.png)
<img src="https://github.com/favicon.ico" width="48">
[[Windows Terminal 설치 | https://user-images.githubusercontent.com/86472107/123495001-cb3c6400-d65c-11eb-9f79-6ff5a69e4780.png]]