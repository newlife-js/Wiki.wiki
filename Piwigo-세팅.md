### 1. Piwigo 설치 [참고](https://linoxide.com/how-to-install-piwigo-on-ubuntu-20-04/)
 - virtual host 설정에서 ServerName은 DDNS에서 설정한 domain name과 동일해야 함.  
 - Ddrive의 사진 폴더를 ./piwigo/galleries 폴더에 심볼릭 링크로 연결  
 - sftp로 phone -> Ddrive 사진 전송(@app : Admin Hands)
   
### 2. 한글 인식 [참고](https://blog.acidpop.kr/163)  
 - space는 인식 못하기 때문에 space를 _로 replace  
```sh
find . -depth -name '* *' -execdir rename 's/ /_/g' {} +
```
   
### 3. extension 설치
 - share album, videojs


### 4. 결과
<kbd><img src="https://user-images.githubusercontent.com/86472107/138825467-32372664-4f88-486e-a672-69441ea9c98f.png"/></kbd>
<kbd><img src="https://user-images.githubusercontent.com/86472107/138825576-e7e51973-1da9-45b8-839b-e0d9b49cf5a0.png"/></kbd>
