by 서울대학교 하순회 교수님

### CNN Complexity
'# of MAC operations: fH x fW x N x (KxKxC)  
'# of filter weights: K x K x C x N

## CNN SW 최적화
#### GEMM(GEneral Matrix Multiplication)
convolution을 matrix multiplication으로 변환  
![image](https://user-images.githubusercontent.com/86472107/185544518-f721a591-5b6a-4521-8e13-cd19e7d795d8.png)  
![image](https://user-images.githubusercontent.com/86472107/185544572-206d0ff7-1ccd-4bdd-9bde-2c29b1180c6f.png)  

#### Winograd
vector를 im2col 변환을 한 후에 아래와 같은 식으로 convolution 계산  
filter(g0, g1, g2)는 고정되어 있기 때문에 아래 식의 (g0+g1+g2)/2 등의 식은 한 번만 계산하면 됨(재사용)  
![image](https://user-images.githubusercontent.com/86472107/185545468-59deea54-8133-4c8c-8cd3-14b2f480527e.png)

#### Low Rank Approximation
큰 필터를 여러 개의 작은 필터로 근사하는 방법  
![image](https://user-images.githubusercontent.com/86472107/185548400-fa6b5f18-e563-47fa-932a-85edcb74e92d.png)

#### Tucker Decomposition
KxK 크기의 필터 x 큰 수의 input/output 채널(Ci, Co)  
-> 1x1 convolution을 이용해서 KxK의 필터의 채널 수(C'i, C'o)를 줄이는 방법  
![image](https://user-images.githubusercontent.com/86472107/185550448-c19f9931-d9b2-421b-95cb-a93f6ff2fcca.png)


![image](https://user-images.githubusercontent.com/86472107/185550424-a66b4b01-4f7c-4af6-92ce-de832575e33f.png)
![image](https://user-images.githubusercontent.com/86472107/185550471-5e77b1e4-31fe-404b-97a8-e9fc661d347a.png)
![image](https://user-images.githubusercontent.com/86472107/185550498-2d50fecb-48b8-414f-bddd-66ccc6acd0ad.png)

