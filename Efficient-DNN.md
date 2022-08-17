by 한양대학교 최정욱 교수님

### Challenges in DL
시간이 갈수록 model size, training time이 커지고 있음(Hyper-Scale AI)  
![image](https://user-images.githubusercontent.com/86472107/185010124-4c6702a5-9cec-4021-b4b7-4cd6f4a71599.png)
![image](https://user-images.githubusercontent.com/86472107/185010174-f1c07262-ebbc-4e98-9c24-f3c5540c777f.png)
반면, 메모리 capacity/bandwith는 빠르게 발전하지 못함  
![image](https://user-images.githubusercontent.com/86472107/185010442-2682d266-943c-4819-8f22-d91543103992.png)

#### In-Memory Computing
Memory 내에 혹은 가까이에 가속기를 배치해서 속도를 빠르게 하기도 함  
![image](https://user-images.githubusercontent.com/86472107/185012745-335e2eab-045f-447b-b64c-1db744363c86.png)

## Efficient DNN Computation
### Reduced Precision Computation
![image](https://user-images.githubusercontent.com/86472107/185015997-f5abaa7e-f8ba-4ba9-a254-3486b7ee8f28.png)

#### MAC Unit
![image](https://user-images.githubusercontent.com/86472107/185016373-121dfb31-ecb3-48b9-a12c-f934baa7f51f.png)

※ Bit 수가 적을수록 HW Energy/Area cost가 작음(Add-O(bit), Mult-O(bit^2))  
FP32 -> FP16으로 만들거나 quantization을 통해 int8로 만듦  
#### Logarithmic Quantization
Weight가 많이 분포하는 부분은 촘촘하게, 적게 분포하는 부분은 sparse하게 quantization하는 방법  
![image](https://user-images.githubusercontent.com/86472107/185017845-59a2eb72-1dcd-4664-9463-3c2a920187ad.png)

#### Non-Linear Quantization Table Lookup
weight의 분포가 대칭적이지 않을 수 있기 때문에 weight를 k-means 클러스터링해서 대표값을 뽑아 lookup table 구성  
-> 저장공간 save  
![image](https://user-images.githubusercontent.com/86472107/185018099-f707ef11-86ea-4fdd-b201-7250643986db.png)

### Pruning
안 중요한 weight를 없애 weight를 sparse하게 만드는 방법  
saliency(training error에 영향을 미치는 정도 등)를 계산해서 low-saliency weights를 삭제  
![image](https://user-images.githubusercontent.com/86472107/185018490-946856d9-5ff2-42f0-b8b3-65ed5ac5b929.png)

fine-grain 방식으로 pruning하면 HW efficiency가 좋지 않음
-> structured pruning(pruning rate는 작음)  
![image](https://user-images.githubusercontent.com/86472107/185019514-6fb79bc6-09fd-483a-b6a1-e77594ff5f13.png)

#### Activation Sparsity
Activation Function(ReLU)에 조작을 가해서 0이 되는 숫자를 늘려서 더 sparse하게 함  
-> Memory access, power consumption ↓  


### DNN Quantization
- PTQ(Post-Training Quantization): directly converts parameters and activations to reduced-precision  
![image](https://user-images.githubusercontent.com/86472107/185025909-8ad34e1b-327c-4848-a49a-a8dda7f69409.png)
scale: -|max| ~ +|max|로 scaling하게 되면 한쪽은 낭비되는 부분이 생길 수 있음  
-> threshold를 두어서 threshold 밖의 값들은 최소/최대값으로 매핑  
(threshold는 KL divergence로 scale 이전과 이후의 차이가 작은 값으로 선정)  
![image](https://user-images.githubusercontent.com/86472107/185026331-af541959-b32b-4cf1-8104-d4cb70fd803f.png)


- QAT(Quantization-Aware Training): explotis re-training to compensate quantization error  
시간, resource 많이 필요  
![image](https://user-images.githubusercontent.com/86472107/185025921-3c06f21c-0e51-41b6-bb11-7b6f4e606d66.png)



