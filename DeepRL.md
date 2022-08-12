by 서울대학교 양인순교수님

## Reinforcement Learning 기초
Goal: maximize the expected cumulative reward  
![image](https://user-images.githubusercontent.com/86472107/184296263-80c0c069-6b43-4cba-ad77-9aad917ae1a6.png)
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

※ Decision rule: prescribes a procedure for action selection  in each state at a specified stage  
모든 stage에서의 decision rule을 모아놓은 것을 policy(strategy)라고 함  
&pi;_t: S->A  
Markov(현재만 고려) vs history dependent(이전 상태들도 고려)  
deterministic vs stochastic(randomized)

#### RL Problem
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
RL: sequential decision making interacting with environments  
DL: representation of policies and value functions  

***
### Markov Decision Process(MDP)
[참고](https://dnddnjs.gitbooks.io/rl/content/markov_decision_process.html)  
<S, A, P, R, &gamma;>  
find an optimal policy that maximizes the expected cumulative reward  
![image](https://user-images.githubusercontent.com/86472107/173473048-c35a8e84-03c6-4a20-a518-91e035b095de.png)
> S: set of states  
A: set of actions  
p: state transition probability / p(s'|s, a) = Prob(s_t+1=s'|s_t=s, a_t=a)  
r: reward function / r(s_t, a_t) = r_t  
&gamma;: discount factor &in; (0,1]  

#### Assumtions
Rewards[r(s,a)] and transition probabilities[p(s'|s,a)] are stationary  
Finite state and action sets -> r(s,a) is bounded(|r(s,a)| < M)  
Discounting: 0<= &gamma; < 1  

#### Value function
The value function v^&pi;(s) of a policy &pi; is the expected reward starting from state s under executing &pi;  

#### Policy Evaluation
Decompose the value function  
1) immediate reward  
2) discounted value of next state  
![image](https://user-images.githubusercontent.com/86472107/173482703-327bb578-7e4f-485a-a0e9-e137252031e0.png)  
deterministic한 경우에는 a대신 &pi;(s)가 들어가고, summation이 사라짐  

![image](https://user-images.githubusercontent.com/86472107/173565675-60ad8997-abe7-458d-996b-8408ac89da8e.png)  
여기서 =은 대입을 뜻하며, k가 무한대까지 가면 v(s)는 수렴하게 되며, 이 때의 v(s)가 true value function이 된다.  
![image](https://user-images.githubusercontent.com/86472107/173566154-75e4b097-6a1e-4416-821e-707fb1829593.png)  

#### Policy Iteration([참고](https://daeson.tistory.com/325))
policy evaluation과 improvement를 번갈아가며 수행하며 optimal policy를 찾아간다.  
![image](https://user-images.githubusercontent.com/86472107/173495908-ada68fa8-8264-4e5f-9b95-bcd6a44c5509.png)
![image](https://user-images.githubusercontent.com/86472107/173566607-0a0ceaff-e81a-4e0b-992f-7cbfaef2c4c5.png)

※ Vector form(state 1~n까지의 value function을 v^&pi; vector로 구성)  
![image](https://user-images.githubusercontent.com/86472107/173483562-1197fe5d-02d6-4052-94df-fc88d9c786ee.png)  
![image](https://user-images.githubusercontent.com/86472107/173483624-9516ffcf-6d43-4772-8cd3-383128bb1732.png)  
(단점: matrix inversion is inefficient for large-scale problems)

#### Contraction
![image](https://user-images.githubusercontent.com/86472107/173484833-43c06f04-2449-4f59-8720-48229974c52e.png)
![image](https://user-images.githubusercontent.com/86472107/173484860-f8fddd23-a874-4917-a0aa-5ced98305a4d.png)

#### Banach Fixed Point Theorem
![image](https://user-images.githubusercontent.com/86472107/173485350-52b043aa-b4f9-4b10-974d-44d11f7b001a.png)

#### Value Iteration
evaluation은 한 번만 하고 improvement만 여러 번 수행  
greedy improvement: v가 max가 되는 a를 선택하는 것  
아래 과정을 반복해서 v*=Tv* 가 되도록 하면 v* 가 optimal value function이 된다.  
![image](https://user-images.githubusercontent.com/86472107/173494481-e2df44e3-e43d-4497-8235-a53ae6558c8c.png)

#### Bellman Operator T
![image](https://user-images.githubusercontent.com/86472107/173494603-be1480f7-0b68-40fd-baed-c87173d7d352.png)
![image](https://user-images.githubusercontent.com/86472107/173494650-b8192192-8a4b-44dd-95df-0ebcfc6f5f44.png)

※ Value Iteration과 Policy Iteration 둘 중 하나로 optimal value function 및 policy를 구할 수 있음  
VI is simpler; but PI is often faster  

※ 위와 같이 Dynamic programming을 이용해서 update를 하면, full-width backup이기 때문에 연산량이 많이 필요하다...  
-> sampling backup: 한 action을 취해보고(try) 그 정보를 토대로 value function 업데이트  
=> 계산도 효율적이고, model-free하다(iteration마다 reward function과 state transition matrix를 알 필요가 없기 때문에)
### Q-Function(State-Action Value Function)
![image](https://user-images.githubusercontent.com/86472107/173498163-bdba8263-b880-4f14-9114-8149a2e1dbc0.png)
action에 따른 v*를 보여주는 것이 Q*  
![image](https://user-images.githubusercontent.com/86472107/173498403-c89bfbfc-63b0-4ab4-bf37-8d49d4e73e9b.png)

#### Q-Learning
model-free algorithm to find optimal policy  
(여기서 model이란 reward와 transitioin probability에 대해 아는 것을 말한다.  
model을 안다면, dynamic programming을 통해서 Bellman equation의 해를 구하면 된다.)  
P, R을 모르더라도 데이터(=sample(s,a,s',r))을 가지고 estimate를 할 수 있음  
new estimate만으로 다음 Q를 결정하지 않고, &alpha; learning rate를 두어 천천히 학습하도록 함  

![image](https://user-images.githubusercontent.com/86472107/173499322-86881fac-f6c3-4530-8963-5752320a3b8c.png)
argmax_a{Q*(s,a)}로 optimal policy &pi;(s)를 구할 수 있음  

##### 장점: very simple, off-policy(can use any policy to generate samples)
##### 단점: large-scale problems에는 적용하기 어려움, correlation between samples, overestimation, exploration issue

### Value Function approximation
large-scale problems을 풀기 위해, Q-function을 parameterize해서 **approximate Q-Learning**을 수행함  
tabular methods(action value function을 table 형태로 만드는 것)는 메모리도 많이 들고 시간도 느림, continuous problem은 구하기 힘듦  
기존의 Q-function가 아닌 parameter w를 update함  
SGD나 batchGD 등의 방법을 통해서 최적의 w를 찾음  

## DQN(Deep Q-Networks)
[참고](https://jsideas.net/dqn/)  
DeepRL: value function approximation을 DNN을 통해서 수행  
+ Experience Replay(Replay buffer): 해당 시점 근처의 데이터만 sampling하면 잘못된 fitting이 될 수 있어(연속된 상태 간 correlation으로 인해) 이전 sampling들을 저장해서 fitting하는 데 사용, 데이터도 재사용할 수 있어 효율성도 높음  
+ Fixed Q target: consistent and stable training을 위해 특정 학습 횟수동안 타겟(Q(s',a): &theta;-)을 고정한다  
(Q의 변화에 따라 타겟과 추정치가 모두 변화하면 안정적인 학습이 어려움)  
![image](https://user-images.githubusercontent.com/86472107/173511366-1deb996d-ddfd-4644-ae29-789abc77144a.png)  
action에 대해 max를 취해야 하기 때문에, action의 수가 많으면 적용하기 어려움  

### Double Q-Learning DQN
overestimation을 줄이기 위해 Q-Function 2개를 사용함  
![image](https://user-images.githubusercontent.com/86472107/174506676-8bae00a8-a8b9-46ee-bc66-52d0f534670e.png)  
Very simple, sample efficient, fairly stable training  

### Parameterizing Policy(Policy Gradient)
![image](https://user-images.githubusercontent.com/86472107/174226041-300e2927-2ab5-450c-80b4-5c680c7fd706.png)  
![image](https://user-images.githubusercontent.com/86472107/174226932-9a98cf98-913f-4e44-95ac-63f907073332.png)  
p_&theta; 분포를 따르는 &tau;에 대해 위 식의 기댓값을 구하는 것  
최종 식은 transition probability에 의존하지 않게 된다.  
expectation을 sample mean으로 대체해서 계산하면 gradient를 구할 수 있다.(REINFORCE algorithm)  
&tau;에 대한 sampling은 현재 policy를 바탕으로 해야 함  
##### 장점: simple, unbiased gradient, local optimal solution
##### 단점: high variance of the gradient, on policy(huge # of samples required)

※ variance를 줄이기 위해 reward에 baseline을 설정(value function으로)해준다.
![image](https://user-images.githubusercontent.com/86472107/174229135-09123687-0bc3-4347-8db4-e6f20d0dc590.png)  

#### Actor-Critic algorithm
위의 value function을 fit하기 위한 방법  
![image](https://user-images.githubusercontent.com/86472107/174233006-22a98763-bb5a-4234-b11a-d25496a989dc.png)  
Critic: action value function을 통해 현재의 policy를 평가  
Actor: policy gradient로 &theta;를 update  

※ policy gradient 식을 유도하기 위해서는 stochastic policy를 사용해야만 했지만, 
deterministic policy gradient(DPG) 알고리즘이 개발됨  
![image](https://user-images.githubusercontent.com/86472107/174235123-cf36cbb3-d64c-44b9-8d6f-b3ace129fa11.png)  

### Deep Deterministic Policy Gradient(DDPG)
critic에 DQN을 사용
![image](https://user-images.githubusercontent.com/86472107/174237503-c8cd5527-e6b9-4c2d-ab88-eeb03438f4d8.png)  

### Issues in Policy Gradient
![image](https://user-images.githubusercontent.com/86472107/174507386-1cb71c18-2cd1-4211-bc4e-64276d36dde8.png)  
#### TRPO(Trust Region Policy Optimization)
1) Use surrogate objective to guarantee monotonic improvement(good direction)  
(@ Minorize-Maximazation algorithm)  
![image](https://user-images.githubusercontent.com/86472107/174507473-a56b3317-267b-48eb-9522-c859fc933b3a.png)  
2) Trust region method(good stepsize)  
믿을 수 있는 한 가장 크게 stepsize를 설정
![image](https://user-images.githubusercontent.com/86472107/174507696-59919661-8e2f-4ed9-b436-24f46832796a.png)   
3) Importance sampling
![image](https://user-images.githubusercontent.com/86472107/174507964-25297aa2-a8fb-49b8-940d-aa214bf997a0.png)  
-> 과거의 policy를 이용해서 sample을 generate 할 수 있음(off-policy)  
![image](https://user-images.githubusercontent.com/86472107/174508192-4ebf2f36-620d-4fa4-a296-d78ea9f89153.png)  

***
### Maximum Entropy Stochastic Control and RL
#### Exploration vs Exploitation
Exploration: Gather more information  
Exploitation: Make the best decision given current information
둘은 서로 trade-off가 있으며 균형있게 사용하는 것이 중요  
#### 어떻게 Exploration과 Exploitation 중에 선택을 할 것인가?
1) &epsilon;-greedy: 1-&epsilon;의 확률로 greedy action(argmax Q)을 선택, &epsilon;의 확률로 random action 선택  
simple and light computation / fine tuning &epsilon;, not quite systematic, inefficient  
2) Optimism in the face of uncertainty(OFU): construct confidence set for MDP parameters, choose MDP parameters that give the highest rewardsand construct an optimal policy  
regret optimal, systematic / complicated, computation intensive  
3) Thompson (posterior) sampling: sample MDP parameters from posterior distribution, construct optimal policy and update the posterior distribution  
regret optimal, systematic / somewhat complicated   
4) Noisy networks: inject noise to the weight sof NN  
simple, good empirical performance / not systematic  
5) Information theoretic exploration: use high entropy policy to explore more  
simple, good empirical performance / more theoretic analyses needed

#### Maximum entropy MDP problem
![image](https://user-images.githubusercontent.com/86472107/174528258-731f9194-15fc-423c-8582-129032cf4334.png)  
![image](https://user-images.githubusercontent.com/86472107/174528456-d6396753-eac9-41dd-8dc4-e3bfbc7770aa.png)  
![image](https://user-images.githubusercontent.com/86472107/174532590-52fbcf46-e481-461e-998b-04c5ca2f1a59.png)  
##### 장점: computation 적음(no maximization involved), exploration 잘됨, standard MDP와의 structural similarity

### Soft Actor-Critic.....


***
## 실습
### gym(OpenAPI Gym)
RL benchmark problem 제공 패키지  
Env 및 simulator를 사용하기 쉽도록 구성해 놓음  
Agent만 짜고, gym의 env와 simulator를 이용해 학습하면 됨  

예시)  
```python
import gym

env_id = 'Acrobot-v1'
# Build environment with env ID!
env = gym.make(env_id)
if colab:
    env = wrap_env(env)

# Initialize environment
observation = env.reset()

for t in range(1000):
    env.render()
    # Randomly sample action from environment
    action = env.action_space.sample() 
    # Simulate 1 step
    observation, reward, done, info = env.step(action) # observation = state
    # done is used to check terminal condition    
    if done: 
      break
# Close environment
env.close()

# Render environment
if colab:
    show_video()
```