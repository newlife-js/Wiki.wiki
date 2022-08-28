by 서울대학교 유승주 교수님

# NN Efficiency
## BERT
### BERT size 계산하기
Computation, Dimension, Model size  
![image](https://user-images.githubusercontent.com/86472107/183786613-4a634b78-760f-4d46-a70e-99b127f7d49f.png)  
![image](https://user-images.githubusercontent.com/86472107/183787515-885553a7-3b94-4785-9bdf-839067602241.png)  

#### Sparsely Gated Mixture of Experts
FFN 모델 크기를 키워서 accuracy 높이는 방법  
input에 따라서 다른 Expert를 택해서(gating) input 별로 다른 FFN을 타도록 설계  
약 2000개의 FFN으로 구성, input별로 1~2 개 정도의 FFN만 돌리므로 연산은 많아지지 않고 모델 사이즈만 커짐  
![image](https://user-images.githubusercontent.com/86472107/183787156-8f5f7d14-58d6-456e-9e27-b2f505e8007a.png)  
![image](https://user-images.githubusercontent.com/86472107/183787172-616890f5-074d-40b4-a661-edb09bf17d0a.png)

※ Model size가 클수록 quality가 좋음  
(모델 size가 크면 sample도 적게 필요)  
![image](https://user-images.githubusercontent.com/86472107/183787344-32816a45-8eef-4d5c-8dc9-cdb4808474b4.png)  
-> 1.6T까지 size를 키움  

### self-supervised learning
데이터를 레이블링하는 데 많은 비용이 들기 때문에 self-supervised learning하는 방법을 찾게 됨  
self-supervised learning으로 pre-training을 진행한 후에, labeling된 적은 수의 data로 fine-tuning할 수 있음  
- Contrastive Predictive Coding  
![image](https://user-images.githubusercontent.com/86472107/183788625-80311771-410f-4496-a14e-b1233e442e1e.png)  
CNN에도 적용해서(image의 일부분으로부터 feature를 뽑아서 나머지 부분을 예측하도록 학습 -> feature extractor를 학습할 수 있음)  
![image](https://user-images.githubusercontent.com/86472107/183788706-81ae1f1c-d4a6-4dc3-af3d-adf89a3d0378.png)  
- Contrastive learning of visual representations  
Transformation을 가해도 similarity를 크게 갖도록 학습  
batch 내의 다른 데이터들은 negative sampling으로 사용하여 학습  
![image](https://user-images.githubusercontent.com/86472107/183788916-108930e6-3482-4cd3-9f6b-3ad4d43fd1f3.png)  
![image](https://user-images.githubusercontent.com/86472107/183788929-eecd6b92-24e5-4217-bc1a-87f1eb21f501.png)
■ BYOL(Bootstrap Your Own Latent)  
![image](https://user-images.githubusercontent.com/86472107/183791211-2f1d5377-4004-4f18-a00e-771f47aa894c.png)
■ Barlow Twins  
latent vector의 각 element의 batch-wise vector의 correlation이 크게 되도록 latent vector representation을 학습  
![image](https://user-images.githubusercontent.com/86472107/183797976-7c0b7752-9f1d-4890-908d-b7f2801d1397.png)

- Self-Supervised Vision Transformer(SiT)  
![image](https://user-images.githubusercontent.com/86472107/183798384-074e9af8-0fda-47f2-805a-cf505b6a18b8.png)

## Memory Capacity Problems
학습할 때는 중간 activation layer 모두 저장해야 하기 때문에 큰 memory가 필요  

※ Adam의 경우 momentum과 variance of the gradients 모두 가지고 있어야 함.  
정교한 정보(precision)를 가지고 update해야 함(32bit).  
1.5 Billion parameters -> 24GB 필요  

### Activation Checkpointing
모든 activation layer를 저장하지 않고, N개마다 한 번 저장하고  
backward pass에서 activation을 다시 계산하여 weight update  
계산량은 많아지지만 batch size는 키울 수 있음  
![image](https://user-images.githubusercontent.com/86472107/183800445-14e9b803-ecd7-43a5-a66e-2c88f77ba926.png)  

### Transferring Activation between GPU and CPU Memory(vDNN, ZeRO-Offload)
activation을 CPU Memory저장해 놓았다가 backward pass 중에 fetch해서 사용  

### 3D Parallelism
1T 이상의 model을 학습하기 위해서는 많은 gpu의 병렬 계산이 필요  
![image](https://user-images.githubusercontent.com/86472107/183801762-f71d99c2-d348-4b82-bb27-cef09e8a9115.png)

![image](https://user-images.githubusercontent.com/86472107/183803126-e11c7440-1203-44ef-a36f-b704d119018c.png)  

#### Data Parallelism
각각의 GPU가 동일한 weight를 가진 model을 각각 가지고 있음  
다른 학습데이터를 사용하여 weight update함  
각 weight를 average하여 갖도록 함  
- All reduce: 다른 mini-batch로부터 나온 weight를 더해서 global weight를 업데이트(Data Parallel)  
![image](https://user-images.githubusercontent.com/86472107/183802238-4360e0fc-b05c-4e74-bc31-af95fd489714.png)  
#### Model Parallelism
모델의 사이즈가 커서 weight들을 모두 갖고있을 수 없을 때 1 layer에 여러 GPU가 할당되어 연산  
다음 layer를 계산하기 위해서는 이전 activation 모두가 필요하므로 GPU간 activation transfer가 필요  
weight transfer보다 activation transfer가 훨씬 overhead가 큼(느림)  
-> GPU node간 통신은 하지 않고, node 내부의 GPU간 통신(intra GPU node communication, NVLINK 등)만 하도록 model parallelism 구성   

- All gather: 다른 종류의 weight들을 concat하여 사용(Model Parallel)  
![image](https://user-images.githubusercontent.com/86472107/183802362-ba958aa2-97dc-411d-a31c-c6334167a06b.png)  

#### Pipe Parallelism  
![image](https://user-images.githubusercontent.com/86472107/187077417-086f524d-bce7-4783-9ace-3fed1dc8df0a.png)

#### Model State
Adam Optimizer를 사용하면 weight를 update하기 위해 model state(momentum과 variance)를 저장하기 위한 추가 메모리가 필요함  
성능을 위해서 momentum과 variance는 high-precision(fp32)을 가져야 함  
![image](https://user-images.githubusercontent.com/86472107/187077567-fa29d48b-ad16-4ba4-915d-1ba28d31d9d2.png)

### ZeRO-DP(Zero Redundancy Optimizer-Data Parallelism)
Layer별로 GPU가 weight를 나눠서 가지고 있다가 layer 시작하기 직전에만 all gather로 모아서 연산하고 바로 버림  
![image](https://user-images.githubusercontent.com/86472107/187077913-4387b710-2934-4028-afc4-257423fb7195.png)  
![image](https://user-images.githubusercontent.com/86472107/183817659-80845683-6452-4608-93dd-1aa63255f3bc.png)  
![image](https://user-images.githubusercontent.com/86472107/183817625-c105ea49-9e3f-4887-9106-80df5cdecef2.png)  
![image](https://user-images.githubusercontent.com/86472107/183817691-2a6fc47b-8835-498c-baf4-110dd628a065.png)  

### ZeRO-Offload
Optimizer states are kept in CPU memory for the entire training  
backward에서 계산된 gradient를 CPU가 받아서 weight update 후 다시 GPU로 넘김  
![image](https://user-images.githubusercontent.com/86472107/183818397-2f31f455-6424-4de5-8036-8850a78a133d.png)  

### Zero Infinity
Flash메모리 등 가용한 모든 메모리 사용  
![image](https://user-images.githubusercontent.com/86472107/183819149-1589a68b-7c7d-4781-baf2-4cbce198f006.png)

# Recommender system
### Prod2Vec
Word2Vec과 같은 방식으로 상품을 embedding  
![image](https://user-images.githubusercontent.com/86472107/183820154-802be8a2-19a5-40a2-80cc-ae6c316b88b6.png)

### Youtube
![image](https://user-images.githubusercontent.com/86472107/183821264-dcb99712-5321-425d-bbae-5505edb90f93.png)

### Memory Problems
![image](https://user-images.githubusercontent.com/86472107/183821306-20fe1164-2395-44f4-ae67-47742b456397.png)
Sparse feature: user가 본 영상 정보, 검색 정보 등 -> embedding table이 큼  
Dense feature: user profile 등  

***
# NPU and Server Architecture
### NN Accelerator
CPU는 보통 느리고 power를 많이 사용  
-> 특정 task(matrix multiplication 등)에 최적화된 highly tuned processor를 설계한 것   
최대한 메모리 접근은 줄이고(데이터 재사용), 불필요한 연산은 줄이고(zero-skipping), 메모리 사용량 줄이고(low precision, quantization, weight-pruning) 

※ Convolution도 Matrix Multiplication이다.  
![image](https://user-images.githubusercontent.com/86472107/184046167-c6efb89a-a116-402d-b3c8-1507f0f8425f.png)  
- BLAS: matrix multiplication을 위한 library  
- cuBLAS(BLAS in CUDA)  
convolution을 matrix multiplication으로 하면 아래와 같이 중복되는 element가 많이 생김(memory-inefficient)  
![image](https://user-images.githubusercontent.com/86472107/184046370-ca927160-2662-4a5f-8a8d-cb2717a8e8c9.png)
cuBLAS는 중복된 형태 그대로를 DRAM에 가지고 있지만, cuDNN은 원본 그대로로 가지고 있다가 Cache로 넘기기 때문에 더 memory-efficient  
![image](https://user-images.githubusercontent.com/86472107/184046421-36ebeff1-5b14-4f8d-b10b-03947596cde1.png)  

### Systolic Array Matrix Multiplication
![image](https://user-images.githubusercontent.com/86472107/184046570-fea0db25-18db-44d1-a5ec-07249e2bf747.png)  
가로로는 input이 들어가고, 세로로는 partial sum이 들어옴(matrix 하나는 cell에 저장되어 있고)  
![image](https://user-images.githubusercontent.com/86472107/184046661-1addf816-1768-4354-a485-f9d2cebc0dbb.png)
![image](https://user-images.githubusercontent.com/86472107/184046696-06201be8-06f5-4da0-9297-dd90e3c2ae4a.png)

※ 2D Convolution을 1D convolution의 concat으로 생각하고 Hardware로 2D convolution을 구현  
![image](https://user-images.githubusercontent.com/86472107/184046887-7f864e1e-ee05-42a0-ab79-af2098a3de9d.png)

### Memory Bandwidth
matrix의 weights들은 한번만 쓰고 버리기 때문에 메모리 접근 횟수가 많음  
-> batch 처리를 통해 matrix를 재사용하도록 함  
DRAM으로는 bandwidth 감당이 되지 않아 HBM(High-Bandwidth Memory)를 쓰게 됨  

#### TPU
![image](https://user-images.githubusercontent.com/86472107/184047423-67f590c5-b561-4b02-a185-f5612970c3c8.png)
![image](https://user-images.githubusercontent.com/86472107/184047606-1bf0bf61-fbe4-45d0-a042-4d75901c0c49.png)

※ TPUv4i에서는 기존의 128x128 scalar product의 systolic array를 32x32-4x4 dot product로 바꿔서 chip 면적과 power 소모량을 줄임  
![image](https://user-images.githubusercontent.com/86472107/184048380-b930f049-e3e3-4612-9779-053876f3c260.png)

### NVIDIA Tensor core
NVIDIA Tensor core는 정해진 규격의 빠른 matrix multiplication 연산을 제공  
![image](https://user-images.githubusercontent.com/86472107/184056691-fd25c5c7-b8c5-4cf4-9f40-0977d23a8673.png)  
Precision을 낮추면 해당 연산을 더 빠르게(throughput이 크게) 수행  
16bit -> 8bit -> 4bit  
![image](https://user-images.githubusercontent.com/86472107/184056870-576d81d0-6524-4a24-8f9c-bca0de1b56a6.png)  
![image](https://user-images.githubusercontent.com/86472107/184056935-994ed837-276c-4987-a0a6-f640a661b292.png)

※ Zero Skipping: weight가 0인 element는 연산을 하지 않도록 해서 속도를 높임  
![image](https://user-images.githubusercontent.com/86472107/184057036-ce51535f-4762-432b-a8e7-342795e13199.png)  

※ Weight Pruning: 불필요한 weight를 0으로 만들어서 sparsity를 높임  
accuracy는 낮아져도 속도를 높일 수 있음  
![image](https://user-images.githubusercontent.com/86472107/184058560-5da8bd17-f689-4ade-aa17-3f18eafcf81e.png)

***
# Neural Rendering
3D object/scene을 빠르게 rendering하기 위한 기술  

### Neural Radiance Field(NeRF)
Learn the implicit representation of the given scene  
5D(position, direction) input으로 Rendering(color, density)을 출력하는 MLP를 학습  
ray별로 sampling을 해 MLP에 넣어서 volume rendering하고 loss를 구해 back propagation  
ray의 sample마다 구해진 color의 weighted sum이 최종 rendering image가 됨  
weight는 transmittance(survival probability: 앞 sample point에 의해 가려지지 않을 확률)와 opacity(surface일 확률)의 곱으로 계산  
![image](https://user-images.githubusercontent.com/86472107/184066770-e25677f1-e86e-4545-b4bf-f05d46266847.png)  
![image](https://user-images.githubusercontent.com/86472107/184067495-ec653d37-d238-43e5-93bf-7b4e341ffa2f.png)  
high computation cost로 real-time application으로 사용하긴 힘들었음..  
![image](https://user-images.githubusercontent.com/86472107/184068548-a75d614f-06d0-4244-8c14-9fbe78030da5.png)

#### PlenOctree
&sigma;(density)와 k(Spherical Harmonics의 9 coefficients)를 계산하는 NeRF 방식의 MLP를 학습  
Voxel grid별로 sampling한 point에 대해 MLP에 입력시켜 voxel grid representation을 계산  
L2 loss를 통해서 back propagation하여 voxel grid를 fine-tuning  
(solid한 particle이 있는 voxel grid만 남기는 filtering 과정이 중간에 포함되어 있음)  
![image](https://user-images.githubusercontent.com/86472107/187080410-c98d81d6-7524-4112-8b9e-a7336b2ebbea.png)  

#### Plenoxel
PlenOctree의 density와 SH coefficient를 구하는 MLP를 학습하는 과정을 생략  
voxel grid representation을 randomly initialize하고 PlenOctree의 fine-tuning 과정과 같은 방식으로 parameter를 update함  
![image](https://user-images.githubusercontent.com/86472107/187080574-04c64559-e299-4a76-bb2c-40b2619c3d61.png)

