by 연세대학교 최종현 교수님

# Weakly Supervised Learning
적은 수의 데이터로 학습  
### Inductive biases  
학습에 없었던 데이터에 대한 추론을 잘하기 위해 추가한 가정, regularizer와 같은 bias를 사용  
fitting보다는 generalization을 위해 bias를 추가  

■ bias-variance tradeoff
data에는 noise가 존재하기 때문에 high-complex 모델을 사용하면 overfit될 수 있음  
tarining error: model이 복잡할수록 작아짐, 데이터가 많을수록 커짐
true error(prediction error): model이 복잡해질수록 작아지다가 어느 순간 다시 커짐, 데이터가 많을수록 작아짐  

- Neural network architectures  
CNN(공간 관계), RNN(시간 관계), GNN  
- Hand-crafted regularizers  
L2, L1, Dropout, Data augmentation, Early stopping 등
- Structure of data(inter/intra-sample relationships)  
한 데이터 내부의 part간의 관계, gemoetric relationship 등을 cue로 사용  

### Unlabeled data
- Semi-supervised learning  
비슷한 시각적인 정보(색깔, 줄무늬 등)를 가진 unlabeled data를 추가  
![image](https://user-images.githubusercontent.com/86472107/180681317-4a840c58-812e-42d1-aae6-6c1f0e83a80b.png)
- Active learning  
labelling이 필요한 데이터 중 정보량이 많은 데이터를 선택  


# Continual Learning
## Lifelong learning
### NELL(Never Ending Language Learner)
매일매일 추가되는 web의 knowledge base(ontology) 학습  

### NEIL(Never Ending Image Learning)
Web image understanding problem  
시간이 흐르면서 추가되는 이미지들을 classification/detection 할 수 있도록  

## Class incremental learning
시간이 흐르면서 판별해야 하는 class가 늘어남
![image](https://user-images.githubusercontent.com/86472107/180707906-9ee0414e-4e99-420f-b883-a0e522529229.png)

※ Catastrophic forgetting: 새로운 task에 대한 학습을 하면 이전 학습한 내용을 잊어버리는 것  

### GDumb
Memory-based method  
![image](https://user-images.githubusercontent.com/86472107/180716117-ca35ad1e-2302-49eb-b33f-567c005437fc.png)  
- Greedy Balancing Sampler: data를 sampling해서 메모리에 저장(메모리가 다 차 있으면, 가장 많은 비율을 차지하는 class의 데이터를 랜덤으로 삭제)  
- Dumb Learner: sampling된 데이터로 학습  
![image](https://user-images.githubusercontent.com/86472107/180716094-f0cba160-a786-4b7f-8025-f8f93fcf4144.png)

#### Data Subsets Set-up
- Disjoint: task별로 해당 task에 대한 데이터만 training에 포함  
![image](https://user-images.githubusercontent.com/86472107/180899643-921a4bfc-51e1-43a5-905c-840f1cbbecd9.png)  
- Blurry: 첫 task부터 모든 class가 training에 포함  
![image](https://user-images.githubusercontent.com/86472107/180899696-63f16078-9920-4125-8963-a0363076c739.png)  

#### Sampling 방법
- Greedy balance sampler: 클래스별로 data 수가 같도록 sampling  
- Cumulative likelihood: class의 knowledge를 best preserving하도록 likelihood라는 metric을 사용  
  likelihood가 크면 전형적인 sample, 작으면 outlier -> likelihood가 작은 것부터 큰 것까지 모두 포함되도록 sampling  
![image](https://user-images.githubusercontent.com/86472107/180901554-5643c3ee-9582-4496-bdc8-683216a2e987.png)
- Classification uncertainty under transformations: sample에 transform을 가해서 sample에 추가  
![image](https://user-images.githubusercontent.com/86472107/180902298-e93e62a1-1efc-46db-ba11-b721cdd5c963.png)
- CLIB: sample-wise importance가 큰 sample들로 dataset 구성  
![image](https://user-images.githubusercontent.com/86472107/180904235-ecc878ef-ea15-422c-b2ae-1c1535114788.png)
