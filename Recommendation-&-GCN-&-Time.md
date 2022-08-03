by 서울대학교 강유 교수님

# Recommendation

### Movie Recommendation
X: set of Customers  
S: set of Items  
R: set of Ratings  
Utility function u: X x S -> R  
![image](https://user-images.githubusercontent.com/86472107/182500825-8a299c6b-ece9-4f0d-84f0-3365e6e5732b.png)
빈 칸들을 어떻게 채울 것인가  

#### gathering know ratings for utility matrix  
- explicit: ask people, 하지만 응답하지 않는 사람들이 많음  
- implicit: learn from user actions(구매 이력, 클릭 유무, 검색 유무)  
#### extrapolate unknown ratings from the known ones  
Utility matrix is sparse  
Cold start: 새로운 아이템이나 user는 rating 정보가 없음  
- Content based: user가 highly-rate한 item과 비슷한 item을 추천
Item profile(set of features, vector)
> Movies: author, title, actor  
Text: set of important words(TF-IDF)

User Profile: weighted average of rated item profiles  
![image](https://user-images.githubusercontent.com/86472107/182502001-e2500fa4-d3bb-43e5-a1e2-fdeb4216bc09.png)


- Collaborative

- Latent factor based

- evaluating extrapolation methods