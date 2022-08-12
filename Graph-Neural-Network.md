by 연세대학교 여진영 교수님

### Classical ML tasks in Networks
- Node Classification: node의 타입 예측
- Link Prediction: 두 node가 연결되어있는지
- Community Detection: node들의 cluster identification
- Network Similarity: 두 network가 얼마나 비슷한지

### Feature Learning
Goal: Efficient task-independent feature learning for ML in networks  
Symbolic network를 공간 vector로 변환  

### Inputs
- Homogeneous graph: node들이 같은 type의 object로 이루어진 경우
- Heterogeneous graph: node들이 다른 type의 object로 이루어진 경우(예: actor-movie-director)
- Graph with auxiliary information
- Graph constructed from non-relational data

### Embedding Nodes
Node를 공간 vector로 변환  
![image](https://user-images.githubusercontent.com/86472107/177082304-70bf3bd4-9fe7-4ec8-b3a5-a1e42445f145.png)  
![image](https://user-images.githubusercontent.com/86472107/177082328-91ed9cc6-4f8a-41de-bc76-016ace950ac4.png)  

#### Shallow Encoding
encoder is just an embedding-lookup  
node에 embedding matrix Z를 곱하는 방식  
![image](https://user-images.githubusercontent.com/86472107/177082508-29ee4546-181b-4d1f-b211-c855c1fbcbe5.png)

#### Node Similarity
1. Adjacency-based similarity  
node u와 v의 embedding의 내적으로 edge existence(adjacency matrix의 u,v element)를 근사  
![image](https://user-images.githubusercontent.com/86472107/177082614-957de210-164e-41f9-bc8e-9bcc8e518f1f.png)  
**단점**: O(V^2) runtime, direct/local connection만 고려
2. Multi-hop similarity  
![image](https://user-images.githubusercontent.com/86472107/177082749-83c98023-d8c9-4e7e-8f51-8f4acf0fb994.png)  
![image](https://user-images.githubusercontent.com/86472107/177082794-48f7a46c-4bb6-43c8-a410-d6171e668451.png)  
기본적으로 S_u,v를 Adjacency matrix의 k곱(A^k_u,v)으로 씀  
Jaccard similarity(k-hop 내에서 u,v가 공유하는 node의 수)를 사용하기도 함  

3. Random-walk Embeddings  
[참고](https://velog.io/@tobigsgnn1415/Node-Embeddings#3-2-%EB%9E%9C%EB%8D%A4%EC%9B%8C%ED%81%AC%EB%9E%80)  
node u에서 v로 가는 random walk(node sequence)의 확률을 추정하고, random woalk statistics를 encodiing하는 embedding을 optimize함  
node u, v가 전체 random walk(모든 node에 대한 random walk)에서 u와 v가 같이 등장하는 확률이 높다면, 두 node는 가까움  
**장점**: local/high-order neighborhood information을 통합(exprexxivity), random walk에 함께 나타나는 pair에 대해서만 고려하면 됨(efficiency)  

![image](https://user-images.githubusercontent.com/86472107/177445131-e9ae3883-1b1c-431e-83fc-4f4c339075af.png)  
### Deepwalk
[참고](https://medium.com/watcha/%EA%B7%B8%EB%9E%98%ED%94%84-%EC%9E%84%EB%B2%A0%EB%94%A9-%EC%9A%94%EC%95%BD-bc2732048999)  
Random walk를 word2vec의 문장이라고 생각을 하고, input이 one-hot node vector, output이 인접한 node vector로 해서 hidden layer를 embedding으로 사용하는 방법(shallow encoding)  
### Metapath2vec
[참고](https://ericdongyx.github.io/papers/KDD17-dong-chawla-swami-metapath2vec.pdf)  
Heterogeneous network의 node embedding방법  
미리 정의된 meta-path(APA, APVPA 등)로만 transition하는 random walk를 구성하고,  
skip-gram 알고리즘으로 hidden layer를 학습  
![image](https://user-images.githubusercontent.com/86472107/177471633-a936ab47-5858-44d0-a022-c8b60bd45f44.png)  
※ metapath2vec++: node type별로 multinomial distribution(output)을 구성  

### GCN(Graph Convolutional Network)
[참고](https://data-weirdo.github.io/data/2020/09/30/data-graph-08.graph_nn/)  
※ Neighbor aggregation: 주변 neighbor들로부터 NN을 사용하여 정보를 aggregation  
Neighbors로부터의 message를 average하여 NN 적용  
![image](https://user-images.githubusercontent.com/86472107/177477965-b51eb0ae-394d-4536-a8c7-e7bd047ade8b.png)  
![image](https://user-images.githubusercontent.com/86472107/177477996-b66dd709-52d7-426f-aecf-05a641bb3c85.png)  
![image](https://user-images.githubusercontent.com/86472107/177478341-75d039b5-4924-40c8-910f-05cbaf11e847.png)  
GCN: neighbor embeddings과 self-embedding을 통일된 수식으로 합침  
![image](https://user-images.githubusercontent.com/86472107/177478823-daced5a4-3475-48a5-b2a1-bd1d5ac975ea.png)  

### GAT(Graph Attention Network)
Compute the hidden representations of each node by attending over its neighbors
### HAN(Heterogeneous Attention Network)
### GTN(Graph Transformer Network)