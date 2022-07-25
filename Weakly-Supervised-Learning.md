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


## Few-shot learning

## Semi-supervised learning

## Active learning
.................................................................................................................................................................................................................................................................................................................................................


# Continual Learning
## Life-long learning

## Class incremental learning

