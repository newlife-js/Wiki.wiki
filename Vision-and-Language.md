by 서울대학교 한보형 교수님  

## Image Caption Generation
![image](https://user-images.githubusercontent.com/86472107/182055489-db70a9c5-206e-4acd-a918-d08cf29f1846.png)
![image](https://user-images.githubusercontent.com/86472107/182055466-9f294817-f790-40ba-91e9-cac4f315cf39.png)

#### COCO Datasets
120K train + validation images  
Instance level sagmentations labels with 91 object classes  
5 captions per image  

#### Metrics
- BLEU(BiLingual Evaluation Understudy): 두 문장 사이의 n-gram overlap의 정도  
![image](https://user-images.githubusercontent.com/86472107/182056133-3533d217-1ca2-4cd7-85d2-271966f8a454.png)
장점: automatic, easy to compute  
단점: n-gram ordering 고려하지 않음, 모든 n-gram을 동등하게 다룸, 내용보다는 형식적인 유사성을 봄  
- METEOR(Metric for Evaluation of Translation 
![image](https://user-images.githubusercontent.com/86472107/182056355-7c5ce954-bc37-41ee-b701-c9c1bdaf94dc.png)
with Explicit ORdering): Precision과 Recall 모두 고려  
- CIDER: TF-IDF기반 scoring
![image](https://user-images.githubusercontent.com/86472107/182056679-f9092a45-9812-466b-adf8-2128c3698d2f.png)  
- SPICE(Semantic Propositional IOmage Caption Evaluation): n-gram overlap이 필요 이상으로 높은 점수 주는 것 방지
dependency parse tree 기반 graph로 object/attribute/relation을 encoding하여 tuple을 만들어 F-score 매김  
![image](https://user-images.githubusercontent.com/86472107/182057315-041f52d5-23f6-4574-b3d7-ce616407b35a.png)

### Show and Tell
Encoder RNN을 CNN으로 대체, Decoder는 LSTM으로  
![image](https://user-images.githubusercontent.com/86472107/182058391-f002dd37-9927-4d5c-8106-f11db4c22928.png)
![image](https://user-images.githubusercontent.com/86472107/182059380-d0bbba27-bf1f-4f2c-94fb-6715998e5b19.png)

### Show, Attention and Tell
LSTM이 visual(spatial) attention을 입력 받음  
![image](https://user-images.githubusercontent.com/86472107/182061174-7c7eb9b4-15e3-4909-bea2-2f5f989a3a0d.png)  
Attention Estimation: image representation과 hidden states의 MLP -> softmax   
![image](https://user-images.githubusercontent.com/86472107/182061307-5ae61bc5-4b8d-46f4-95fa-ece41c8ccb38.png)  
Visual Attention: hard attention(1-hot vector) or soft attention(real-valued vector)  
![image](https://user-images.githubusercontent.com/86472107/182061909-486bbbd7-6e33-4db7-9963-d6af201258d4.png)

### Attention in Encoder
Guidance caption encoder: input image와 비슷한 space에 위치하는 image들의 caption을 가지고 guidance caption을 생성  
![image](https://user-images.githubusercontent.com/86472107/182063224-221cf75b-8e47-4e1c-aff5-14cbc36fb147.png)

### MIXER(Mixed Incremental Cross-Entropy Reinforce)
RL-based sequence-level training  
Decoder = agent, words = environment, model parameter = policy  
![image](https://user-images.githubusercontent.com/86472107/182064565-f3409989-8cea-451b-a50e-c28a0e85b14c.png)

### Policy Gradient Method
여러 metric의 linear combination을 metric으로 사용함  
![image](https://user-images.githubusercontent.com/86472107/182065329-0e89e80a-4d3e-42f7-84e2-e28d5466e9de.png)

