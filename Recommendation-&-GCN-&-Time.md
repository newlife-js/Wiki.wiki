by 서울대학교 강유 교수님

# Recommendation

## Movie Recommendation
X: set of Customers  
S: set of Items  
R: set of Ratings  
Utility function u: X x S -> R  
![image](https://user-images.githubusercontent.com/86472107/182500825-8a299c6b-ece9-4f0d-84f0-3365e6e5732b.png)
빈 칸들을 어떻게 채울 것인가  

#### gathering known ratings for utility matrix  
- explicit: ask people, 하지만 응답하지 않는 사람들이 많음  
- implicit: learn from user actions(구매 이력, 클릭 유무, 검색 유무)  
#### extrapolate unknown ratings from the known ones  
Utility matrix is sparse  
Cold start: 새로운 아이템이나 user는 rating 정보가 없음  
### Content based
user가 highly-rate한 item과 비슷한 item을 추천
- Item profile(set of features, vector)  
Movies: author, title, actor  
Text: set of important words(TF-IDF)  
- User Profile: weighted average of rated item profiles  
-> cosine similarity로 user와 item 간 similarity 측정  

장점: 다른 user data 필요 없음, 특이 취향 user에게 추천 가능, new&unpopular items 추천 가능, 설명 제공 가능  
단점: feature를 찾는 게 어려움, 새로운 user에게 추천 어려움, overspecialization(user 취향 밖의 item은 추천 불가능)  

### Collaborative Filtering
유사한 rating을 매긴 user들의 set(N)을 고려하여 추천  
- user-user CF(유사한 user 찾기): rating vector로 similarity 측정  
Jaccard similarity(점수 고려 x) < cosine similarity(점수 고려 ↓) < Pearson correlation coefficient(점수 고려 o)  
user들과의 similarity를 weight로 한 가중 평균으로 rating을 예측  
![image](https://user-images.githubusercontent.com/86472107/182503039-6902a6c2-2110-4c47-93c6-b5410c737882.png)  
x: 예측 유저, y: 비슷한 유저, s: similarity  
- item-item CF(유사한 item 찾기): user 찾기와 같은 개념으로 구함  
같은 metric으로 similarity를 구하고, 아래 식으로 가중 평균 rating 계산  
![image](https://user-images.githubusercontent.com/86472107/182503492-4dcc0eb9-ecf4-4ef3-86d4-35e9392defd4.png)

※ Baseline Predictor  
사람마다 기준이 되는 점수가 다름(전체적으로 낮게 주는 사람, 높게 주는 사람..)  
기준 점수의 차이 만큼을 보정해서 예측하도록 함  
![image](https://user-images.githubusercontent.com/86472107/182504959-acf48340-141a-49fa-9003-f87a6a9702a8.png)

장점: 어떤 종류의 item이든 작동, 다른 사람들의 suggestion 사용 가능  
단점: cold start, sparsity, popularity bias  

■ Complexity: O(#customers)  
-> pre-computation 필요: LSH, clustering, dimensionality reduction  

■ Evaluation  
RMSE, precision at top 10(error in top 10 highest predictions), rank(Spearman's) correlation

#### BellKor Recommender System
Global: 영화의 평균 평점에 baseline predictor 적용  
Local neighborhood: 유저가 이와 비슷한 영화를 좋아하는 지를 적용  
baseline prediction의 similarity 기반 weight average 식을 weight로 치환하여 ML 학습(SSE를 최소화하는 W 학습)  
![image](https://user-images.githubusercontent.com/86472107/182507025-f21da345-2440-4e57-aed9-9f06017b6f2a.png)  


### Latent factor based
Utility Matrix를 Matrix Factorization으로 분해  
(items과 users를 같은 dimension을 가진 각각의 matrix로 분해)  
![image](https://user-images.githubusercontent.com/86472107/182508130-dea69fea-91cd-4bff-bc46-fcc88f929a40.png)
-> rating은 item matrix와 user matrix의 내적으로 표현됨  

Utility Matrix에 값이 모두 차 있어야 SVD 적용 가능  
아래 loss 함수를 활용해서 gradient descent로 풀기  
![image](https://user-images.githubusercontent.com/86472107/182508694-9aa79ee2-0f41-496f-a36a-912fa9255589.png)

#### Regularization
overfitting을 막기 위해 regularization 도입  
![image](https://user-images.githubusercontent.com/86472107/182508977-25ebe471-f75f-42b7-85d2-52621cfc1bb5.png)

#### Bias Extension
user, movie 각각의 bias + user-movie interaction 고려  
![image](https://user-images.githubusercontent.com/86472107/182509343-a6926d89-617f-4fc4-ab6e-c05a2ea55c7a.png)
![image](https://user-images.githubusercontent.com/86472107/182509404-7c228c98-0a14-454f-81f0-7a69fe355bff.png)

※ Temporal Bias: 특정 시간에 평균 평점이 모두 높아졌고, 오래된 영화일수록 더 높은 평점을 받는 경향이 존재  
![image](https://user-images.githubusercontent.com/86472107/182510011-1ced747c-4a6c-42e5-afb0-bd9fc985d794.png)  
-> time dependence 추가  
![image](https://user-images.githubusercontent.com/86472107/182510119-0cbc660f-0c03-4b42-be32-9ec65f9d2821.png)

## Deep Recommendation
### Youtube Candidate Generation
input: 과거에 시청한 video embedding, 검색한 keyword token, 사는 지역, example age, 성별 등등  
softmax: 수많은 동영상에 대한 확률(user vector와 내적이 클수록 높음)  
LSH(nearest neighbor): 내적이 클 것 같은 동영상을 빠르게 고름  
![image](https://user-images.githubusercontent.com/86472107/182513578-cfce6fe1-01a4-43eb-a952-8e40cb049025.png)

※ example age: upload된 지 얼마 안 된 동영상일 수록 클릭 확률이 높음 -> feature로 사용

### Rating Prediction with additional information
item의 추가적인 정보(contents)가 있을 때 rating을 예측  
item vector를 autoencoder로 생성(code vector)  

- SDAE(Stacked Denoising Autoencoder)  
noise를 가한 corrupted input을 본래 input으로 변환되도록 학습  
![image](https://user-images.githubusercontent.com/86472107/182517136-d1a528bd-1ba9-48a7-a7dd-52e922b0a251.png)  
![image](https://user-images.githubusercontent.com/86472107/182517179-fdc3b359-482a-487f-944e-2e6fb0d118ac.png)  
X_c: clean input, X_L: last layer(output)  

![image](https://user-images.githubusercontent.com/86472107/182517467-330e493d-4664-4870-a345-296851d8bb2c.png)  
중간 layer(X_L/2)를 code vector로 사용해서 비슷한 content는 비슷한 item vector를 갖도록 함  

#### MAP(Mean Average Precision)
![image](https://user-images.githubusercontent.com/86472107/182517868-6d990b58-3025-4eff-8ad8-2ebe1f7cde84.png)

### ConvMF
description document에서 주변 단어나 단어의 순서 등을 고려할 수 있도록 convolution 적용  
![image](https://user-images.githubusercontent.com/86472107/182525592-7bf8f17d-573b-4fdb-aa00-cda48853ac3c.png)
![image](https://user-images.githubusercontent.com/86472107/182526395-133c78f8-3789-4601-b04e-7fdfa8d5b310.png)

### GRU4Rec
input: current item ID  
hidden state: session representation  
output: likelihood of being the next item  
![image](https://user-images.githubusercontent.com/86472107/182526863-3f859ddb-2965-4f07-a103-e1075c620467.png)

※ Session-parallel mini-batches  
여러 세션을 하나의 mini-batch에 넣어서 학습  
session의 길이도 다양하므로 여러 session을 이어 붙여서 사용  
![image](https://user-images.githubusercontent.com/86472107/182527506-eb6b58b1-5ea0-4858-8412-af38f0830ccc.png)

※ Negative sampling  
모든 item에 대해서 softmax와 scoring을 계산하는 것은 너무 비효율적  
-> one positive samples + several negative samples  
negative sample은 mini-batch 안에서 뽑음  

#### Loss functions
- cross-entropy
- BPR(Bayesian Personalized Ranking)  
![image](https://user-images.githubusercontent.com/86472107/182528508-2a0521f9-a42c-4b96-80f3-baafa8622e22.png)

- Top1  
![image](https://user-images.githubusercontent.com/86472107/182528533-8fe08d4b-a8ea-42ed-b582-c6f070872b9e.png)
I: { } 안의 조건을 만족하면 1, 아니면 0

## News Recommendation
Popularity/Freshness pattern: 인기 있는 기사와 새로 나온 기사를 선호  
![image](https://user-images.githubusercontent.com/86472107/182529103-b95189d4-323e-4c2c-8e6e-bcf3063b01ee.png)

### PGT(News Recommendation Coalescing Personal and Global Temporal Preferences)
input: news watch history of user u, candidate news articles at time t, contents of news article  
output: ranks of candidates for u, t  
![image](https://user-images.githubusercontent.com/86472107/182529639-3c35583a-78ad-47de-a966-87aa49db7189.png)  
Global temporal preference: time t에 popular하고 fresh한 뉴스들을 하나의 vector로 요약  
Personal preference: 시간 별로 u가 본 뉴스들(session)  

***
# Graph
## Graph Representation Learning
각 node를 embedding하는 학습  
node의 정보와 network 정보를 vector로 표현  
-> anomaly detection, attribute prediction, clustering, link prediction, ...  

#### 어려움
size가 고정되어 있지 않고(구조가 복잡), node 간의 순서도 arbitrary함  

### DeepWalk
Random Walk Based Network Embedding  
![image](https://user-images.githubusercontent.com/86472107/182739559-377e3682-04f9-4339-9a11-37d20bcfa333.png)  
Random walk sequence를 sentence로 보고 word2vec 적용  
Negative sampling을 통해서 가까운 node와 먼 node의 embedding이 다르게 되도록 학습  
![image](https://user-images.githubusercontent.com/86472107/182740135-e321e381-778a-4593-a9cd-82522e01031e.png)

### Node2Vec
network neighborhood끼리 feature space에서 가까이 위치하도록 embedding  
neighborhood의 개념을 더 flexible하게 정의함  

■ Objective function: 인접한 node의 내적이 크도록  
![image](https://user-images.githubusercontent.com/86472107/182740878-6949e83a-3fdb-4646-b955-055045e95805.png)  
-> negative sampling을 통해 효율적으로 학습  

#### Neighborhood 정하는 방법
![image](https://user-images.githubusercontent.com/86472107/182741253-465751ba-cc30-4c3f-927a-e3b70d68e048.png)  
- BFS: Local microscopic view
- DFS: Global macroscopic view

#### Biased (2nd-order) Random Walks
1/p: 이전 노드로 돌아가는 가중치  
1/q: outward node로 가는 가중치(DFS-like)  
1: inward node로 가는 가중치(BFS-like)  
![image](https://user-images.githubusercontent.com/86472107/182741898-3c1de53a-5616-40e7-a001-a4bae3cf1eb8.png)  
p, q를 semi-supervised로 학습  

### SIDE
signed directed network(negative edge가 있는)의 embedding 방법  

#### Theory of Structural Balance
친구의 친구는 친구다  
적의 친구는 적이다  
친구의 적은 적이다  
적의 적은 친구다  
![image](https://user-images.githubusercontent.com/86472107/186143420-eb2270b4-6284-4bf7-bb8e-d3df48dd9375.png)

#### Sign and Direction Aggregation
- Sign aggregation: structural balance 따름  
![image](https://user-images.githubusercontent.com/86472107/182746022-809a88a9-de56-40ea-b743-a3d136c0ad2d.png)  
- Direction aggregation  
![image](https://user-images.githubusercontent.com/86472107/182746061-c5dcfabb-f637-4741-b459-4fdf4f724464.png)

#### Signed Proximity Term and Bias Term
![image](https://user-images.githubusercontent.com/86472107/182746167-14feb825-40e0-410e-8f2e-85a24c914a98.png)  
- Signed Proximity Term: 내적으로 similarity를 표현  
- Bias term: positive/negative edge가 많이 나가는/들어오는 node인지를 보정해줌(connectivity 표현)  

#### Additional Optimization
- Delete one-degree node: one-degree node로 가게 되면 무조건 자신으로 돌아오게 되어있음 -> random walk 전에 삭제  
 -> training time 좋음  
- Pass high-degree node: high-degree node만 너무 접근하게 돼서 오히려 less informative -> random walk에서 가급적 안 가도록    
 -> accuracy 좋음  

***
※ Transductive vs Inductive  
- Transductive: 모든 node(test node 포함)의 feature를 보고 training  
- Inductive: 학습 시점에는 test node의 존재조차 모름, 훨씬 어려움  
## Graph Neural Networks(GNNs)
주변 node로부터 message를 받아서 합치는 과정  
![image](https://user-images.githubusercontent.com/86472107/182750956-9417d4c7-2731-4085-881a-4efded7f68f7.png)

### GCN(Graph Convolutional Network)
![image](https://user-images.githubusercontent.com/86472107/182751251-d4a4de11-fd3d-4b7a-b347-b1dc40010630.png)  
![image](https://user-images.githubusercontent.com/86472107/182751218-6f46b5ee-dee4-4159-85c9-99b3a0cafd0d.png)  

#### Citation Network
Citation 정보를 기반으로 논문 category 맞추는 문제  
![image](https://user-images.githubusercontent.com/86472107/182752310-b83fd77e-3086-43ad-b73c-9cfa04ad45bc.png)  
자기 자신도 참조하도록 A에 I를 더해줌  
D(Degree Matrix): 이웃의 개수, D^-1/2: 역행렬에 루트
-> D^-1/2 A D-1/2: GCN의 per-neighbor normalization 효과    
![image](https://user-images.githubusercontent.com/86472107/182752825-1b52dbb6-0690-4809-b739-520a821756e6.png)

※ Oversmoothing: layer를 깊게 쌓다 보면 멀리 떨어져 있는 수많은 node의 정보를 평균 내기 때문에 node만의 특징이 사라지게 됨  
real-world에서는 node 간 거리(hop)가 작음(평균 4 이하)  

#### Edge Embeddings
edge 자체도 embedding할 수 있음  
![image](https://user-images.githubusercontent.com/86472107/182754544-f24051fa-66d6-4355-abcf-0f40341401c1.png)

### GraphSAGE
self embedding과 neighbor embedding을 concat(이전엔 그냥 더했었음)  
![image](https://user-images.githubusercontent.com/86472107/182755261-d959ad6e-d6c8-4060-ab2a-b11d2598fc6e.png)
#### Aggregate function
- Mean: neighbor 수로 나눔  
- Pool: element-wise mean/max  
- LSTM: neighbor들을 random permutation 해서 LSTM에 넣음  

### GAT(Graph Attention Network)
![image](https://user-images.githubusercontent.com/86472107/182764491-71e49bc4-3cfe-43bf-bc99-2280852a535d.png)  
K: multi-head attention을 적용하여 변동성 줄임  

### Gated GNN
※ layer 많이 쌓았을 때 문제점  
too many parameters, oversmoothing, vanishing gradient  
GCN, GraphSAGE는 2~3 layer에서만 작동  

-> Gated GNN
- parameter sharing across layers  
- recurrent state update  
![image](https://user-images.githubusercontent.com/86472107/182765658-ab6a71f7-30fd-4af9-bd33-a7fa98a6e027.png)  
-> 20 layer 넘어도 작동  

***
# Time Series
## Similarity Search
### Distance Function
- Euclidean, Lp norms  
![image](https://user-images.githubusercontent.com/86472107/182978823-a3cb50be-c998-411a-a4ca-cf40bb7e105b.png)
- Dynamic Time Warping(DTW)  
![image](https://user-images.githubusercontent.com/86472107/182979419-0db6a351-9e0f-4ff1-8205-8785ce3487e9.png)  
![image](https://user-images.githubusercontent.com/86472107/182979503-5ebdb812-26c7-4e41-b7b7-9aca8bd0a602.png)

#### Matrix Profile
time series를 window로 나눔 -> 해당 시점에서의 window와 다른 모든 window와의 차이 중 가장 작은 값을 택하여 새로운 time series 구성  
이렇게 구해진 profile로 abnormal detection, 반복되는 signal 찾기 가능  
![image](https://user-images.githubusercontent.com/86472107/182983870-978d5025-33e8-4878-a909-3fcd58a55837.png)

### Linear Auto Regression
X: 시간에 따른 window input, y: X 다음 값, a: weight  
![image](https://user-images.githubusercontent.com/86472107/182985987-09988a04-60cf-4a94-87ec-edf3c18f2190.png)  
Least square fit으로 구할 수 있음  
![image](https://user-images.githubusercontent.com/86472107/182986093-97d8b155-fe32-4bce-b235-5c148c4e29b3.png)

#### Moore-Penrose Pseudoinverse
Ax=y 방정식을 풀 때, A의 특성에 따라서 다른 A의 inverse를 곱하는 식으로 구함  
![image](https://user-images.githubusercontent.com/86472107/182986331-b20bc4e1-1e6b-4dad-9bef-7652ab14eae9.png)  
SVD로 구할 수 있음  
![image](https://user-images.githubusercontent.com/86472107/182986363-7c7c25f4-08ad-4f9c-a7f4-a29552ae5148.png)

#### RLS(Recursive Least Square)
시간에 따라 X가 추가될 경우 빠르게 a를 업데이트하는 방법  
Gain matrix를 recursive하게 업데이트해서 matrix inversion 없이 빠르게 새로운 a를 구할 수 있음  
![image](https://user-images.githubusercontent.com/86472107/182986506-e0183dcd-5365-40e0-bb5a-f97dea43e407.png)  
![image](https://user-images.githubusercontent.com/86472107/182986564-f77ef59a-5776-48c5-8db0-6e713fb45535.png)

### MLP 기반
#### 1-D CNN
시간축 방향으로만 stride  
![image](https://user-images.githubusercontent.com/86472107/182987481-c7cabbf9-1370-4b21-9898-f5a646f16172.png)

#### Multi-scale CNN(MCNN)
![image](https://user-images.githubusercontent.com/86472107/182989667-987567a2-06cb-4535-aa3d-792040751c45.png)  
Multi-frequency: low-freq filter로 noise 제거(여러 개의 smoothing time series를 만드는 효과)  
Multi-scale: long-term, short-term pattern 다양하게 잡아내도록  
