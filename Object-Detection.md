by 서울대학교 김건희 교수님

### Process of Object Detection
1. Specify Object Model
- statistical template: pixel값 gradient의 통계? 분포?로 판별  
![image](https://user-images.githubusercontent.com/86472107/182018003-75bafd17-583d-4548-9a8b-4ea11c7e8213.png)
- articulated parts model: 물체는 detectable한 part로 이루어졌다는 전제 하에 판별  
![image](https://user-images.githubusercontent.com/86472107/182018046-b00df359-5416-455c-ab6e-b55e8e6ebe8b.png)
- hybrid template/parts model: 전체적인 gradient, part 각각의 gradient 등을 모두 참고하여 판별  
![image](https://user-images.githubusercontent.com/86472107/182018099-6e33513c-87c4-4dea-8acc-9e2cc928b995.png)
- 3D-ish model: 물체는 3D planar patches의 collection이라는 전제 하에 판별  
2. Generating Hypotheses
- sliding windows: 작은 window들로 나누어서 각각을 판별  
- voting from patches/keypoints
- region-based proposal: 다양한 size의 region을 찾는 방법(contour, pattern 등으로 판별)
3. Score Hypotheses
SVM과 같은 classifier를 이용하여 각 패치마다 object별 점수를 매김
4. Resolve Detections
- Non-max suppression: 스코어가 max가 아닌 object는 skip  
![image](https://user-images.githubusercontent.com/86472107/177892599-5179ae11-9202-45f5-8a54-0f08eb0d592b.png)  
- Context/reasoning: 주변 문맥(object와 지평선의 위치 관계 등)을 고려하여 판단

### Statistical Template Approach
[참고](https://wikidocs.net/152376)  
object edge에서의 밝기 변화가 일어나는 것을 feature로 사용
#### Dalal-Triggs Pedestrian Detector
1. Extract fixed-sized window at each position and scale
2. Compute Gradient
3. Compute HOG(Histogram of gradient) features
4. Score the window with a linear SVM classifier  
※ R-CNN도 비슷한 구조  
##### 장점: non-deformable object에 잘 작동, fast detection
##### 단점: deformable object에는 어려움, occlusion에 약함, training data 많이 필요

### Parts-based Models
Define object by collection of parts modeled by  
appearance / spatial configuration(star-shaped model, tree-shaped model)  
object는 부분 요소요소들의 정형화된 구조로 이루어짐, 이 구조를 feature로 사용  
#### Deformable Part Model
아래 세 가지를 모두 고려하여 scoring  
- Root filter: model coarse whole-object appearance
- Part filter: model finer-scale appearance of smaller patches
- Spatial cost

### Two-stage Models
#### R-CNN
HOG feature가 아닌 DeepLearning feature를 사용  
![image](https://user-images.githubusercontent.com/86472107/177896490-38bae0cd-bc37-4566-9bff-441925b882f9.png)
region proposal별로 다 cnn을 돌려야 해 속도가 느림  
cropping/warping으로 인해 image resolution can be lost

#### SPPNET(Spatial Pyramid Pooling)
R-CNN은 fixed size image만 처리할 수 있기 때문에 cropping/warping 필요(이미지 왜곡됨)  
arbitrary sized input and multi-resolution images를 다루기 위해 SPP 도입  
**■ Spatial Pyramid**  
Bag of features를 구성하여 feature count histogram을 계산(위치정보는 고려하지 않고, 빈도수만 다루게 됨)  
위치 정보를 고려하기 위해 spatial bin별로 hitogram 계산  
![image](https://user-images.githubusercontent.com/86472107/177899971-efad08a5-da83-44b8-a8de-c7d556ec9f82.png)  
CNN에서 마지막 pooling layer를 SPP layer로 대체  
ROI(Region of Interest)별로 4-level SP를 적용하여 ROI당 50개의 output이 나오게 됨  
![image](https://user-images.githubusercontent.com/86472107/177900433-32521553-3f02-4963-8ed5-f8ee0fb0db41.png)  
![image](https://user-images.githubusercontent.com/86472107/177900679-d790c7c8-cf3c-4a2a-b738-1a381bb89772.png)  
 
SPP Pooling이 separate pipeline으로 되어 있기 때문에 training이 느림...  
gradient가 SPP layer에서 block되기 때문에 이전 layer는 fine-tuning될 수 없음  

※ selective search  
image를 여러 size로 resize하고, 다양하게 resize된 이미지들 중에서 ROI가 224x224에 가깝게 된 ROI image를 사용 
#### Fast R-CNN
![image](https://user-images.githubusercontent.com/86472107/177902426-7a27f4ec-c0d2-4f01-93e6-b3d8303f0930.png)  
2 outputs: Softmax probability of K+1(background) classes + bbox coordinates(r, c, h, w) for K classes  
![image](https://user-images.githubusercontent.com/86472107/182023446-f212fbc1-baff-402f-b84c-9a3650155809.png)

**■ ROI Pooling Layer**: 1-level(7x7) SPP layer -> 미분 가능하게 됨  

#### Faster R-CNN
**Fast R-CNN + RPN(Region Proposal Network)**  
![image](https://user-images.githubusercontent.com/86472107/182023828-2f0b507e-3223-4556-beab-41ab1a6a1f87.png)  
Region Proposal을 input image가 아닌 feature map을 보고 뽑음  
![image](https://user-images.githubusercontent.com/86472107/177907802-d3433e3a-d478-418d-a3b1-49707217c79b.png)  
**RPN**: Conv feature map(WxHxp)로부터 Region Proposal(WxHxk)을 뽑아내는 작은 network  
Anchors: pre-defined reference boxes(k개)  
window(nxn)마다 각 anchor별로 prediction을 진행(cls + reg)  
cls: object probability(anchor 내부에 객체가 존재할 확률)  
reg: 4 coordinates(bounding box)  
RPN은 parameter를 공유함  
![image](https://user-images.githubusercontent.com/86472107/177908228-f56a9dc7-18fa-402c-91d4-943325518a42.png)

※ IoU(Intersection over Union): RoI와 겹치는 면적의 비율  
※ mAP(Mean Average Precision): Precision-recall 그래프의 아래 면적의 class별 평균  

### Single-staged Models
#### YOLO(You Only Look Once)
a single CNN simultaneously predicts multiple bounding boxes and class probabilities for those boxes  
image를 7x7로 나누어서, object의 center가 위치한 grid가 object detection을 하도록 함   
각각의 grid가 bbox와 conditional class probability를 예측  
하나의 image당 7x7x30(2x5+20)의 tensor로 encoding됨  
![image](https://user-images.githubusercontent.com/86472107/177910050-935f54b2-0811-4847-8b45-06a1364b7e08.png)
[실습](https://colab.research.google.com/drive/16PhR34gD6uIggid0IBqKLFX5jUHcBUUG#scrollTo=MsSfgqnmpilc)