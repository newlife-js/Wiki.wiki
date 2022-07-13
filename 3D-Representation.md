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

### Pose Estimation
2D point projections으로부터 물체의 3D pose를 estimate하는 것(PnP: Perspective-n-point-problem)  