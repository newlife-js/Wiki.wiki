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
> S: set of states  
A: set of actions  
p: state transition probability / p(s'|s, a) = Prob(s_t+1=s'|s_t=s, a_t=a)  
r: reward function / r(s_t, a_t) = r_t
&gamma;: discount factor &in; (0,1]

