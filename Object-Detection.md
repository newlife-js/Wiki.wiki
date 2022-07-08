by 서울대학교 김건희 교수님

### Process of Object Detection
1. Specify Object Model
- statistical template
- articulated parts model
- hybrid template/parts model
- 3D-ish model
2. Generating Hypotheses
- sliding windows
- voting from patches/keypoints
- region-based proposal
3. Score Hypotheses
4. Resolve Detections
- Non-max suppression: 스코어가 max가 아닌 object는 skip
- Context/reasoning: 주변 문맥(object와 지평선의 위치 관계 등)을 고려하여 판단

### Statistical Template Approach
[참고](https://wikidocs.net/152376)
#### Dalal-Triggs Pedestrian Detector
1. Extract fixed-sized window at each position and scale
2. Compute Gradient
3. Compute HOG(Histogram of gradient) features
4. Score the window with a linear SVM classifier  
※ R-CNN도 비슷한 구조  
##### 장점: non-deformable object에 잘 작동, fast detection
##### 단점: deformable object에는 어려움, occlusion에 약함, training data 많이 필요

#### Parts-based Models
Define object by collection of parts modeled by  
appearance / spatial configuration(star-shaped model, tree-shaped model)  l