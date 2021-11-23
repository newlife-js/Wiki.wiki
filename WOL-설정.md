## WOL(Wake On LAN)
원격으로 컴퓨터를 부팅하기 위해서는 WOL 설정이 필요하다.

[참고](https://typingdog.tistory.com/98)
- Ubuntu 18버전부터는 /etc/network/interfaces 파일이 안 먹히기 때문에,  
netplan에서 wakeonlan: true 설정과  
wakeonlan을 g로 만들어주기 위한 서비스를 등록해야 한다.  

지금은 이게 제일 잘 맞는 버전인듯 [참고](https://linuxtut.com/en/a01adbf17d846beb4605/)  
BIOS 설정은 Wake On Lan : Boot to Normal Order로 해줌(BIOS update도 함)    


IPTIME 관리자 - 보안기능 - 공유기 접속/보안관리에서 원격관리포트를 설정해준 후  
특수기능 - WOL기능에서 홈서버를 등록하면 된다.  

IPTIME WOL 어플리케이션을 모바일에서 다운받아 공유기를 추가한 뒤에 사용하면 된다.  

네트워크 초기화  
[참고](https://www.sysnet.pe.kr/2/0/12335)