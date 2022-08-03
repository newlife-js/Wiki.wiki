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
description documnet에서 주변 단어나 단어의 순서 등을 고려할 수 있도록 convolution 적용  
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


