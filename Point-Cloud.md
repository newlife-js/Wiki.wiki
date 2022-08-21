by 중앙대학교 권준석 교수님

### 3D Representation
![image](https://user-images.githubusercontent.com/86472107/179124484-c2d031f0-11ca-440b-8847-17dceb8eeee3.png)  
1. Volume(Voxel): 박스를 이용해서 표현
- Three-dimension grid -> high memory usage
- 3D convolution -> many parameter
- Surface smoothing 필요
2. Mesh: Triangle mesh를 통해 표현(3 vertex, 3 edge)
- 순서가 달라도 같은 삼각형(Permutation invariance)이지만 DL에서는 같은 삼각형으로 인식하기 어려움  
3. Point Cloud: point로 표현
- raw sensor data와 유사, efficient memory usage
- Weak geometric relations: point 간의 관계를 표현하기 어려움
- Surface smoothing 필요

## Point Cloud Classification
#### Conventional Method
![image](https://user-images.githubusercontent.com/86472107/179129368-bbee7acd-ddf2-47f8-9640-66602893107e.png)  

#### Permutation Invariance
point의 순서와 상관없이 같은 결과를 출력해야 함  
Permutation Invariance Model: CNN, RNN은 순서와 관계가 있음 -> MLP  
Permutation invariance Function: Symmetric function을 설계(+, max 등)  
Sorting: Ordered set

### PointNet
End-to-end learning for scattered, unordered point data  
Unified framework for various tasks(classification, part segmentation, semantic segmentation)  
Conventional method와 다르게 point cloud를 직접 handling  
#### Permutation Invariance
MLP와 Max pooling을 사용해 permutation invariance 해결  
![image](https://user-images.githubusercontent.com/86472107/179131057-53669b47-9d77-41f6-97f3-0b24b239bc9b.png)  
PointNet이 Voxel 이용한 방법보다 무조건 성능이 뛰어나다는 것이 증명되었음..  
classification에 핵심적인 critical point를 잘 뽑아내고, noise가 추가되어도 크게 영향받지 않음  
![image](https://user-images.githubusercontent.com/86472107/179132153-0b94b930-ef91-42b8-82f7-9ab684af01dc.png)  
#### Geometric Invariance
Geometric Transformation(Translation, reflection, rotation, glide reflection)에 영향 받지 않도록 canonical space mapping    
3x3 transform matrix(T-net)를 이용해 해결  
![image](https://user-images.githubusercontent.com/86472107/179132433-4094e293-d031-4b05-a4f4-6b0e1d5c1889.png)  

![image](https://user-images.githubusercontent.com/86472107/179132847-e3c4c270-9705-4ed0-8212-cad1a6e19afd.png)

#### PointNet Segmentation
local embedding에 global feature을 붙여서 포인트별로 classification을 수행  
![image](https://user-images.githubusercontent.com/86472107/179136226-56594213-7f56-4d75-8f5c-aa2ffa88c528.png)
skip link와 16-class indicating one-hot vector를 추가해 성능을 높일 수 있음 
![image](https://user-images.githubusercontent.com/86472107/179136399-a95ca70c-6eb3-4962-889b-3c6cb384a1e6.png)

※ 한계: CNN이 아닌 MLP를 이용하기 때문에 local context를 잘 반영하지 못함

### PointNet++
Hierarchical version of PointNet  
- Set abstraction layer을 반복: sampling layer + grouping layer + PointNet layer  
local regions에 대하여 PointNet을 사용(Convolution과 비슷한 효과)  
![image](https://user-images.githubusercontent.com/86472107/179138242-4f640e6b-44da-4edf-b7f2-ff204f6c7d29.png)

- Density adaptive layer: non-uniform sampling density에 robust하도록 density에 따라 다르게 처리하도록  
MSG(Multi-scale grouping): 스케일을 다르게 하면서 grouping하여 concat  
MRG(Multi-resolution grouping): resolution을 다르게 하면서 grouping하여 concat  
![image](https://user-images.githubusercontent.com/86472107/179140446-a6780f81-9b43-479b-974a-d5e60248171c.png)

※ Non-euclidean space를 사용해 더 좋은 성능을 낼 수 있음

### 3D Point Cloud Generation
noise vector로부터 point cloud를 생성하는 task  

#### l-GAN
Auto-Encoder의 latent vector를 GAN의 input으로 사용하여 generation  
![image](https://user-images.githubusercontent.com/86472107/179152301-2df47e8b-a74d-4c1a-a851-baa50ebf35a3.png)
latent spaces가 GMM(Gaussian Mixture Model)을 따르도록 학습  

#### r-GAN
Raw point cloud GAN(Vanilla GAN을 Point Cloud에 적용)  
![image](https://user-images.githubusercontent.com/86472107/179153208-319a7842-f309-4c57-8886-72b0f1094b79.png)

#### AE의 장점
latent space의 linearity를 사용해서 다른 두 object 사이의 interpolation 가능(의자의 다리길이 variation)  
(+/-) 연산을 통해 원하는 특징을 넣거나 뺄 수 있음(팔걸이 유무)  
partial input 으로부터 output을 얻을 수 있음

## Graph Neural Networks
Adjacency Matrix(A): node 간의 연결이 있으면 1, 아니면 0  
Degree Matrix(D): node 별로 연결된 인접 node의 수를 대각행렬로 나타냄  
![image](https://user-images.githubusercontent.com/86472107/179432352-3bc3bc5b-cc9e-4d02-8ffd-53ea32958787.png)  
Laplacian Matrix(L): node들 간의 차이점을 나타내는 행렬(L = D - A )  
![image](https://user-images.githubusercontent.com/86472107/179432608-bd365c1a-c94b-422b-bcdc-22c61ec9f5ac.png)  
Feature Matrix(H: NxF): N=node 수, F=feature 수  

### GCN(Graph Convolutional Networks)
Adjacency matrix에 self loop(항등행렬)을 더함  
Degree matrix를 이용해 Adjacency matrix를 normalize함  
![image](https://user-images.githubusercontent.com/86472107/179435056-1b27ad5c-539b-4f1b-8f2f-f845b1c3160c.png)
![image](https://user-images.githubusercontent.com/86472107/179435302-7898a1af-251c-4745-a35a-a6e674cf1908.png)
![image](https://user-images.githubusercontent.com/86472107/179435561-efb922ad-356e-44ae-b846-bc3a04c85103.png)

※ Depth를 늘리면 오히려 성능이 떨어지는 문제  
over-smoothing: 처음 layer의 정보를 잊어버리기 때문  
-> Initial Residual + Identity Mapping 추가(GCN2)  
![image](https://user-images.githubusercontent.com/86472107/179435994-92bd86a3-6055-42a3-bb6a-5d646c027114.png)

#### GraphSAGE
stochastic sampling + flexible aggregation(mean, pool, LSTM)  
![image](https://user-images.githubusercontent.com/86472107/179436265-6b0203f2-3aed-45ec-8585-76d3f1bbc6ef.png)  
![image](https://user-images.githubusercontent.com/86472107/179436321-ce8bb87f-cdb6-431e-8325-9f4b6b3bcadb.png)

### PointNet + GCN
MLP에 GCN layer를 추가  
![image](https://user-images.githubusercontent.com/86472107/179437643-d51cc5fb-865c-4d29-bc8b-2542ce68a115.png)

#### EdgeConv
Captures local geometric structure while maintaining permutation invariance  
layer마다 KNN을 통해 graph 관계를 dynamically update함  
![image](https://user-images.githubusercontent.com/86472107/179438330-174cbad2-b52e-406a-a27f-fd9f7cd74307.png)  
![image](https://user-images.githubusercontent.com/86472107/179438442-62280957-0011-42f5-8067-6f48554cdc2b.png)

#### LocalSpecGCN
Recursive clustering and pooling을 통해서 node의 수를 줄임  
(max pooling은 정보가 제대로 보존되지 않음)  
![image](https://user-images.githubusercontent.com/86472107/179439439-0a97e3f1-e711-417f-9b8a-d861998eaeb3.png)  
![image](https://user-images.githubusercontent.com/86472107/185788642-e30f7b3a-c783-4255-8656-ed6cc9bbb6d2.png)  

#### knn-GAN
Unsupervised point cloud generation, encoding geometric relations  
기존의 GCN은 adjacency matrix는 고정하지만, knn-GAN은 업데이트함  
![image](https://user-images.githubusercontent.com/86472107/179446019-5fa0e84f-64ce-4077-88b3-acf4203c4903.png)  
Upsampling을 통해서 node의 개수를 늘려나감  

#### Tree-GAN
Tree-structured convolutions  
Frechet point cloud distance metric 도입  
Hierarchical relationship도 표현 가능(knn-GAN은 flat한 정보만 가짐)  
![image](https://user-images.githubusercontent.com/86472107/179447594-be623930-1ecc-4354-aedf-6c1802fb42e1.png)  


