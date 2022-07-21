by 서울대학교 문태섭 교수님

### Supervised learning의 한계
- requires LARGE training data in BATCH
하지만 현실에서는 데이터의 특성(분포)이 계속 변함, target task도 계속 많아지고 어려워지지만 학습 데이터는 적음  
![image](https://user-images.githubusercontent.com/86472107/180106115-4f40ab93-819d-46fc-8c1b-92b347f38ea1.png)  
- DL models are EXTREMELY complex
모델들이 critical decisions을 내리는 경우가 많아 설명할 수 있는 게 중요함  
unfair bias를 갖게 되는 경우도 많음  

# Adaptive Machine Learning(AML)
### Related Problems
- Multi Task Learning
다양한 task에 대해서 한 번에 학습(새로운 task에 대해서는 no)
![image](https://user-images.githubusercontent.com/86472107/180107157-a4b3b8ec-2f0a-4bb4-ab0c-d9359d189a51.png)
- Transfer Learning
새로운 task에 대해 학습(overcome forgetting에 대해서는 no, only forward transfer)
![image](https://user-images.githubusercontent.com/86472107/180107172-5674108c-78d1-49da-bdae-e6aca8e3de61.png)
- Domnain Adaptation
![image](https://user-images.githubusercontent.com/86472107/180107182-02a29ce0-5b75-4fc9-a26e-c41f6ef78be5.png)

## Continual Learning
Multi-task & Sequential learning  
새로운 테스트 데이터(good forward transfer)와 이전 데이터(overcome catastrophic forgetting) 모두 잘 처리해야 함  
![image](https://user-images.githubusercontent.com/86472107/180106561-f838c09f-09c5-45a0-885e-2009b6f8fa0d.png)  

## Meta Learning
새로운 데이터가 들어왔을 때 적은 데이터로도 빠르게 학습할 수 있도록  
![image](https://user-images.githubusercontent.com/86472107/180106854-11d4f483-c038-4902-a478-333057529208.png)

