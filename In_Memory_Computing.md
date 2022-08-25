by 서울대학교 김재준 교수님

## Semiconductor Memory
### 분류
- Volatile Memories: DRAM(Dynamic RAM, 전원이 켜져 있어도 데이터가 날아감), SRAM(Static RAM, 전원이 켜져 있으면 데이터가 날아가지 않음)  
- Non-volatile Memories: ROM, Flash Memory  
- Next-generation Memories: STT-RAM, PRAM, RRAM  
![image](https://user-images.githubusercontent.com/86472107/186549963-96807c51-fce0-4a7f-ba40-9426651e2afa.png)

### Array-Structured Memory Architecture
![image](https://user-images.githubusercontent.com/86472107/186556035-7266428f-89e9-4758-842b-dc2b77a00e06.png)

#### SRAM 구조
![image](https://user-images.githubusercontent.com/86472107/186556094-d3e96a3f-2f4f-4c8f-9f77-d06e713996cd.png)  
![image](https://user-images.githubusercontent.com/86472107/186556077-09482f33-56d2-46ab-a671-33e251d264f5.png)  

#### DRAM 구조
![image](https://user-images.githubusercontent.com/86472107/186562990-6d2d01c1-c4d4-4bbf-8c07-09e6ffd24ecf.png)

## Near Memory Processing
Processing chip과 Memory chip 사이의 communication에서 시간/energy 소모가 커서 I/O(or processing unit)에서 processing하도록 설계  
![image](https://user-images.githubusercontent.com/86472107/186580495-f15ac4bb-2acf-4b6f-bf77-3e3a97c68a45.png)
### HBM, HMC
Logic Die에 NPU를 심어서 시간/energy/area 효율 ↑  
DRAM Die와 Controller를 연결하는 TSV(Through Silicon Via) 구조의 차이(Centralized vs Distributed)  
![image](https://user-images.githubusercontent.com/86472107/186581693-b78048d0-a140-4c77-877b-5207c062ee71.png)  
![image](https://user-images.githubusercontent.com/86472107/186583671-1b4aad95-d48d-4a51-8134-69270cd86b95.png)  
HBM의 round-robin 방식이 시간 더 빠름  

### DRAM Subsystem
![image](https://user-images.githubusercontent.com/86472107/186585438-b86045b7-9bc0-4593-be67-ef61f22a19b9.png)  
Channel: 메모리와 CPU 캐시 간 데이터 전달 통로, DIMM: DRAM 카드 모듈, Rank: DRAM의 앞/뒤 2개  
![image](https://user-images.githubusercontent.com/86472107/186585494-1276f6ab-c86b-43a3-bfae-8614397b55ca.png)  
Rank -> 8 chips, chip -> 8 banks
![image](https://user-images.githubusercontent.com/86472107/186585719-d5208464-a0ff-4b76-bbba-5a6b412b2cd8.png)
![image](https://user-images.githubusercontent.com/86472107/186585743-b7bd22bb-86b2-4658-8cb5-123c569275d0.png)
![image](https://user-images.githubusercontent.com/86472107/186585916-4977efb4-5ae5-4133-9854-884aa3f841d6.png)

#### FIMDRAM
Bank 2개 당 PCU를 배치  
![image](https://user-images.githubusercontent.com/86472107/186586476-bb906a33-2549-4d65-b7f7-c08324e2a491.png)



