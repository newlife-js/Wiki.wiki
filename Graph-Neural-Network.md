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
![image](https://user-images.githubusercontent.com/86472107/177082614-957de210-164e-41f9-bc8e-9bcc8e518f1f.png)
2. Multi-hop similarity
![image](https://user-images.githubusercontent.com/86472107/177082749-83c98023-d8c9-4e7e-8f51-8f4acf0fb994.png)
![image](https://user-images.githubusercontent.com/86472107/177082794-48f7a46c-4bb6-43c8-a410-d6171e668451.png)
3. Random-walk Embeddings
[참고](https://velog.io/@tobigsgnn1415/Node-Embeddings#3-2-%EB%9E%9C%EB%8D%A4%EC%9B%8C%ED%81%AC%EB%9E%80)
node u에서 v로 가는 random walk(node sequence)의 확률을 추정하고, random woalk statistics를 encodiing하는 embedding을 optimize함  
node u, v가 전체 random walk(모든 node에 대한 random walk)에서 u와 v가 같이 등장하는 확률이 높다면, 두 node는 가까움  

### Deepwalk
### Metapath2vec
### GCN(Graph Convolutional Network)
### GAT(Graph Attention Network)
Compute the hidden representations of each node by attending over its neighbors
### HAN(Heterogeneous Attention Network)
### GTN(Graph Transformer Network)