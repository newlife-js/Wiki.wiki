# GAN

## 1. Deep Learning 개요
* 인공지능 (Artificial Intelligence)
지식(정적) : 어떤 것에 대한 인식, 이해   
지능(동적) : 지식을 알아내고 상황에 대응하는 능력(학습과 추론)  
지성(목적/목표지향) : 지능을 활용하는 성향/성질  
인공지능 : 기계적으로 지식을 알아내고, 대응하는 능력  

* 기계학습 : 데이터로부터 스스로 학습  
데이터에서 내재된 패턴, 규칙 등에서 학습을 통하여 특징을 구분하고 기억하는 것.  
학습: 주어진 데이터의 평가를 통해 특징을 찾고, 특징들의 조합으로 고차원의 특징을 찾는 것  

* Deep Neural Network : 인공신경망 계층화
MLP -> Deep NN

* 기계학습 분류  
Supervised Learning - classification / regression  
Unsupervised Learning - clustering / generative model  
Reinforcement Learning  

* Regression : 어떤 입력 데이터에 대해 출력에 영향을 주는 조건을 고려한 평균값 구하기  
> Linear regression : 특징의 선형결합으로 value추정  
     - y(종속변수) 갯수 -> univariate / multivariate regression  
> Logistic regression : 분류(-♾️ ~ +♾️ 를 0~1의 확률로 변환)  
     - category 갯수 -> binomial / multinomial logistic regression  

각각의 뉴런 node가 regression model로 구성된다고 생각하면 됨.  
activation function의 종류가 linear / nonlinear / logistic 만듦  


