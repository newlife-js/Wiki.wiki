by KAIST 홍승훈 교수님

#### Convolution Recap
![image](https://user-images.githubusercontent.com/86472107/178169224-7fe10c4f-fcfb-4cea-8127-6fdf7b6fd0a7.png)

## Semantic Segmentation
Recognition and pixel-level localization of visual concepts on an image(pixel 단위의 classification)  
![image](https://user-images.githubusercontent.com/86472107/178169651-52196869-de39-4bf7-a07f-5477a1710405.png)  

※ pixel별로 class labeling을 해야 하기 때문에 class^#pixel 만큼의 search space가 큼  

### Early approches
Region-based proposal + classification  
![image](https://user-images.githubusercontent.com/86472107/182265100-ce451061-4ed8-45cb-bf59-a3f94540cd42.png)
#### 한계: region-proposal accuracy에 의해 성능이 결정, classifier / feature extractor 모델이 개별적으로 존재
-> end-to-end, pixel-level network 도입  

### Fully Convolutional Network(FCN)
기존 ConvNet: Convolutional + fully connected layers  
Conv는 input size에 상관없이 가능하나, fc layer는 fixed size 필요  
-> fc layer를 Conv 연산(1x1xC)으로 해석(FCN)  
![image](https://user-images.githubusercontent.com/86472107/178170475-382ea4e6-2642-43e9-83f6-55bace81c20e.png)  

FCN을 sliding window로 순회하면서, pixel별 Score Map을 생성  
![image](https://user-images.githubusercontent.com/86472107/178171627-8dc1d282-2b4c-42fc-b1fa-59ee74455b10.png)
※ Low resolution / fixed receptive field 문제가 있음(10x10 score map)  

#### Receptive Field(Field-of-View:FoV)
convolution된 하나의 pixel의 연산에 사용된 input pixel의 범위

### Encoder & Decoder Network
![image](https://user-images.githubusercontent.com/86472107/178175066-4355ee52-a681-41ce-a92f-81e02502ba5e.png)  
#### Deconvolution
Reconstruct the information from the representation(upsampling)
#### Unpooling
image resolution을 높이기 위해 어떤 pixel로부터 pooling이 된 것인지를 예측하여 해당 pixel로 할당해줌  
unpooling 후 빈 공간을 deconvolution으로 reconstruct  
![image](https://user-images.githubusercontent.com/86472107/178174893-5ef82467-1d58-4227-b515-3badaf8ae0b6.png)

#### Skip Connection
Decoder가 Encoder 중간 과정을 참고(input feature를 concat)하여 input의 detail을 전달 받음  
※ Unet  
![image](https://user-images.githubusercontent.com/86472107/182974327-9ad800eb-a3ec-4518-8a4f-9babd5dcfc79.png)

### Atrous Convolution
FoV가 너무 작으면 모호성이 커짐(바퀴만 보이면 차인지 오토바이인지 모름)  
kernel size를 키우면 parameter가 너무 많아짐  
-> kernel size는 키우지만, 커널의 일부 pixel만 사용  
![image](https://user-images.githubusercontent.com/86472107/178175777-51c25674-e5d2-4d34-b690-cba3c9347d5a.png)

### Spatial Pyramid Pooling
Multi-scale Fov로 pooling한 뒤에 concatenate  
![image](https://user-images.githubusercontent.com/86472107/178176492-97332fff-cb5b-444c-9750-2809afe0b5bc.png)


## Pose Estimation
Identifying position of joints(2d, 3d)  
※ 어려움: pose의 variation이 아주 다양, occlusion, 사람마다 몸이 다름  

#### Pictorial Structure(Deformable Part Model)
![image](https://user-images.githubusercontent.com/86472107/178179807-db026ed1-9646-4cdd-8419-fcceeecf08bf.png)

### DeepPose
CNN 사용해서 human joint를 예측(pixel -> joint 개수(K) * 2(x,y))    
![image](https://user-images.githubusercontent.com/86472107/182974702-32540e9d-e9dd-45d3-a77f-495cc1556112.png)

#### Multi-resolution Heat Map Regressor
x,y를 예측하는 대신 joint의 heat map(score map, KxHxW)을 예측  
![image](https://user-images.githubusercontent.com/86472107/178180566-7228478c-9910-4890-9803-b8ba7dd73727.png)

### Convolutional Pose Machine
※ local evidence(각 관절만 찾기)는 모호성이 큼(개별적으로는 detect하기 어려운 관절들이 존재)  
-> large context: 좀 더 확실한 다른 관절을 참조해서 모호성을 줄일 수 있음  
-> FoV를 키워서 large context를 incorporate할 수 있음  
Iterative refinement of part localization by increasing receptive field  
작은 FoV로 확실한 관절을 찾고 FoV를 키워가면서 모호한 관절들을 찾아감  
![image](https://user-images.githubusercontent.com/86472107/178182498-5ee2e63c-0f83-412b-a205-0b9a99e01027.png)

#### Iterative update of prediction
기본 pose로부터 error feedback을 통해 body part를 옮기는(refinement) 방법을 학습  
![image](https://user-images.githubusercontent.com/86472107/182975323-42d06db3-de96-458d-a630-326c10cd0af0.png)
![image](https://user-images.githubusercontent.com/86472107/182975338-5916174e-901d-443c-a629-f95b505be70d.png)

### Stacked Hourglass
combining global and local cues  
![image](https://user-images.githubusercontent.com/86472107/178182700-9ce8d7e9-2894-4596-9fc0-27c580abb169.png)
각 layer는 encoder-decoder(Unet) 구조  
![image](https://user-images.githubusercontent.com/86472107/182975448-03a092a4-957c-4671-b25a-de8c67debb95.png)

***
## Generative Models
True data distribution을 따르는 output을 만들어내는 모델  
※ Loss function: KL Divergence -> cross entropy  
![image](https://user-images.githubusercontent.com/86472107/178385600-3829d1be-bcd7-4c4e-a93f-c7ce3fe16ace.png)
true distribution을 알 수 없기 때문에 sample을 이용해 근사함  
![image](https://user-images.githubusercontent.com/86472107/178385904-4f12afcf-d539-4244-8349-847ef72749b7.png)

#### Auto-Regressive Model(AR)
Chain-rule 이용해 factorization
![image](https://user-images.githubusercontent.com/86472107/178387037-b28b38d8-4bfe-470d-8aab-c2f975c52b83.png)
-> maximizing factorized likelihood  
sequential data 처리에 좋음  

#### Variational AutoEncoder(VAE)
raw 원본 데이터(image 등)는 쓸모 있는 정보만 가지고 있지 않음  
-> 최대한 쓸모 있는 정보만 갖고 있도록 compact representation(Latent Space)하는 것이 encoding  
※ latent vector의 유용성  
interpolation 및 feature의 조작이 가능  
![image](https://user-images.githubusercontent.com/86472107/183007874-ba132bff-ba76-40a3-802b-8aa8d9629ee6.png)

하지만, latent space는 우리가 만들어낸 space이기 때문에 latent space의 분포 z~p(z)를 알 수 없다.  
-> latent space의 element가 Gaussian 분포를 따른다고 가정(규정의 느낌인 듯?),  
encoder가 &mu;와 &sigma;를 생성하도록 학습  
-> latent space는 p(z) ~ N(0, 1) 정규분포를 &mu;와 &sigma;를 사용하여 Gaussian 분포로 만든 것  
![image](https://user-images.githubusercontent.com/86472107/178396569-fdcf4efd-fd3a-46dc-ae08-05a9787123fd.png)  
![image](https://user-images.githubusercontent.com/86472107/178396604-e81398cf-5c50-4bcc-824d-d012afdb492a.png)
likelihood를 lower-bound로 optimization  
loss function의 첫 번째 항은 reconstruction error, cross-entropy 혹은 L2 distance로 해석할 수 있음  
![image](https://user-images.githubusercontent.com/86472107/183010419-8924f0c5-2eb2-44c2-9825-dd23727899da.png)  
KL Divergence 항은 q(z|x)의 분포가 p(z)의 분포와 같아지길 원함  
-> p(z)를 정규 분포로 정했으므로, encoder가 정규 분포를 따르는 latent space를 생성하도록 학습  
아래 유도와 같이 &mu;와 &sigma;만으로 계산이 가능  
![image](https://user-images.githubusercontent.com/86472107/183011258-ee5002e2-43c5-4311-8ba2-e4b901f8e050.png)



### Generative Adversarial Network(GAN)
Discriminator: real / fake 판별  
Generator: discriminator를 속이기 위한 output 생성  
![image](https://user-images.githubusercontent.com/86472107/183024580-8c111d21-14bf-4e73-9f6d-57e061a8358d.png)

#### minmax objective function
![image](https://user-images.githubusercontent.com/86472107/178399380-b985ef85-f1e9-414e-a2ca-1ebfa8908b9a.png)

