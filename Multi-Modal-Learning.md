by 서울대학교 황승원 교수님

## Knowledge Modality
Knowledge를 이해하도록 학습  

### Knowledge Graph Embeddings(KGE)
Knowledge를 graph 구조로 나타내고, low-dimension으로 embedding  
![image](https://user-images.githubusercontent.com/86472107/181660350-045d09e2-89d3-4eba-ab00-85c3d4ec74bf.png)

### Knowledge NLP
Injecting World Knowledge for NLP  

#### Summarization
긴 문장을 짧은 문장으로 요약  
wiki로부터 knowledge를 embedding해서 attention mechanism을 이용해 decoder에 적용할 수 있음  
![image](https://user-images.githubusercontent.com/86472107/181661439-7d391f78-3918-45de-aeb4-96156f7c26a3.png)

※ Hallucination: embedding 상에서는 비슷한 위치에 있지만 사실과는 다른 내용을 generation함  
(예: 퀴리는 turing award를 수상했다)  
-> 이러한 예들을 contrastive learning을 통해 학습해야 함  

### NL-code multilinguality
NL -> source code 변환(Text-code)  
![image](https://user-images.githubusercontent.com/86472107/181666448-ad7eb3d2-5b72-46ce-80ac-38d8a4ec9061.png)

#### 다른 tasks
Semantic Code Search, Code Clone Detection, Code Translation, Code Refinement

#### GraphCodeBERT
![image](https://user-images.githubusercontent.com/86472107/181667108-dbe6399a-a34b-42f4-9086-00ae9ed044a8.png)

### CLWE(Cross Lingual Word Embedding)
서로 다른 언어의 embedding을 각 단어의 위치가 비슷하도록 alignment  
- supervised alignment
![image](https://user-images.githubusercontent.com/86472107/181668267-1cb4b3a7-7ce4-446d-b3fe-5656204fc839.png)
- unsupervised alignment  
단어 사이의 가깝고 먼 관계가(위치의 분포가) 비슷하기 때문에 단어가 주어지지 않더라도 alignment 가능  
![image](https://user-images.githubusercontent.com/86472107/181668563-794fe5cf-532b-49ff-a1e1-59b7110c9f04.png)
비슷한 언어에서 잘 됨  


# Multi-Modal Learning
by 서울대학교 주재걸 교수님  

### CLIP(Constrative Language-Image Pretraining)  
![image](https://user-images.githubusercontent.com/86472107/181684207-76bc83be-8ed3-4c61-b6b8-aefe4d9fa324.png)
![image](https://user-images.githubusercontent.com/86472107/181684373-3b49e38d-e7ea-4e2b-9d9c-02d8b5c1a978.png)
![image](https://user-images.githubusercontent.com/86472107/181685646-9db81f3f-fb05-4b03-9eed-eb365e335906.png)

### Text-to-Image Generation
예) Dall-E  
![image](https://user-images.githubusercontent.com/86472107/181688868-18d8c3db-d6bd-4b37-a64f-8914719a595f.png)

#### Vector-quantized variational autoencoder(VQ-VAE)
![image](https://user-images.githubusercontent.com/86472107/185847520-bcee389f-3f02-4d64-9237-d2b0bcde56e9.png)  
![image](https://user-images.githubusercontent.com/86472107/181690902-364c5551-bd65-408e-bcfe-5a71b24fa827.png)
embedding space(code-book)에 마련해 놓은 8192개의 vector 중에서 encoding된 각각의 vector와 가장 가까운 vector를 골라서 대체함    
![image](https://user-images.githubusercontent.com/86472107/181692408-6f0cc864-b2ac-4c44-b357-d2e392e7d92b.png)  
encoding된 vector가 code-book의 vector와 더 가까워지도록 update  

#### dVAE & Transformer
![image](https://user-images.githubusercontent.com/86472107/185847938-81382cee-7183-4051-9128-85cc2a6575c5.png)



