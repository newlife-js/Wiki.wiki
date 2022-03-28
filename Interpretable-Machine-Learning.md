# Interpretable Machine Learning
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

***
## Interpretable Models
<kbd><img src="https://user-images.githubusercontent.com/86472107/155634970-c196d5f0-e653-4743-bf86-2647c15a2b43.png"/></kbd>

<br/>

### 1. Linear Regression
- 가중치들과 feature값의 곱으로 예측값에 대한 기여도를 설명
- 비선형성이나 교호작용이 많은 경우에는 적절치 못함
- 선형성은 설명을 더 일반적이고 간단하게 만듦

■ 너무 많은 feature들이 존재할 경우에는 선형 모델로 학습할 수 없음. -> sparsity를 적용
##### 1) Lasso: 큰 가중치 합에 페널티를 부과해, 많은 feature들의 가중치들을 0으로 만드는 정규화 방법
##### 2) 전처리
 - 전문적인 지식을 이용해 **수동적으로 feature 선택**
 - feature과 목표값 간의 **상관관계가 임계값을 넘는 경우 선택**(feature이 서로 독립적이라고 가정)
##### 3) 단계적(step-wise)
 - Forward Selection: feature 하나로부터 시작해서, 가장 좋은 모델을 만드는 feature들을 하나씩 추가
 - Backward Selection: 모든 feature를 넣은 모델로부터 시작해서, 가장 좋은 모델을 만들도록 feature를 하나씩 제거

##### 장점: 많은 분야에서 사용되기 때문에 높은 수준의 경험과 전문지식이 있고, 최적의 가중치를 확실히 알 수 있음.
##### 단점: 오직 선형 관계만 나타낼 수 있음(비선형성/교호작용 x)

<br/>

### 2. Logistic Regression
 - feature들의 선형결합에 로지스틱함수를 적용  
<kbd><img src="https://user-images.githubusercontent.com/86472107/155637748-130851ff-9b00-4316-aa0d-1ad6b199faa8.png"/></kbd>
 - 가중치 대신 odds ratio로 해석함  
<kbd><img src="https://user-images.githubusercontent.com/86472107/155637959-9883e4cb-65c6-477f-a926-2ab6327017ee.png"/></kbd>

##### 장점: 선형 회귀의 장점과 같음 + 확률값을 얻을 수 있음
##### 단점: 교호작용 x, 하나의 feature가 두 클래스로 완전히 분리한다면 학습되지 않음

<br/>

### 3. GLM(Generalized Linear Model), GAM(Generalized Additive Model)
**GLM**: 모든 결과값의 유형(비가우시안 분포, 음수가 없는 유형 등)을 모델링하기 위해 확장시킨 선형 모델  
선형델과 기대값을 비선형 함수를 통해서 연결  
<kbd><img src="https://user-images.githubusercontent.com/86472107/155650127-c7dfd9ed-ba02-4d8a-849e-4e09881484df.png"/></kbd>

**GAM**: 가중치 합이 아닌, 각각의 feature별로 임의의 함수를 적용한 값의 합으로 모델링(비선형 해결 위해)

##### 장점: 많은 곳에서 사용되고 있음, 해석성을 일부 유지하면서 유연한 모델로 원활하게 전환 가능
##### 단점: 선형 모델의 너무 많은 부분을 수정하면 모델을 해석할 수 없게 됨.

<br/>

### 4. Decision Tree
- impurity를 감소시키는 방향으로 feature을 구분하는 트리를 구성
- 분할 후 감소한 impurity의 정도를 feature 중요도로 사용

##### 장점: feature 간 상호작용 고려하는데 적합, 해석과 시각화가 간단.
##### 단점: 선형 관계를 다룰 수 없음. 트리가 안정적이지 않음(데이터셋, 첫 분할 feature에 따라 달라짐). 트리가 깊을수록 해석하기가 어렵다.

<br/>

### 5. Decision Rules
- If-Then 구조로 예측하는 방식
■ support : 규칙 조건이 적용되는 관측지의 백분율(지원하는 범위)
■ accuracy: 규칙이 올바른 클래스를 예측하는 비율

#### 1) OneR: 단일 feature에서 규칙을 학습
 - 적절한 간격을 선택하여 연속형 feature를 범주화
 - feature와 결과 사이에 교차 테이블을 만들어 가장 오류가 적은 feature를 선택
#### 2) Sequential covering: 전체 데이터 집합 규칙을 포함하는 의사결정 목록을 만들기 위해 단일 규칙을 반복적으로 학습
 - 규칙 1로 학습하고, 규칙 1에 해당하는 데이터 지점을 제거한 후, 나머지 데이터로 그 다음 규칙 2를 학습한다.

#### 3) Bayesian Rule Lists
 - 데이터에서 빈번한 패턱을 미리 파악
 - 미리 확인된 규칙의 선택 항목에서 의사결정 목록을 학습


##### 장점: If-Then 규칙은 이해하기 쉬움, 예측 속도도 빠름.
##### 단점: 회귀를 완전히 무시.feature을 범주화해야 함. feature과 출력 간의 선형관계 설명하기 어려움.

<br/>

### 6. RuleFit
- 의사결정 규칙의 형태로 자동으로 탐지된 상호작용 효과를 포함하는 희소 선형 모델을 학습
- 의사 결정 트리에서 상호작용을 고려한 새 feature을 자동으로 생성
- 앙상블 등을 이용해서 최대한 만은 규칙을 만듦(노드의 예측값은 버리고, 분할 조건만 사용)
- 만들어진 규칙들과 기존 feature을 사용해 희소 선형 모델을 만들어 가중치 추정치를 얻음
- Lasso 모델의 가중치에 선형 항의 표준편차를 곱해서 feature 중요도를 얻음

##### 예시
<kbd><img src="https://user-images.githubusercontent.com/86472107/155902742-b4ae35ab-6744-4d9a-92a4-68c9e058e7e1.png"/></kbd>

##### 장점: feature 상호작용을 자동으로 추가(비선형 관계 모델링), 분류 및 회귀 모두 커버 가능, 로컬 해석성 향상(개별 관측치에는 소수의 규칙만 적용)
##### 단점: 많은 규칙을 만들어서 해석성이 저하될 수 있음.

## Model-Agnostic Methods
- 모델의 학습과 설명을 분리시켜, 학습의 종류에 제한되지 않은 설명을 제공하는 방법
- 해석 가능한 모델만을 사용하기에는 성능이 떨어져서...
- Model flexibility(어느 모델이든 적용 가능), Explanation flexibility(특정 form의 설명에 국한되지 않음), Representation flexibility(설명하는 모델 별로 다른 feature representation을 사용)  
<kbd><img src="https://user-images.githubusercontent.com/86472107/155904189-a5e93d84-43c9-4606-b96f-1655b49fd439.png"/></kbd>

■ Example-based Explanation: 모델을 설명하기 위해 특정 dataset을 선택(model-agnostic에서는 feature의 summary를 create)


***

### Global Model-Agnostic Methods
머신러닝 모델의 average behavior를 describe하는 방법  


#### 1) Partial Dependence Plot(PDP)
1,2가지 feature가 예측 결과에 미치는 marginal effect를 보여주는 방법  
<kbd><img src="https://user-images.githubusercontent.com/86472107/155912437-4ecd8a89-755f-4a9d-81e8-3116e5c71df5.png"/></kbd>
S는 관심 있는 feature의 집합(1~2개)이며, C는 머신러닝 모델에 사용된 다른 feature들(S의 feature들과는 상관관계 없다는 가정)  
<kbd><img src="https://user-images.githubusercontent.com/86472107/155912592-4801de5a-52e1-4af3-a140-bdc657336203.png"/></kbd>
PDP는 training set에 대하여 S의 값에 따라 생성되는 결과의 평균을 그림  

##### Feature Importance
PDP의 average curve로부터의 deviation이 클수록 중요도가 높음  

##### 장점: 직관적, 해석이 명확, 구현하기 쉬움
##### 단점: 현실적인 최대 feature 수가 2개(3D까지밖에 표현이 안되므로), 독립성 가정이 필요, 평균으로 인한 특이값 효과 숨겨짐

<br/>

#### 2) Accumulated Local Effects(ALE) Plot
feature들이 머신러닝 모델의 결과 예측에 평균적으로 영향을 미치는지를 나타냄.  
PDP보다 빠르고 unbiased(변수 간 상관관계 고려)되어 있다.

- Grid를 Window로 나누어서, Window 내의 예측값의 차이를 평균내어서 grid에 따라 accumulate 한다.
<kbd><img src="https://user-images.githubusercontent.com/86472107/155927101-f20e0c95-650e-4de8-84f3-dba1856d8ec8.png"/></kbd>

##### 장점: Unbiased, Faster, 해석이 명확(zero-centered)
##### 단점: 간격 설정 어려움(간격 많으면 불안정, 적으면 부정확)

<br/>

#### 3) Feature Interaction
Feature간 상관관계를 측정하기 위함  
■ H-statistics: 두 feature간 or 한 feature과 나머지 feature들의 interaction을 partial dependence를 사용하여 측정한 통계량
<kbd><img src="https://user-images.githubusercontent.com/86472107/159387500-426ae530-c4a3-48bf-ad48-193d4c6507dc.png"/></kbd>
##### 장점: PD를 기반으로 함, 의미있는 해석력을 갖는다, 차원이 없어서 feature간/모델간 비교 가능, 모든 종류의 interaction 탐지
##### 단점: 연산량 많음, 샘플에 따라 결과 달라짐

<br/>

#### 4) Functional Decomposition
고차원 함수를 각각의 feature effect와 interaction effect의 합으로 나타내는 것.  
<kbd><img src="https://user-images.githubusercontent.com/86472107/159387585-2a5bcb9b-6a94-40a3-a23f-9f3cb9864ac7.png"/></kbd>

■ (Generalized) Functional ANOVA
■ ALE
■ Statistical Regression Models

<br/>

#### 5) Permutation Feature Importance
Feature의 값을 permute함에 따라 변하는 prediction error의 증가를 사용
- Training data로 모델을 학습한 뒤, test data에 permutation 적용하여 feature importance 도출
예) 
![image](https://user-images.githubusercontent.com/86472107/159387719-d8cd9afa-9a7c-42bf-a4af-4456be5ef697.png)

##### 장점: 해석력 좋음, error ratio를 사용하기 떄문에 다른 문제들끼리 비교 가능, feature간 interaction 고려
##### 단점: unlabeled data에는 적용 불가, correlated된 feature이 있으면 unrealistic data instance에 의해 biased될 수 있음, correlated feature을 추가하면 관련된 feature의 importance가 줄어들 수 잇음

<br/>

#### 6) Global Surrogate
black box model의 예측에 근사하는 예측가능한 모델
 - black box model에 사용한 dataset을 X로, black box model의 예측을 y로 해서 linear model이나 decision tree 같은 해석가능한 모델을 학습
 - r^2로 black box model과 surrogate model의 예측의 유사성을 측정
예) 
![image](https://user-images.githubusercontent.com/86472107/159391295-b884611b-9765-4c25-ab5b-e95119e80be8.png)

##### 장점: flexible(어떤 해석가능한 모델이든 사용할 수 있음), 직관적, r^2로 surrogate 모델이 얼마나 잘 근사하는지를 측정할 수 있음
##### 단점: 데이터가 아닌 model에 대한 결론만 내릴 수 잇음, 어느 정도의 r^2가 좋은 건지가 불명확

<br/>

#### 7) Prototype and Criticism
Prototype: 모든 data를 잘 대표하는 data instance  
Criticism: prototype에 의해 대표되지 못하는 data instance  
데이터의 분포에 대한 이해를 돕고, 해석가능한 모델을 만들거나, black box model을 해석하는 데 도움이 됨
![image](https://user-images.githubusercontent.com/86472107/159391339-a89dfcc7-037b-4870-b452-8746deb653c2.png)
![image](https://user-images.githubusercontent.com/86472107/159391372-a060e8d8-4e28-4550-b178-b09e46bf3a39.png)


■ MMD-critic: prototype과 실데이터의 분포를 비교하여, 괴리를 최소화하는 prototype을 선택하는 방법
 - prototype과 criticism의 갯수를 선정
 - greedy search로 prototype 찾기
 - greedy search로 criticism 찾기
 - data density를 추정하기 위한 kernel function을 이용하여 두 분포의 차이를 계산하는 witness function을 사용


***
### Local Model-Agnostic Methods
Individual Prediction에 대한 설명을 하는 방법

#### 1) Individual Conditional Expectation(ICE)
한 feature의 변화에 따라 각각의 instance의 예측이 어떻게 변화하는지를 line으로 나타냄  
PDP는 ICE들의 평균이라고 보면 됨.  
* centered ICE Plot: 각각의 prediction의 차이가 시작점이 다른 것 때문일 수 있으므로, 시작점을 일치시킴.
![image](https://user-images.githubusercontent.com/86472107/159391492-8b7d52ee-8f59-4769-a002-34d0de65047c.png)

* Derivative ICE Plot: 변화의 방향과 feature의 range 파악이 쉬움.
![image](https://user-images.githubusercontent.com/86472107/159391517-b99998f0-969f-479d-ba1f-41c77d0b9ec8.png)

##### 장점: 이해가 쉽고 직관적, heterogeneous relationship 찾을 수 있음.
##### 단점: 하나의 feature만 나타낼 수 있음, correlated된 feature일 경우 어려움, 너무 많은 line이 있을 수 있음, 평균을 보기 어려움.

<br/>

#### 2) Local Interpretable Model-agnostic Explanations(LIME)
Individual prediction을 설명하기 위한 local surrogate model을 학습
- 새로운 dataset(관심 instance에 perturbed sample 포함) 만들어 black box model을 예측하도록 학습
- 관심 instance에 가까운 new sample에 더 큰 가중치를 줌
- Local approximation에만 초점을 두고, global approximation을 잘할 필요는 없음
- Loss(black box model의 prediction과의 차이)를 최소로 하는 데 초점을 두면서 model complexity에 제한을 둠
- neighborhood의 크기를 결정하는 kernel width 조절 잘해야 함
![image](https://user-images.githubusercontent.com/86472107/159391622-b788952c-8361-46ee-9c9f-d5778a7da5f1.png)

의문) 기존 모델이 perturbed sample도 잘 예측한다는 가정이 있어야 하는 것인가?  
관심 instance는 어떻게 선정하는가?  

##### 장점: black box model의 종류와 상관없이 적용 가능, 간결하고 직관적인 설명 가능, tablular,  text, image 데이터 모두 적용 가능, fidelity measure 가능, 패키지 잘 되어 있음,
##### 단점: neighborhood의 크기를 결정하는 kernel width 선정이 어려움, Gaussian distribution에 의한 sampling의 한계(ex: correlated feature), model complexity 미리 정해야 함, instability of the explanations

<br/>

#### 3) Counterfactual Explanation
predefined output에 대한 예측을 변화(ex: Y->N / 90->100)시키는 가장 작은 변화가 필요한 feature를 설명
- feature value 변화의 크기를 작게 하는 것도 중요하지만, 변화하는 feature 갯수도 작아야 함
- 다수의 counterfactual instance를 generate하는 게 바람직할 때도 있음
- 그럴 듯한(현실적인) counterfactual instance를 generate해야 함

■ Generating Counterfactual Explanations
(1) Minimizing Loss by Watchter:  
desired outcome과 couterfactual의 prediction의 차이  
+ 실제 point와 counterfactual point 사이의 거리  
![image](https://user-images.githubusercontent.com/86472107/159392188-e0d2e590-f170-4b5c-80aa-e7d3bf4ec67b.png)
![image](https://user-images.githubusercontent.com/86472107/159392200-2fc68bc6-29ee-4074-b44c-e9b530c4ac5c.png)
 - 단점: 적은 수의 feature만 구함, categorial feature는 다루기 어려움

(2) Minimizing 4 Loss by Dandl:  
desired outcome과 couterfactual의 prediction의 차이  
+ 실제 point와 counterfactual point 사이의 거리(Gower distance)  
+ 변화된 feature의 갯수 + likely feature values/combinations를 가진 counterfactual
![image](https://user-images.githubusercontent.com/86472107/159392221-045cc575-477f-40ed-84f8-f40bb231804f.png)

##### 장점: 해석이 명확, 새로운 counterfactual를 만들거나 / 기존 dataset 안에서 outcome이 변하게 만든 feature를 뽑거나 둘 다 가능, data나 model에 상관없이 prediction function에만 접근을 요구(무슨 말인지 모르겠음...), implementation 쉬움
##### 단점: 다수의 counterfacutal explanation이 존재할 가능성 높음

<br/>

#### 4) Scoped Rules(Anchor)
다른 feature가 individual prediction에 영향을 미치지 않도록 하는 특정 feature들의 decision rule을 찾는 방법
- 특정 coverage 이상의 input space에서 특정 threshold의 precision을 만족하는 조건을 찾음
![image](https://user-images.githubusercontent.com/86472107/159394626-d2f51643-959d-43ee-b2dd-df6611946e5a.png)

■ Finding Anchors
- Candidate Generation
- Best Candidate Identification
- Candidate Precision Validation
- Modified Beam Search
![image](https://user-images.githubusercontent.com/86472107/159393928-01e3b113-8a78-4fc2-a056-bf325f1fa74b.png)

##### 장점: 해석이 쉬움, subsettable, non-linear 모델에 유효
##### 단점: highly configurable, require discretization, many calls to the ML model

<br/>

#### 5) Sharpley Values
game theory에서 착안하여, single instance(game)에 대해 feature values(player)가 gain(single prediction - average prediction)에 기여하는 정도를 나타내는 방법  
** Sharpley Value ** : average of marginal contributions to all possible coalitions

##### 장점: contrastive explanation 가능(전체 dataset/subset/single data point와도 비교 가능), solid theory 있음
##### 단점: 연산량 ↑, 잘못된 해석의 가능성(해당 feature가 제거되었을 대의 contribution이 아닌, feature value가 average와의 차이에 기여하는 정도를 나타냄), prediction model이 아님, feature가 correlated 되어잇으면, unrealistic data를 포함할 수 있음

<br/>

#### 6) SHAP(SHapley Additive exPlanations)
kernel-based estimation approach for Shapley values
![image](https://user-images.githubusercontent.com/86472107/159418879-a5068f21-3c34-465c-828a-ac9f6e8897e1.png)

■ KernelSHAP  
estimates for an instance x the contributions of each feature value to the prediction
![image](https://user-images.githubusercontent.com/86472107/159420817-7ccf6842-4fb8-43a0-a3d6-b37a80c9e0af.png)

■ TreeSHAP  
Tree-based model을 위한 SHAP  
- marginal expectation 대신 conditional expectation을 사용
- KernelSHAP보다 연산 complexity가 낮음(TLD^2 < TL2^M, T: # of trees, L: max # of leaves, D: max depth)

예) Cervical Cancer
![image](https://user-images.githubusercontent.com/86472107/159423362-7161d7c9-5809-4169-bdd7-50049c1083ef.png)
![image](https://user-images.githubusercontent.com/86472107/159423456-4e9c6436-6a77-4eca-8e7a-d7007e0a85f9.png)
![image](https://user-images.githubusercontent.com/86472107/159423874-3942eca8-82b1-41cd-8c84-c24f9c2afebb.png)

참고) [SHAP graph 해석](https://moondol-ai.tistory.com/394)

##### 장점: solid theoretical foundation, constrastive explanations, LIME과 Shapley values를 연결, fast implementation for tree-based models(global model interpretations를 위한 연산에 유리)
##### 단점: KernelSHAP은 느림, KernelSHAP은 feature dependence를 무시, TreeSHAP은 unintuitive feature attribution을 만들어낼 수 있음, 잘못 해석될 수 있음

***

### Neural Network Interpretation
위의 interpretation method들과의 차별점
- hidden layers의 feature들을 uncover할 수 있도록
- gradient를 interpretation에 이용할 수 있음
<br/>

#### 1) Learned Features
■ Feature Visualization  
finding the input that maximizes the activation of that unit(individual neurons, channel, entire layers)  
![image](https://user-images.githubusercontent.com/86472107/159432138-d9714004-6b57-4667-bb76-117b287fa4c7.png)
- unit의 activation을 최대화하는 image를 찾는 optimization problem이라고 생각하면 됨    
![image](https://user-images.githubusercontent.com/86472107/159429676-0d67e661-8a52-4cbf-b986-cad8dd0ccd5a.png)
- 기존 데이터에서 찾을 수도 있고, 새로운 이미지를 생성할 수도 있음
![image](https://user-images.githubusercontent.com/86472107/159430365-f7a4c3fd-a9f6-44db-a949-3cccc0c28c6a.png)
- tabular data에 대해서는 unit의 activation을 최대화하는 feature의 조합을 찾는 문제

■ Network Dissection  
참고: [Network Dissection](http://netdissect.csail.mit.edu/)
CNN unit의 interpretability를 정량화하는 방법  
가정: Units of a neural network (like convolutional channels) learn disentangled concept
- Broden dataset(Broadly and densely labeled data)가 필요(pixel level의 concepts을 labeling 해줘야 함)
- image에서 top activated area를 찾아내 activation mask를 만든다.
- 해당 activation mask와 가장 많이 일치하는 concept를 찾는다.
![image](https://user-images.githubusercontent.com/86472107/159435371-a057b5cc-31af-4825-bc29-37215642ce5f.png)

##### 장점: unique insight를 줌, unit을 concept과 자동으로 연결해줌, non-technical way로 소통 가능, class를 넘어서 concept까지 detect 가능
##### 단점: feature visualization image는 해석 불가능한 경우가 많음, unit이 너무 많음, pixel level labeled data 필요

<br/>

#### 2) Pixel Attribution(Only for image)
classification과 관련 있는 pixel을 highlight하는 방법(sensitivity map, saliency map, pixel attribution map 등)
- Vanilla Gradient
- DeconvNet
- Grad-CAM(Gradient-weighted Class Activation Map)
- Guided Grad-CAM
- SmoothGrad
![image](https://user-images.githubusercontent.com/86472107/159442381-a33705ed-3591-4148-a8b0-049bd7c78529.png)
![image](https://user-images.githubusercontent.com/86472107/159442407-6da2f702-82ba-45dc-8934-92693e6e9818.png)

##### 장점: explanations are visual, faster to compute than mode-agnostic methods, many methods to choose from
##### 단점: explanation이 정확한지 알기 어려움, fragile, unreliable

<br/>

#### 3) Detecting Concepts
Neural network에 의해 학습된 latent space에 내재된 concept을 detect  

■ TCAV(Testing with Concept Activation Vectors)  
concept과 class 간의 관계를 묘사(예: 줄무늬가 얼룩말 class에 어떻게 영향을 미치는지) 
**CAV**: numerical representation that generalizes a concept in the activation space of a NN layer
![image](https://user-images.githubusercontent.com/86472107/159590467-00e4037c-19c7-44eb-b819-5e640c1f7935.png)
![image](https://user-images.githubusercontent.com/86472107/159590727-5adfb8aa-9b4d-4be7-a10f-cf470caa713e.png)

##### 장점: ML expertise 필요 없음, customizability(any concept), global explanations
##### 단점: shallow NN에서는 성능 ↓, concept labeling 필요, text나 tabular data에는 적용 어렵다.

■ 다른 방법들: ACE, CBM, CW

<br/>

#### 4) Adversarial Examples
small perturbation을 가해서 model을 deceive하는 samples  
(model의 취약점을 찾기 위한 것인 듯)  
- Fast gradient sign method
- 1-pixel attack
- Adversarial patch
- Black box attack

<br/>

#### 5) Influential Instances
model의 parameter나 prediction을 변화시키는 instance를 찾는 것  
(model을 debug하거나 설명하는 데 도움이 됨, problematic instance가 있거나, measurement error가 있거나 등)  
- 해당 instance를 제거(deletion Diagnostics)하거나 loss의 가중치를 조금 크게(influence functions) 했을 때 얼마나 변하는지
- outlier와는 다름(dataset과의 거리가 먼 것), 하지만 outlier가 influential instance가 될 수는 있음
![image](https://user-images.githubusercontent.com/86472107/159597964-32bd2657-614b-4dcf-9aa5-bb4c69fe5bac.png)

■ Deletion Diagnostics: instance를 제거하여 parameter나 prediction의 변화를 보는 것
- DFBETA: parameter의 변화 정량화
![image](https://user-images.githubusercontent.com/86472107/159599327-1a886200-250c-4641-b4f5-4885749c41c5.png)
- Cook's distance: prediction의 변화 정량화
![image](https://user-images.githubusercontent.com/86472107/159599333-b0471a3b-4b3f-4412-917a-cb192e67474d.png)

■ Influence functions: loss의 가중치(e)를 조금 크게 햇을 때의 변화를 보는 것
retraining을 하지 않고, 변화를 approximate하는 방법  
![image](https://user-images.githubusercontent.com/86472107/159601162-677f88ff-5d26-4329-8944-6e754e08a3a6.png)

##### 장점: model debugging, model간 비교에 사용
##### 단점: 연산 ↑, influence functions는 2차 미분 가능한 loss function에만 가능하고 approximate일 뿐임, influential의 기준이 불명확





