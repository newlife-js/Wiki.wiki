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