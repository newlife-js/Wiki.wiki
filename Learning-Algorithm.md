by 서울대학교 문태섭 교수님

### Supervised learning의 한계
- requires LARGE training data in BATCH  
하지만 현실에서는 데이터의 특성(분포)이 계속 변함, target task도 계속 많아지고 어려워지지만 학습 데이터는 적음  
![image](https://user-images.githubusercontent.com/86472107/180106115-4f40ab93-819d-46fc-8c1b-92b347f38ea1.png)  
- DL models are EXTREMELY complex  
모델들이 critical decisions(의학 진단, 자율 주행)을 내리는 경우가 많아 설명할 수 있는 게 중요함  
unfair bias를 갖게 되는 경우도 많음  

# Adaptive Machine Learning(AML)
### Related Problems
- Multi Task Learning  
다양한 task에 대해서 한 번에 학습(새로운 task에 대해서는 no)  
![image](https://user-images.githubusercontent.com/86472107/180107157-a4b3b8ec-2f0a-4bb4-ab0c-d9359d189a51.png)
- Transfer Learning  
새로운 task에 대해 학습(overcome forgetting에 대해서는 no, only forward transfer)  
![image](https://user-images.githubusercontent.com/86472107/180107172-5674108c-78d1-49da-bdae-e6aca8e3de61.png)
- Domain Adaptation  
![image](https://user-images.githubusercontent.com/86472107/184521985-9adc1e8f-0345-411c-a810-05bd9ef6d8c0.png)

## Continual(Lifelong) Learning
Multi-task & Sequential learning  
새로운 테스트 데이터(good forward transfer)와 이전 데이터(overcome catastrophic forgetting) 모두 잘 처리해야 함  
![image](https://user-images.githubusercontent.com/86472107/180106561-f838c09f-09c5-45a0-885e-2009b6f8fa0d.png)  

- Task-incremental learning(Task-IL): 어떤 task인지 주어졌을 때 0/1 판별  
- Domain-incremental learning(Domain-IL): 어떤 task인지 주어지지 않고 0/1 중에 하나만 고르도록  
- Class-incremental learning(Class-IL): 모든 task에 속하는 class(0~9) 판별  
![image](https://user-images.githubusercontent.com/86472107/180108132-f3f2244e-39af-4504-b998-058d5386d712.png)

#### Plasticity-Stability Dilemma
- Plasticity(forward transfer): 새로운 task를 학습하기 위해 parameter가 잘 변경되어야(plastic) 함  
- Stability(overcome catastrophic forgetting): fine-tuning이 이전 데이터에 대해서도 잘 작동(not forget)해야 함  

#### Additional requirements
- scalable(task 종류가 많아질 수 있음)
- positive backward transfer(이미 학습한 task가 들어왔을 때 더 빠르게 학습)
- learn without task label(task boundary가 주어지지 않은 경우에도 잘 작동)

#### Common approach
- Regularization: identify important weights for each task
- Parameter isolation: expand the network for a new task
- Memory replay: store and generate past task data
![image](https://user-images.githubusercontent.com/86472107/180108976-92ffd54c-aa75-4a28-aaaf-c7c771b78861.png)

### Regularization-based
Identify which nodes/weights are important for each task  
Put high regularization to the important nodes/weights  
Mainly focus on the stability  
![image](https://user-images.githubusercontent.com/86472107/180110964-176e025c-d6dc-4ab4-bc00-ec284a1738d1.png)

#### Elastic Weight Consolidation(EWC)
- single task case  
![image](https://user-images.githubusercontent.com/86472107/180112124-9f25d24a-21bf-4169-ad5a-7d5f0c71325f.png)  
p(&theta;|D) = p(D|&theta;)P(&theta;) / p(D),   p(D)는 control할 수 없음..  
-> two tasks  
task1 학습하고 난 정보를 prior로(regularizer로) 사용  
![image](https://user-images.githubusercontent.com/86472107/180112070-7a037189-a40d-462f-b6ae-bfc9ef1cbb44.png)

■ Laplace Approximation  
p(&theta;|D)을 Gaussian distribution으로 근사(최빈값을 mean으로, covariance는 Fisher Information Matrix로 구함)  
![image](https://user-images.githubusercontent.com/86472107/180113679-383384c0-7f4b-4179-a69a-a3af240ea6e5.png)
![image](https://user-images.githubusercontent.com/86472107/180114279-e5029128-d46f-4a56-8114-0c1e49e75bbc.png)  
![image](https://user-images.githubusercontent.com/86472107/180115344-8756184b-d6de-4f2c-b7a5-35bb6cc4cd8f.png)

※ Synaptic Intelligence(SI)  
![image](https://user-images.githubusercontent.com/86472107/180116889-10c7cfef-e70a-4f47-973c-ecf5aa0fa039.png)

#### Variational Continual Learning(VCL)
EWC처럼 &theta;의 point estimate를 구하는 것이 아니라, &theta;의 distribution(q_t)을 구함  
![image](https://user-images.githubusercontent.com/86472107/180118847-ce9a45db-ef79-4724-9652-8550368e74f0.png)  
Use a tractable distibution q_t(&theta;) to approximate p(&theta;|D_1:t)  
Maximize ELBO(Evidence Lower Bound)  
![image](https://user-images.githubusercontent.com/86472107/180119385-bf3162af-c2a0-4dc7-845e-ef546a26c5ef.png)  
![image](https://user-images.githubusercontent.com/86472107/180120426-e76b2a3c-72b9-4500-aed2-3fc300a9557d.png)

#### Adaptive Group Sparsity based CL(AGS-CL)
Node-based importance measure & regularization  
Node-level regularizations based on group sparse norms  
![image](https://user-images.githubusercontent.com/86472107/180121634-b5ad91b6-94e5-4d93-84f9-492a3402eea8.png)
node-level이기 때문에 weight-level보다 적은 regularization parameters만 사용  

### Replay Memory-based
#### Gradient episodic memory(GEM)
task당 적은 수의 sample들을 메모리(M)에 저장  
![image](https://user-images.githubusercontent.com/86472107/180123107-4b1e98f3-3d8f-4275-b651-ee87c006ab64.png)  
![image](https://user-images.githubusercontent.com/86472107/180123280-b2700fd1-65dc-4d98-a747-89f24b35f33c.png)  
g^&tilde;: 새로 들어온 task 데이터에서의 gradient / g_k: 이전 task 데이터에서의 gradient -> 내적이 0보다 크도록(방향이 비슷하도록)  
![image](https://user-images.githubusercontent.com/86472107/180123398-008be53e-7a8d-4820-8298-6f80e48448fd.png)  

※ GEM은 연산과 메모리 cost가 큼

#### Averaged GEM(A-GEM)
지나간 task들의 평균 episodic memory loss를 constraint로 사용  
![image](https://user-images.githubusercontent.com/86472107/180130870-3bbe6acf-d62a-4dd9-85c2-e6c420d64786.png)  
-> GEM보다 훨씬 좋은 연산/메모리 efficiency  

※ (A-)GEM은 데이터 자체가 아니라 데이터의 loss의 gradient를 사용하기 때문에 actual data의 정보를 저장하는 효용이 떨어짐  

#### Experience Replay(ER)
Directly train on the examples stored in a memory  
새로운 데이터 batch(g)만큼을 memory로부터 batch(g_ref)를 뽑아서(doubled minibatch) gradient를 구해서 parameter update  
![image](https://user-images.githubusercontent.com/86472107/180131550-a6f93686-9c6b-4f00-81d0-2bdb30aec493.png)  

### Parameter Isolation-based
regularization, memory-based는 fixed model capacity(memory size)만을 고려  
새로운 task에는 추가적인 neural resources를 할당  

#### Progressive Neural Networks(PNN)
기존의 NN(column)은 freeze하고, 새로운 NN을 확장하여 과거 column으로부터 hidden activation을 받음  
![image](https://user-images.githubusercontent.com/86472107/180132499-a26b2a16-9e7b-43d1-af83-e300884f84b7.png)

※ task가 커지면 model도 너무 커짐  

#### Dynamically Expandable Networks(DEN)
필요할 때만 NN을 확장(selectively utilize prior knowledge)  
기존의 NN으로 새로운 task에 대해 학습을 해보고,  
loss가 기준 이상 크면 node를 추가한 후 다시 학습   
이전 step에서의 파라미터와 비슷한 지를 확인해서 split&duplicate 과정도 거침  
![image](https://user-images.githubusercontent.com/86472107/180133076-589615ed-7599-4854-9d90-7a159cfc8e64.png)  
![image](https://user-images.githubusercontent.com/86472107/180133099-a3813a0e-cca6-43f3-b601-4f03f44cd091.png)  
![image](https://user-images.githubusercontent.com/86472107/180133270-0ea4dde8-a4ad-4804-8f4a-f29fb9b2ef39.png)  

#### Piggyback
task별로 다른 binary mask를 학습해서 task마다 적용하도록  
![image](https://user-images.githubusercontent.com/86472107/180134368-d1a6b4d1-64a1-438d-836a-7756229d5237.png)

#### Compacting, Picking and Growing(CPG)
DEN과 Piggyback을 합침  
- compacting: model을 압축  
![image](https://user-images.githubusercontent.com/86472107/180135624-248b5b63-09c9-4f64-9b7f-93bd0ca792c3.png)
- picking: 새로운 task에 대해서 binary mask를 학습  
새로운 task에 필요한 parameter는 기존 parameter에서 masking된 부분에 채워 넣고, 공통으로 사용할 parameter는 같이 사용  
![image](https://user-images.githubusercontent.com/86472107/180135931-5b43d016-c59a-48a4-848a-af4a9c118e9d.png)
- growing: 필요할 때 model capacity를 늘림  
![image](https://user-images.githubusercontent.com/86472107/180136073-65af0040-e5bd-4c3e-83d8-6b0fa3640eca.png)


## Meta Learning
새로운 task가 들어왔을 때 적은 데이터로도 빠르게 학습할 수 있도록  
![image](https://user-images.githubusercontent.com/86472107/180106854-11d4f483-c038-4902-a478-333057529208.png)

여러 task들 간에 shared structure(유사성)가 있다고 가정  
![image](https://user-images.githubusercontent.com/86472107/180337788-9c7f75b8-97b7-47e9-a367-9be480e7ed1b.png)  
p(T): Task들의 distribution  

■ 문제 정의: 적은 training samples로부터 test samples를 예측  
예) Few-shot classification  
여러 task에 대한 training/test dataset을 포함하는 Meta-training dataset이 존재  
![image](https://user-images.githubusercontent.com/86472107/180339289-fce380f2-c5af-4a26-ad2a-e59c7e01d3f0.png)

### Model-based
![image](https://user-images.githubusercontent.com/86472107/180340538-48ee4a60-45f2-4e49-b5b9-d829d15fcfcc.png)  
task distribution에 대해 loss function이 가장 작아지는 model(f)을 구하는 것

#### Memory-Augmented Neural Networks(MANN)
Omniglot 데이터셋 사용(5-way, 10-shot -> episode당 50 samples)  
##### Neural Turing Machine(NTM)
![image](https://user-images.githubusercontent.com/86472107/180345126-e6adc268-aec2-40bb-b9dc-c207376a4df7.png)  
Memory에 저장된 값들과 controller key의 cosine similarity softmax 확률을 weight로 사용하여 read  
가장 적게 쓰이는(LRUA) 메모리 위치에 업데이트  
![image](https://user-images.githubusercontent.com/86472107/180345876-cc83e147-2acf-4b72-bfd1-2f628cc543ca.png)  
![image](https://user-images.githubusercontent.com/86472107/180346266-eb56de93-2baf-4117-8ddf-d4ea6b5baba6.png)  
controller로는 LSTM을 사용하여 set이 아닌 연속된 데이터를 input으로 받음  
x에 대한 label(y)은 1씩 offset으로 시간차를 주고 input으로 넣어줌(정답인지 아닌지를 다음 LSTM cell에서 정보를 저장)    

#### Simple Neural Attentive Meta-Learner(SNAIL)  
![image](https://user-images.githubusercontent.com/86472107/180348276-0b347f72-405f-45cf-8560-eaf236952203.png)

#### Conditional Neural Processes(CNP)
MANN과 SNAIL은 input을 sequence로 받기 때문에 input의 순서가 영향을 미침  
-> set 형태로 input을 줌  
![image](https://user-images.githubusercontent.com/86472107/180349344-b2f77b49-c673-4692-860f-5f0ea1080864.png)  
embedding function과 classifier를 학습  
![image](https://user-images.githubusercontent.com/86472107/180349423-de26d27c-8ae5-44c3-9288-75502e72ddf9.png)


### Optimization-based
pre-trained model에 fine-tuning을 해서 adaptation하는 방법  
#### Model-Agnostic Meta-Learning(MAML)
![image](https://user-images.githubusercontent.com/86472107/180351902-848130a1-1241-4224-a1e6-6847a73f8364.png)  
few shot만으로도 initial &theta;를 찾을 수 있도록 여러 task의 파라미터로 gradient descent update를 해 줌  
initial &theta;를 잘 찾아 놓으면 adaptation이 쉬워짐  
![image](https://user-images.githubusercontent.com/86472107/180352272-a21a40a7-19b6-4f87-a8f9-f29d5c17437d.png)  
![image](https://user-images.githubusercontent.com/86472107/180354365-57e69e0a-2462-43cf-85ad-749f437eaf69.png)  

※ First Order MAML(FOMAML): backward pass의 Hessian matrix를 0으로 해서 연산을 간편화해 근사  

### Metric-based
second-order optimization 없이 학습하기 위해 non-parameteric learners를 사용  
meta-test에서는 K-NN과 같은 non-parameteric method를 사용 / meta-train에서는 parameteric method 사용  

#### Matching Networks
![image](https://user-images.githubusercontent.com/86472107/180365874-14447be3-c17c-4fba-86c4-cdb599632018.png)  
![image](https://user-images.githubusercontent.com/86472107/180366008-d1a3f661-cc78-4713-b1ce-6fdca2815025.png)  
![image](https://user-images.githubusercontent.com/86472107/180366052-7f4b5217-0883-47d7-881f-0393b9fe2e3c.png)  

#### Prototypical Njetworks
![image](https://user-images.githubusercontent.com/86472107/180367991-00bd950b-90bc-4be6-9fdc-3987397e0d3e.png)  
Euclian distance로 prototype과 test data의 차이를 계산  


