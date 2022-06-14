by 서울대학교 양인순교수님

## Reinforcement Learning 기초
Goal: maximize the expected cumulative reward
- Agent
> observes state s_t  
executes action a_t  
receives reward r_t  
- Environment
> receives action a_t  
emits reward r_t  
updates state to s_t+1  

■ Policy(mapping from state to action): &pi;
Deterministic: &pi;(s_t) = a_t  
Stochastic(randomized): &pi;(a_t|s_t) = Prob(a_t=a|s_t=s)  

### Markov Decision Process(MDP)
<S, A, P, R, &gamma;>
find an optimal policy that maximize sthe expected cumulative reward  
![image](https://user-images.githubusercontent.com/86472107/173473048-c35a8e84-03c6-4a20-a518-91e035b095de.png)
> S: set of states  
A: set of actions  
p: state transition probability / p(s'|s, a) = Prob(s_t+1=s'|s_t=s, a_t=a)  
r: reward function / r(s_t, a_t) = r_t  
&gamma;: discount factor &in; (0,1]  

##### 장점
- flexibility: no knowledge about model
- adaptivity: no reliance on fixed model
- scalability: approximate solution to large-scale problems  
##### 단점
- limited knowledge: no knowledge about model
- exploration vs exploitation: unclear what to try
- limited representation: unclear how to approximately represent the value function or policy of complex problmes  

#### 분류
- Value-based 
- Policy-based
- Actor critic

#### real-world challenges
- Unstructured environments
- Complex sensory inputs
- Fast adaptation(환경이 너무 빨리 바뀜)
- Reliability, safety(자율주행 인명사고 위험)
=> Deep learning 적용
- can process complex sensory inputs
- can handle unstructured environments
- powerful computing tech and algorithms for training

### Deep RL = RL + Deep learning
