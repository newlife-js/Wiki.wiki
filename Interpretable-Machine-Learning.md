## Interpretable Machine Learning
by [Christoph Molnar](https://christophm.github.io/interpretable-ml-book/)
(번역 : [TooTouch](https://tootouch.github.io/IML/introduction/))

### Interpretable Machine Learning의 중요성
 - 머신러닝 모델을 신뢰하지 못하는 이유: accuracy와 같은 단일 평가 지표는 현실문제에 사용하기에 불완전한 지표이기 때문
 - 예측만으로 문제를 해결할 수 없는 문제에 더 중요

### Taxonomy(분류)
**Intrinsic**: shallow decision tree와 같은 sparse 선형 모델과 같은 단순한 구조로 인해 해석 가능  
**Post Hoc**: 모델 학습 후 해석 방법 적용(Permutation Feature Importance)

### Scope of Interpretability
전체론적 해석가능성: Hyperplane과 같은 결과로 해석.. (3차원 이상은 인간의 상상범위 밖)  
모듈 수준에서 전체론적 해석가능성: 단일가중치로 해석(선형모델의 가중치)  
단일 예측치에 대한 지역적 해석가능성: 하나의 x로 예측  

### Evaluation of Interpretability
어플리케이션 수준: 전문적인 실제 사용자에 의해 평가받는 것  
인간 수준: 어플리케이션 수준을 단순화하여 전문가가 아닌 사용자가 평가하는 것
기능 수준: 모델의 클래스가 이미 인간 수준의 평가에서 평가된 경우(짧은 트리일수록 설명력이 높다 등)

### Interpretable Models
<kbd><img src="https://user-images.githubusercontent.com/86472107/155634970-c196d5f0-e653-4743-bf86-2647c15a2b43.png"/></kbd>

#### 1. Linear Regression
- 가중치들과 특성값의 곱으로 예측값에 대한 기여도를 설명
- 비선형성이나 교호작용이 많은 경우에는 적절치 못함
- 선형성은 설명을 더 일반적이고 간단하게 만듦

* 너무 많은 특성들이 존재할 경우에는 선형 모델로 학습할 수 없음. -> sparsity를 적용
##### 1) Lasso: 큰 가중치 합에 페널티를 부과해, 많은 특성들의 가중치들을 0으로 만드는 정규화 방법
##### 2) 전처리
 - 전문적인 지식을 이용해 **수동적으로 특성 선택**
 - 특성과 목표값 간의 **상관관계가 임계값을 넘는 경우 선택**(특성이 서로 독립적이라고 가정)
##### 3) 단계적(step-wise)
 - Forward Selection: 특성 하나로부터 시작해서, 가장 좋은 모델을 만드는 특성들을 하나씩 추가
 - Backward Selection: 모든 특성을 넣은 모델로부터 시작해서, 가장 좋은 모델을 만들도록 특성을 하나씩 제거


