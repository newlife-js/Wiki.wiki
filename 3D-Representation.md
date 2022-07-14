by 서울대학교 김영민 교수님

[실습 github](https://github.com/3dvision-snu/samsung-ai-2022)

### Geometry Representation
#### Implicit representation
surface points(x,y,z)를 직접적으로 알지는 못하지만, 특정 relationship을 가짐  
일반적으로 f(x, y, z) = 0으로 표현(예: x^2 + y^2 + z^2 - 1 = 0)  
예) algebraic surfaces(surface를 수식으로 표현), constructive solid geometry(Boolean Operation을 이용), level set methods(공간을 grid로 나누어서 surface로부터 떨어진 정도를 수로 표현하여 f를 근사), blobby surfaces, fractals    

f=0이 surface, f>0 외부, f<0 내부  
Boolean Operation(union, intersection)을 이용해서 새로운 geometry를 만들 수 있음  

#### Explicit representation
모든 point(x, y, z)가 직접적으로 주어짐  
예) triangle meshes, polygon meshes, subdivision surfaces, NURBS, point clouds

***
### 3D Projection
![image](https://user-images.githubusercontent.com/86472107/178639149-593c57eb-74db-4e60-a1cd-e1de33814838.png)  
![image](https://user-images.githubusercontent.com/8672107/178639220-a6f17dc7-a5b2-4b98-98d7-46d249d4f7c6.png)  

3D points를 camera coordinate system으로 conversion  
![image](https://user-images.githubusercontent.com/86472107/178639916-da76608e-1ec0-4a32-8107-56934670d69b.png)

#### Problem formulation
![image](https://user-images.githubusercontent.com/86472107/178640430-b2db4c6a-25df-4512-bddf-eed051b7d668.png)
※ 3d modeling(projection)에서는 아웃라이어가 많이 있기 때문에, 이를 무시하도록 loss function을 고도화함(Robust regression)  
![image](https://user-images.githubusercontent.com/86472107/178642961-bc99299b-0a37-4f07-84de-09d99312eeb2.png)
![image](https://user-images.githubusercontent.com/86472107/178642973-7919a620-c79c-4da0-9570-e499fda4cdb6.png)

#### Pose Estimation
2D point projections으로부터 물체의 3D pose를 estimate하는 것(PnP: Perspective-n-point-problem)  

***
### Differentiable Rendering
2D image level evidence를 3D scene integration(3D object reconstruction, pose estimation)에 이용  
![image](https://user-images.githubusercontent.com/86472107/178651721-c1b6d8b9-7a60-4100-8ba2-5c0b043284cb.png)  
#### Rendering
Scene parameters(shape, material, camera, lighting)로부터 image(RGB, Depth)를 만들어내는 것  
- Rasterization: 3D scene의 color를 그대로 pixel에 projcetion(그림자가 없음)  
- Ray tracing: 복잡한 빛의 작용을 모두 고려하여 projection(그림자 등 다양한 빛의 의한 현상을 담음)  
 Light, Light sources, Materials and shapes, Cameras를 모델링에 사용

■ Triangular Mesh Rendering  
> 각 pixel에 해당하는 triangle을 찾고, triangle을 screen space로 projection
camera에 가장 가까운 triangle의 color를 interpolation을 통해서 계산(Rasterization)  
triangular mesh는 기본적으로 미분이 불가능  
approximated gradients: 미분이 불가능한 부분을 blur시켜서 미분가능하도록 변환  
approximated rendering: 3D scene 자체를 blur / object를 density parameter로 정의  
Global illumination: 다른 surface points로부터의 반사된 빛까지 모델링(Monte Carlo estimation of rendering equation)

**
### ICP(Iterative Close Point)
#### Pairwise Alignment
2개의 3D scan model이 overlapping하는 부분이 있을 경우 연결하는 것  
(하나의 object에 대해 여러 3D scan 데이터를 이어서 완전한 하나의 3D model을 만들 수 있음)  
![image](https://user-images.githubusercontent.com/86472107/178862156-e4ae56c6-38ce-4181-a5d3-59e1e5715953.png)
※ application: shape inspection, motion estimation, appearance analysis, texture mapping, tracking  
Scene point(S)에 rotation(R)과 transition(t)을 적용했을 때 model point(M)과 같아지도록 align  
- Center of Mass: M과 S 각각의 중심(&mu;)을 M, S로부터 빼주어 center를 일치하도록 align
- S, M의 내적을 한 Covariance Matrix를 계산한 후 SVD를 하면, 
> R = VU^T  
t = &mu;_m - R&mu;_s  

현실에서는 M과 S의 correspondence point가 주어지지 않음  
-> closest points가 correspond한다고 가정  
![image](https://user-images.githubusercontent.com/86472107/178671446-de9b583d-e6bb-4a82-8b86-5cacf0d5ceff.png)
