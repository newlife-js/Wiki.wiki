# Convolutional Neural Networks for Visual Recognition
(https://cs231n.github.io/)

## Image Classification
■ 어려움: 
 1) Viewpoint variation: camera 위치에 의한 variation
 2) Scale variation: object의 크기
 3) Deformation: object 형태의 변화
 4) Occlusion: object의 일부만 보이는 경우
 5) Illumination conditions: 빛 조건
 6) Background clutter: 배경에 섞여들어가는 경우
 7) Intra-class variation: 같은 class에 속해 있어도 형태가 다름

### Nearest Neighbor Classifier
distance가 가장 작은 training sample의 class를 선택

#### K-Nearest Neighbor Classifier
distance가 가장 작은 K개 training samples의 class 중 가장 많은 class를 선택  
K가 클수록 smoothing되는 효과(better generalization)

##### 장점: 구현과 이해가 쉬움, 학습에 시간이 안 듦
##### 단점: test에 시간이 너무 많이 듦, pixel-based distance는 실제로 잘 안 먹힘(shift, scale variation 등), 항상 training set을 들고 있어야 함

■ Cross-validation: hyperparameter를 정하기 위한 학습을 test set을 포함해서 하면, overfit 발생할 가능성이 있음 -> training set에서 validation set을 random으로 구성하는 것을 반복하며 최적의 hyperparameter를 찾아감


***
### Linear Classification
#### Score function: data를 class score로 연결시켜주는 함수(여기서는 W*x + b)
 - 학습한 후에는 training set은 버리고 score function만 가지고 있으면 됨
 - W의 각 row가 각 class의 score function이 됨
![image](https://user-images.githubusercontent.com/86472107/162129424-a8001b4f-118b-4203-8df6-4994147e31ea.png)

■ Image Preprocessing: normalization이 꼭 필요(zero-centering, 0~1 등)

#### Loss(cost) function: predicted와 real class의 차이를 정량화하는 함수
1) Multiclass SVM Loss: correct class에 대한 score가 incorrect class에 대한 score보다 특정 &Delta; (margin)만큼 크기를 원한다는 의미의 loss(hinge loss)  
![SmartSelect_20220407-145456_Chrome](https://user-images.githubusercontent.com/86472107/162129986-c572985f-82ba-473d-bc16-3c9ba5565feb.jpg)
■ Regularization: 같은 결과를 내뱉는 W들은 무한히 존재함(ex: W의 상수배)
 -> regularization loss(&lambda;R(W))를 기존 loss에 더함
![SmartSelect_20220407-152713_Chrome](https://user-images.githubusercontent.com/86472107/162134268-57a4147d-e81c-40ce-a25c-3069939f3c2c.jpg)
- regularization term에 의해 &Delta;의 크기는 효과가 없어짐 -> 보통 1로 고정

***
### Softmax Classifier
score function: softmax function  
loss function: cross-entropy function  
![SmartSelect_20220408-151511_Chrome](https://user-images.githubusercontent.com/86472107/162375761-8aaba6ff-7703-42c9-9a7a-db5720a46a3f.jpg)

■ SVM vs Softmax
![SmartSelect_20220408-152024_Chrome](https://user-images.githubusercontent.com/86472107/162376353-b0064a1e-cac3-4006-bebc-ec01d3f6a57a.jpg)

***
### Optimization
loss를 최소화하는 W를 찾는 것
1) Random search: W를 랜덤으로 변화시키면서 가장 loss가 작은 W를 찾음  
2) Random local search: 랜덤으로 변화시킨 W가 loss를 줄이는 방향으로만 진행  
3) Gradient descent: loss function의 기울기를 따라서 loss를 줄이는 방향으로 진행  
* Mini-batch GD: 모든 dataset에 대해 loss를 계산하고 W를 업데이트하는 것은 오래 걸리므로, batch로 dataset을 나누어 mini-batch마다 업데이트
* Stochastic GD(SGD): 1 sample마다 업데이트

❗ W의 차원당 h를 더해 loss를 구해 gradient를 계산하는 numerical gradient는 효율 너무 떨어짐 -> loss function은 W의 함수이므로 공식 자체만으로 계산을 하는 analytic gradient 사용
후에 analytic gradient와 numerical gradient이 차이가 없는 지를 확인하는 gradient check 필요

🔲 단순히 gradient로만 optimization을 진행한다면 local minima 혹은 saddle point에 갇힐 수 있음, W의 차원별로 loss의 변화 크기가 차이가 나면, 큰 차원에서는 크게 jittering하고, 작은 차원에서는 너무 천천히 움직일 수 있음. -> Momentum 적용
- Momentum:기존 움직이던 속도에 gradient를 합한 만큼 update
- Nesterov Momentum: Momentum에 의해 이동한 위치에서의 gradient를 반영하여 update
- Adagrad: learning rate를 차원별 grad_squared의 historical sum의 sqrt로 나누어줌(차원별 steep/flat 차이를 해소시켜줌)
- RMSProp: grad_squared에 decay_rate 적용
- Adam: Momentum + AdaGrad


***
### Back Propagation
chain rule을 이용해 gradient를 쉽게 계산하는 방법
![SmartSelect_20220412-175946_Chrome](https://user-images.githubusercontent.com/86472107/162922857-ab4bbf2b-5db4-44e5-b893-f2e653ab6ca0.jpg)
- 더하기: 양쪽으로 똑같이 분배
- 곱하기: 양쪽 swap
- max: max값을 가진 쪽으로 route, 아닌 쪽은 0

* staged computation: chain rule을 쉽게 적용하기 위해서 식을 이해하기 쉬운 stage로 나누어 gradient를 계산

***
### Neural Network
model의 구조를 neuron의 연결로 구조화한 방법  
> x: input signal(@ dendrites)  
> wx + b: @ cell body  
> f: activation function  
> f(wx+b): output signal(@ axon)

❗ Linear classifier를 single neuron으로 표현 가능

#### Activation function
Neuron의 각 단계에 non-linearity를 부여하기 위한 함수  

1) Sigmoid: 1/(1+e^-x) (0~1 범위)
> saturation: 양끝에서 saturation되기 때문에 gradient가 vanishing할 수 있음, weight initialization에 주의 필요  
> not zero-centered: neuron으로 들어오는 데이터가 모두 positive라면 backpropagation동안 w가 모두 positivie이거나 negative이기 때문에, 최적의 해를 찾기 위해 불필요한 zig-zag 방식의 weight update가 생길 수 있음.  

![image](https://user-images.githubusercontent.com/86472107/163077290-a19227ec-4837-4e1d-aed1-b1d2c4aa4781.png)

2) Tanh: saturation / zero-centered

3) ReLU: max(0,x)
> saturation 문제 해결 -> 빠르게 최적의 해를 찾아감  
> sigmoid, tanh에 비해 연산이 간단  
> Dying ReLU: 음수를 가진 신호들은 살아날 수 없음...  

4) Leaky ReLU: dying ReLU를 해결하기 위해 음수에도 기울기를 작게 줌  
❕ PReLU: 각각의 neuron별로 slope를 parameter로 줌

5) Maxout: max(w1x+b1, w2x+b2), ReLu의 일반화 버전

❗ ReLU를 쓰되 learning rate을 신경 쓰고, Leaky ReLU나 Maxout을 시도, Sigmoid는 절대 사용하지 말고, tanh는 사용해도 ReLU보단 안 좋을 것

#### Data Preprocessing
- Mean subtraction: zero centering
- Normalization: std로 나누기 / max-min으로 나누기
- PCA(Principal Component Anlaysis): 차원 축소
- Whitening: PCA된 데이터를 normalization

#### Weight Initialization
> all-zero(x): 모든 뉴런이 같은 output을 내놓는다면, backprogation도 모두 동일하게 진행됨  
> small random numbers: zero-centered된 small gaussian  
> calibrating variances: input의 숫자가 많아지면 variance도 커지므로, 1/sqrt(n)으로 calibration 해줌  
> sparse initialization: 적은 숫자의 뉴런들만 randomly connected되고, 나머지는 0  

* Batch Normalization: Batch 간의 layer별 데이터 분포가 달라지는 것(Internal Covariant Shift)을 방지하기 위해 fully connected layer 바로 뒤(혹은 non_linearity 이전)에 배치의 평균과 분산을 이용해 normalization을 진행

* Regularization: Overfitting을 줄이기 위해 weight의 크기를 loss function에 더해서 제한하는 방법
> L2 regularization: weight의 제곱합 * &lambda;  
> L1 regularization(Elastic Net regularization): weight의 절대값의 합 * &lambda;, sparse하게 만드는 효과  
> Max norm constraints: loss function에 더하는 대신 각 뉴런에서의 weight 절대값의 합에 제한을 둠  
> Dropout: 뉴런을 drop하지 않고 살릴 지를 확률 p로 지정해서, 특정 뉴런만 학습에 사용되도록  