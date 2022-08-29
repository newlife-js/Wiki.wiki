원하는 wine keyword를 input으로 받아서 wine을 추천해주는 시스템  

Wine Review로 학습  
1. crawling vivino
2. 적당히 preprocessing
 - review에 존재하는 단어의 분포 보기 -> stopword, 주요 word 뽑기
 - 종류, 품종, 나라 등을 제한하기?(와인 분포 보고)
 - 쓸모 있는 review
3. word2vec
4. TF-IDF
5. word embedding * TF-IDF 가중치 = wine embedding
6. wine embedding 간 거리 function
7. retrieval logic(FAISS 같은..)

Tag 데이터(종류, 품종, 나라, winery를 review에 넣거나, TF-IDF에 바로 녹이기?)  
TF-IDF를 넣으려면 review를 종합해서 하나의 sentence로 만들어줘야 할듯?  
쓸모 있는 review를 뽑는 logic(특정 단어 존재 유무?)  


[참고](https://towardsdatascience.com/robosomm-chapter-3-wine-embeddings-and-a-wine-recommender-9fc678f1041e)


BERT로 품종/나라/등을 각각 예측하도록 해서 거기서 나온 것들로 MLP 돌려서 추천해주도록


### EDA
#### review 길이 histogram
![image](https://user-images.githubusercontent.com/86472107/187124987-d571d6c0-743b-42e6-9fa9-b9c8c2494412.png)  
#### wine별 review 개수
30개 이상이 1014/1255  
![image](https://user-images.githubusercontent.com/86472107/187128121-7b853dcb-5a7c-4d28-9b53-da7f4c5bf352.png)
#### Word Count
![image](https://user-images.githubusercontent.com/86472107/187130049-184fbb64-7efc-4d21-81f5-afcc3bb82b6a.png)  
30개 이하 word는 제거하기로 함  
![image](https://user-images.githubusercontent.com/86472107/187130190-4beb13cf-752e-4905-a8a8-e99ae576ada1.png)



