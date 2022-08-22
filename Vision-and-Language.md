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
- METEOR(Metric for Evaluation of Translation with Explicit ORdering): Precision과 Recall 모두 고려  
![image](https://user-images.githubusercontent.com/86472107/182056355-7c5ce954-bc37-41ee-b701-c9c1bdaf94dc.png)  

- CIDER: TF-IDF기반 scoring
![image](https://user-images.githubusercontent.com/86472107/182056679-f9092a45-9812-466b-adf8-2128c3698d2f.png)  

- SPICE(Semantic Propositional Image Caption Evaluation): n-gram overlap이 필요 이상으로 높은 점수 주는 것 방지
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

## VQA(Vision Question Answering
Image와 question을 input으로 받아서 answer를 출력  
![image](https://user-images.githubusercontent.com/86472107/182267799-3a524f64-9703-4934-ac68-b3d9c91a72a6.png)

### Sub-problems
- Zero-shot learning: training에는 없던 class, 내용(training에 나타나지 않는 복수형, 동의어 등)에 대해서 답할 수 있는가  
- Weakly supervised learning: counting 문제(물체가 몇 개인지를 답하기가 어려움)  

### 구조
![image](https://user-images.githubusercontent.com/86472107/182268469-1b326415-1789-4ba6-af77-e9a51211f707.png)  
- Image encoder: CNN  
- Sentence Encoder: RNN  
- Answer Generation  
Flat Classification: 모든 클래스를 동등하게 취급  
![image](https://user-images.githubusercontent.com/86472107/182268541-99d7d6c1-1615-4e86-a14a-d7c065a1e16f.png)

#### CLEVR Dataset
![image](https://user-images.githubusercontent.com/86472107/182269778-d54329f8-97f8-4279-8f50-08d23427a9f6.png)
+ Compositional generalization 가능한지 test  
![image](https://user-images.githubusercontent.com/86472107/182269845-fbdd6c93-897e-476c-9e8f-e599c33cc36f.png)

#### Evaluation
Accuracy = min{# of humans that said ans/3, 1} (3명 이상이 대답한 답과 같으면 1, 여러 답이 정답일 수 있음)  
![image](https://user-images.githubusercontent.com/86472107/182270234-7be09128-9582-40fe-8476-5c325ed8c93b.png)
-> blue or green이면 acc=1

### IMG+BoW
가장 간단한 base algorithm
![image](https://user-images.githubusercontent.com/86472107/182270197-f25c2f4b-f01d-471f-8f3a-81cbe0ab7754.png)

### Multiple CNNs
Image CNN + Sentence CNN + Multimodal convolution  
![image](https://user-images.githubusercontent.com/86472107/182270687-f9c3e788-a113-4061-a2b7-9e91c5ad1a3e.png)

### VIS_LSTM
Image representation을 LSTM의 첫 word로 넣음  
LSTM의 마지막 cell에 classifier를 달아줌
![image](https://user-images.githubusercontent.com/86472107/182270712-ec966737-3b04-4346-96f4-eab140b3e73a.png)

### Neural-Image-QA
Image Representation을 LSTM의 모든 cell에 넣어줌  
LSTM 자체에서 word를 예측  
![image](https://user-images.githubusercontent.com/86472107/182270854-ddfdb653-d546-4bbc-8ad6-8ab29e15bff7.png)

### Stacked Attention Network
Image CNN + Question CNN(or LSTM) + Attention model  
![image](https://user-images.githubusercontent.com/86472107/182271386-15c82bb2-c388-43ad-8203-55534f64ce64.png)

### Dual Attention Network
Multi-step visual and textual attention models  
![image](https://user-images.githubusercontent.com/86472107/182275329-5ce782b3-2899-4060-970f-dd9c60a5d185.png)
![image](https://user-images.githubusercontent.com/86472107/182275348-edcb435b-1aab-4e40-a00d-1bc0e42c00fc.png)

### Neural Module Networks
여러 종류의 모듈의 조합으로 예측
![image](https://user-images.githubusercontent.com/86472107/182274400-f6400322-86d3-43bb-aa79-aa83c8027a16.png)  
![image](https://user-images.githubusercontent.com/86472107/182274420-3248125b-7bbf-4f4a-8172-26d735479379.png)

### Dynamic Parameter Prediction
Question에 따라서 Image CNN FC의 weight이 달라지도록 함(CNN의 input으로 들어가는 게 아님)  
Hashing을 통해 parameter sharing하도록 해서 parameter 수를 줄임  
![image](https://user-images.githubusercontent.com/86472107/182274637-a5eb7b7e-9424-4d43-ae2d-c55f4d75a6f1.png)

### Multimodal Compact Bilinear Pooling(MCB)
Joint Representation of Image and Question  
concatenation, element-wise multiplication, bilinear pooling(outer-product of two vectors)  
![image](https://user-images.githubusercontent.com/86472107/182275682-b7980a1b-a9ad-4b48-8086-072977c273a6.png)  
bilinear pooling으로 인해 dimension이 너무 커짐  
-> Compact bilinear pooling(count sketch + FFT)  
![image](https://user-images.githubusercontent.com/86472107/182276287-79e4b238-805c-4146-bb17-a99ddeef5f29.png)  

### Relational Network
all pairs of objects 간의 관계를 모델링  
![image](https://user-images.githubusercontent.com/86472107/182278137-6498d171-d2dc-47a4-bca2-f132cc819250.png)  

### FiLM(Feature-wise Linear Modulation)
affine transform을 통해서 neural network output에 adaptively influence...  
![image](https://user-images.githubusercontent.com/86472107/182278570-c8834935-2cea-45d0-91ed-2dc8a5f41fbb.png)  
![image](https://user-images.githubusercontent.com/86472107/182278594-38de28b6-2936-457c-8dcc-356253bd2bdd.png)  

### Bottom-Up and Top-Down Attention Models
Faster R-CNN을 base로 bounding box로 attention을 생성(Bottom-up attention)하여 top-down attention과 결합  
![image](https://user-images.githubusercontent.com/86472107/182280662-a832d61a-460a-4d55-af78-4bf203c60ef7.png)  
- Captioning model: two-level LSTM  
Top-down attention LSTM(region attention) + Language LSTM(caption generation)  
![image](https://user-images.githubusercontent.com/86472107/182280791-38fa119b-71a1-423f-a161-24c1b8108ee5.png)
- VQA model
![image](https://user-images.githubusercontent.com/86472107/182280950-5528c13d-60ba-4d34-8c08-1fa477e4f442.png)

### RUBi(Reducing Unimodal Biases)
preventing biases by masking predictions  
question만으로도 answer를 추론할 수 있는데, 이 과정에서 mask를 뽑아내서 VQA model의 bias를 reduce하도록 함  
-> question만으로 추론할 수 없는 example에서 loss가 더 크므로, 이런 example들에 더 집중하여 학습할 수 있도록 함  
![image](https://user-images.githubusercontent.com/86472107/182282300-01fd1f98-ed6a-4c67-acad-cc0c5bc6e0a6.png)


## MultiModal Representation Learning

### VL-BERT(Visual-Linguistic BERT)
Linguistic: features from subwords  
Masking된 subwords / Zero-out된 RoI의 class를 예측  
![image](https://user-images.githubusercontent.com/86472107/182283183-e192123a-d45d-4025-894b-0de219d0fa18.png)
Visual: RoI features extracted from object detectors in images  

### VirTex
high-quality annotation을 사용하여 pretrain하여 transfer  
![image](https://user-images.githubusercontent.com/86472107/182284328-c9ea723b-1765-4ce1-8d3f-379a9b9a7641.png)  
[Desai21] K. Desai, J. Johnson: VirTex: Learning Visual Representations from Textual Annotations. CVPR 2021  

### SOHO(Seeing Out of the bOx)
encoding된 image의 각 grid를 Visual dictionary의 index로 채워 넣어서 embedding feature를 구성  
text embedding과 concat하여 BERT에 입력  
![image](https://user-images.githubusercontent.com/86472107/182284658-1702b813-abae-4ece-b340-79325f2b7be8.png)  
[Huang21] Z.Huang, Z.Zeng, Y.Huang, B.Liu, D.Fu, J.Fu: Seeing Out of tHe bOx: End-to-End Pre-training for Vision-Language Representation Learning. CVPR 2021

### Multi-Modal Contrastive Learning
![image](https://user-images.githubusercontent.com/86472107/182285471-b1aa15d0-d97a-4f2e-a962-33ab2d61fb78.png)
![image](https://user-images.githubusercontent.com/86472107/182285489-b6d9dabf-4eca-4df9-b390-0067237ece1b.png)



