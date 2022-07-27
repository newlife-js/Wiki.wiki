by KAIST 서민준 교수님

## Machine Reading Comprehension(MRC)
주어진 지문을 이해하고, 주어진 질의의 답변을 추론하는 문제  

### MRC Datasets 종류
- Extractive Answer Datasets: 질의에 대한 답이 항상 주어진 지문의 segment(span)로 존재  
(지문에 해당 단어가 그대로 존재하는 경우)  
- Descriptive/Narrative Answer Datasets: 답이 지문 내에서 추출한 span이 아닌, 질의를 보고 생성된 sentence(free-form)의 형태  
- Multiple-choice Datasets: 질의에 대한 답을 여러 개의 answer candidates 중 하나로 고르는 형태  

#### Challenges
- 단어들의 구성이 유사하지는 않지만 동일한 의미를 가지는 경우  
- 답이 지문에 없는 경우  
- Multi-hop reasoning(여러 개의 documnet에서 supporting fact를 찾아야지만 답을 찾을 수 있는 경우)  

※ KorQuAD: 질의응답/기계독해 한국어 데이터셋  

### Extraction-based MRC
#### Metric
- Exact Match Score: GT와 character가 같으면 1, 아니면 0
- F1 score: GT와의 token overlap을 F1으로 계산  
![image](https://user-images.githubusercontent.com/86472107/181143651-f4085525-2e67-499e-be4d-3272f6c295a0.png)

#### Preprocessing
- Context와 Question을 concatenation  
- Tokenization + Special Token(CLS, SEP, UNK, PAD 등)  
- Attention mask: 입력 sequence에서 필요한 정보가 있는 부분을 1로, 아닌 부분을 0으로(PAD, 질문 등)  
- 정답 token의 위치 표현  
- 출력 레이어 구성  
![image](https://user-images.githubusercontent.com/86472107/181145402-499fda0c-4705-4282-8a26-83db68484327.png)

#### Pre-training & Fine-tuning
BERT로 Contextualized Embedding을 구성(pre-training)  
각 토큰이 답의 시작 토큰일 확률 / 끝 토큰일 확률을 출력하도록 classification(fine-tuning)  

#### Post-processing
- 불가능한 답 제거하기(end가 start보다 앞에 잇는 경우, position이 context에 속하지 않는 경우 등)  
- score(logit)이 가장 큰 예측을 출력  

***
## Passage Retrieval
질문에 대한 답을 포함한 문서(passage)를 찾는 것  
![image](https://user-images.githubusercontent.com/86472107/181169370-8c0b49c3-3ea3-4786-9181-642423e33df8.png)  

#### Overview
query와 passage를 임베딩한 뒤 유사도로 랭킹을 매기고, 가장 높은 passage 선택  
![image](https://user-images.githubusercontent.com/86472107/181169804-b88d6f21-8082-48c1-879e-64780d32541d.png)

### Sparse Embedding
0이 대부분인 vector로 embedding  
- Bag-of-Words: 단어가 존재하면 1, 없으면 0(n-gram을 사용하기도 함)  
단어가 많아질수록 space 증가, n-gram의 n 커질수록 증가  
- TF-IDF(Term Frequency - Inverse Document Frequency): 단어의 등장 빈도와 단어가 제공하는 정보의 양으로 가중치 부여  
TF: 단어 등장 횟수 / word 수(or 1)  
IDF: log(document 수 / 단어가 등장한 document의 수)  
쿼리와 문서의 TF-IDF 내적으로 유사도를 계산할 수 있음  
![image](https://user-images.githubusercontent.com/86472107/181175241-5c206b14-153d-4f9b-845f-4c2011d12666.png)
※ BM25: TF-IDF를 바탕으로 문서의 길이까지 고려한 scoring  
![image](https://user-images.githubusercontent.com/86472107/181175393-290c5e3a-c8a2-4d42-9659-149847b71278.png)

### Dense Embedding
