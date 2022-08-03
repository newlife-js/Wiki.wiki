by 서울대학교 강유 교수님

# Recommendation

## Movie Recommendation
X: set of Customers  
S: set of Items  
R: set of Ratings  
Utility function u: X x S -> R  
![image](https://user-images.githubusercontent.com/86472107/182500825-8a299c6b-ece9-4f0d-84f0-3365e6e5732b.png)
빈 칸들을 어떻게 채울 것인가  

### gathering know ratings for utility matrix  
- explicit: ask people, 하지만 응답하지 않는 사람들이 많음  
- implicit: learn from user actions(구매 이력, 클릭 유무, 검색 유무)  
### extrapolate unknown ratings from the known ones  
Utility matrix is sparse  
Cold start: 새로운 아이템이나 user는 rating 정보가 없음  
#### Content based
user가 highly-rate한 item과 비슷한 item을 추천
- Item profile(set of features, vector)
Movies: author, title, actor  
Text: set of important words(TF-IDF)  
- User Profile: weighted average of rated item profiles  
-> cosine similarity로 user와 item 간 similarity 측정  

장점: 다른 user data 필요 없음, 특이 취향 user에게 추천 가능, new&unpopular items 추천 가능, 설명 제공 가능  
단점: feature를 찾는 게 어려움, 새로운 user에게 추천 어려움, overspecialization(user 취향 밖의 item은 추천 불가능)  

#### Collaborative
유사한 rating을 매긴 user들의 set(N)을 고려하여 추천  
- 유사한 user 찾기: rating vector로 similarity 측정  
Jaccard similarity(점수 고려 x) < cosine similarity(점수 고려 ↓) < Pearson correlation coefficient(점수 고려 o)  
user들과의 similarity를 weight로 한 가중 평균으로 rating을 예측  
![image](https://user-images.githubusercontent.com/86472107/182503039-6902a6c2-2110-4c47-93c6-b5410c737882.png)  
x: 예측 유저, y: 비슷한 유저, s: similarity  
- 유사한 item 찾기: user 찾기와 같은 개념으로 구함  
같은 metric으로 similarity를 구하고, 아래 식으로 가중 평균 rating 계산  
![image](https://user-images.githubusercontent.com/86472107/182503492-4dcc0eb9-ecf4-4ef3-86d4-35e9392defd4.png)

※ Baseline Predictor  
사람마다 기준이 되는 점수가 다름(전체적으로 낮게 주는 사람, 높게 주는 사람..)  

#### Latent factor based

- evaluating extrapolation methods