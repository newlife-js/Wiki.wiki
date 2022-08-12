by 연세대학교 노원우 교수님

# GPU
### Introduction
비디오 게임을 지원하기 위해 발전  
-> ML(non-graphics computing)과 암호화폐 채굴까지 다양한 목적으로 발전  
CPU보다 많은 HW resource를 연산에 사용  

- GPUs are NOT stand-alone  
CPU와 함께 쓰임(GPU에게 computation을 지시하고, GPU에게 data를 전송해줌)  
![image](https://user-images.githubusercontent.com/86472107/184267343-484566b2-9f57-4812-9e25-7f79099f0c05.png)  
discrete GPU에서는 System memory에 직접 접근할 수 없어 속도가 느림(graphics memory로 복사해서 써야함)  
-> or CXL이나 NVLINK와 같은 직접 접근 기술이 필요  
Virtual Memory(Unified Memory): System memory에서 자동으로 graphics memory로 전송  

- Symmetric Multiprocessors(SMP) vs Distributed Shared Memory(DSM)  
![image](https://user-images.githubusercontent.com/86472107/184268151-e28c5609-6bc7-4fc6-b6ca-e20a13e04ac1.png)
