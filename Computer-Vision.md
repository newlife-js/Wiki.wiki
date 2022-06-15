by 카이스트 윤국진 교수님

## Introduction
### Visual Intelligence
사람이 인식하는 대로 컴퓨터가 이미지를 인식하도록 하는 것  
- 3D Perception: pattern or texture, object identity or shape, multiple visual cues로부터 3D 구조를 인식하는 것  
- Semantic Object-level Perception / Semantic Segmentation
- Color Perception
- Motion Perception

#### 3D reconstruction  
- Camera self-calibration
- Stereo Vision: 다른 시점의 사진들(disparity)을 통해 3D를 sensing(stereo matching, stereopsis)하는 것
- 3D Urban Modeling
#### Motion
- Stereo Visual Odometry(SVO): 여러 대의 카메라의 streaming 데이터로 경로 측정
- Simultaneous Localization and Mapping(SLAM): 주변 환경의 지도를 작성
#### Scene
- Ground Plane Detection
- Road surfate profile estimation
- Semantic segmentation
#### Object
- Object detection/recognition/categorization
- Object tracking/Multi-object tracking
- Tracking and Re-identification: 이미지에서 사라졌다 돌아온 물체를 동일한 물체로 인식하는 것
#### Human
- Face Detection
- 2D/3D Pose Estimation

### Conventional vs DL based VI
#### Conventional
- Model each process(using math)
- No need to collect training images
- Domain이 많이 필요함(collect data, pre-processing, feature design, model design)
#### DL based
- Do not explicitly model
- Need to prepare training images
- Need to be generalized for unseen data
- Domain이 별로 필요 없음(collect data)
- 하지만 Domain 없이 network design을 하게 되면 많은 trial-and-error가 필요하고, 결과 분석이 어려움
#### Performance
- Regression tasks(visual odometry, camera calibration): Conventional > DL based
- Classification tasks(detectionn, stereo matching, sementic segmentation): Conventional < DL based

## CNN(Convolutional Neural Network)
pixel 전부를 fully connected로 연결하면 parameter가 너무 많음  
- local connectivity: pixels only related to nearby pixels(determines kernel size)
- translation invariance: pixels share the same weights(patch별로 weight를 다르게 쓸 필요가 없음)
filter의 개수만큼 feature map(channel)이 나온다.