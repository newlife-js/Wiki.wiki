## AI란?
- Thinking Humanly: Cognitive modeling approach, build human-level general intelligence
- Thinking Rationally: Laws of though approach, thinks right, normative than descriptive(deriving correct conclusions)
- Acting Humanly: Turing test approach, behave intelligently like humans  
  NLP, Knowledge representation, Automated reasoning, Machine Learning
- Acting Rationally: Rational agent approach, behaves rationally or does the right thing  
  achieve best expected outcome, maximize goal achievement

※ Rational Agent: entity that perceives and acts, 인간처럼 인식하지는 않더라고 best performance를 산출하는 agent를 만드는 것

- Intelligent(rationality) Agents: choose action that maximizes the performance
- Problem-Solving Agents: problems / solutions / search algorithms
- Knowledge-Based Agents: deduce actions from the knowledge, represent knowledge using logic(명제, first-order logic)

***
### Information Theory
- Information: x를 관측함으로 인해 얻게 되는 정보량, 확률이 낮은 사건일 수록 얻는 정보량이 많다.  
![image](https://user-images.githubusercontent.com/86472107/172517082-e4273b7c-b77e-418f-b085-a371f0fa9d28.png)  
- Entropy: 문제의 불확실성을 나타냄  
![image](https://user-images.githubusercontent.com/86472107/172517250-6abfc74d-645e-4bf0-9e67-9e8f8c148d25.png)  
- Mutual Information:  
![image](https://user-images.githubusercontent.com/86472107/172517285-4e8a0d97-efe9-4a32-b484-d2e261e73ca9.png)  
- Relative entropy(KL Divergence):  
![image](https://user-images.githubusercontent.com/86472107/172517335-dd8c0c47-9720-4bf7-aaf6-82998f45a84e.png)  

***
### Temporal Reasoning
intepret the present, understand the past, predict teh future  
![image](https://user-images.githubusercontent.com/86472107/172523208-f87b83b8-28c7-4a66-821a-995cb176c266.png)

#### Inference in Temporal Models
- Filtering: 과거 evidence를 통해서 현재의 상태를 estimation / P(X_t|e_1:t)
- Prediction: 과거 evidence를 통해서 미래의 상태를 estimation / P(X_t+k|e_1:t)
- Smoothing: 과거의 상태를 더 잘 estimate(essential for learning) / P(X_k|e_1:t)
- Most likely explanation: 가장 그럴듯한 path를 찾는 것 / argmax_X_1:t{P(X_1:t|e_1:t)}

***
### Probabilistic Reasoning
#### Bayesian network
Directed acyclic graph(DAG) representing a full joint probability distribution of random variables  

※ Approximate Inference for Bayesian Networks  
- Draw N samples from a sampling distribution
- Compute an approximate posterior probability
- Show this converges to the tru probability  
■ Methods  
Direct sampling  
Rejection sampling  
Likelihodd weighting  
Markov chain Monte Carlo(MCMC)  

***
### Utility-Based Agents
#### Markov Decision Process(MDP)
Sequential decision problem for fully observable, stochastic environment with a Markovian transition model and additive rewards  
ex: 바둑, 로봇 움직임 등
- states / actions / transition model / reward function
- policy: action을 선택하는 solution, optimal policy(highest expected utility)를 찾는 문제
- Bellman Equation으로 optimal policy 구함

※ POMDP: Partially Observable MDP

***
## Machine Learning
builds the models(or representations) automatically from data  
