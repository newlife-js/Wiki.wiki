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

#### Data Parallelism
각각의 GPU가 동일한 weight를 가진 model을 각각 가지고 있음  
다른 학습데이터를 사용하여 weight update함  
각 weight를 average하여 갖도록 함  

#### Parallel 방법
![image](https://user-images.githubusercontent.com/86472107/183803126-e11c7440-1203-44ef-a36f-b704d119018c.png)  
- All reduce: 다른 mini-batch로부터 나온 weight를 더해서 global weight를 업데이트(Data Parallel)  
![image](https://user-images.githubusercontent.com/86472107/183802238-4360e0fc-b05c-4e74-bc31-af95fd489714.png)  
- All gather: 다른 종류의 weight들을 concat하여 사용(Model Parallel)  
![image](https://user-images.githubusercontent.com/86472107/183802362-ba958aa2-97dc-411d-a31c-c6334167a06b.png)  
- Pipe Parallelism  
![image](https://user-images.githubusercontent.com/86472107/183803244-aa2c6d4a-9762-4d8c-b954-dc0add519756.png)
