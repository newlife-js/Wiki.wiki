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

- Symmetric Multiprocessors(SMP) vs Distributed Shared Memory(DSM, NUMA)  
![image](https://user-images.githubusercontent.com/86472107/184268151-e28c5609-6bc7-4fc6-b6ca-e20a13e04ac1.png)

- CPU의 Device Driver의 역할  
GPU에서 접근 가능한 메모리에 information(code)을 translate,  
GPU가 연산하도록 신호 보냄  

- GPU는 많은 Core(SIMT: single-instruction multiple-thread)로 이루어짐  
NVIDIA에서는 streaming multiprocessors(SM), AMD에서는 computing units으로 부름  
각 코어는 수천개의 thread를 돌림  
![image](https://user-images.githubusercontent.com/86472107/184271213-db8a052f-aa56-445a-a889-0e85f9d229e6.png)

※ Thread: 개별적인 register set을 가지고 연산을 함  
여러 Thread가 하나의 Block으로 묶임  
여러 Block은 하나의 Grid로 묶임  

### CUDA coding
#### Function
host(system processor) function은 __host__로 declare, GPU function은 __device__로 declare함  

- function call syntax  
![image](https://user-images.githubusercontent.com/86472107/184274996-08c8b00c-6404-481c-8d3a-9e19ae5227b3.png)  
dimGrid: Block이 어떤 dimensionality로 이루어져 있는지  
dimBlock: Thread가 어떤 dimensionality로 이루어져 있는지  
예시)  
![image](https://user-images.githubusercontent.com/86472107/184275073-8385675e-ea8a-4dc5-8557-c56798c9d6bf.png)  
여기서 각 dimensionality는 (nblocks, 1, 1) (256, 1, 1) 이라고 보면 됨  
![image](https://user-images.githubusercontent.com/86472107/184275197-c0671a1d-a128-4890-a8b0-ab3cdb7c05f8.png)  
1개 Thread Block = 16 Warp(32 thread) = 512 Thread  
16 Block * 512 Thread/Block -> 2^13(8192) Thread  
HW 구성을 보고 특성에 맞게 적정 thread 수, block 수를 고려하여 cuda coding을 함  

### History of GPU
![image](https://user-images.githubusercontent.com/86472107/184277473-faab77c3-2bf5-4828-b3c8-6214af190c77.png)  
![image](https://user-images.githubusercontent.com/86472107/184278025-d4746e29-8f0a-4a9b-ba31-6007593a8e5a.png)  
![image](https://user-images.githubusercontent.com/86472107/184278053-e0930dbb-819a-42db-9956-9effc4f480df.png)

## GPGPU(General-Purpose computing on GPU)
컴퓨터 그래픽이 아닌 일반 연산에 GPU를 사용(CUDA, OpenCL 등)  
![image](https://user-images.githubusercontent.com/86472107/184278589-f811fe17-e670-417d-8d08-516cb21c3e5e.png)

### CUDA(Compute Unified Device Architecture)
GPU(device)를 CPU(host) program의 Accelerator로 활용
![image](https://user-images.githubusercontent.com/86472107/184279040-dcf5e975-b8fe-42c5-b806-ddb35553bb24.png)

### CUDA Programming Language
![image](https://user-images.githubusercontent.com/86472107/184279211-92363a03-fc89-4581-abd2-087b8cdefde9.png)
