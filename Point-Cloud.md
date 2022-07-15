by 중앙대학교 권준석 교수님

### 3D Representation
![image](https://user-images.githubusercontent.com/86472107/179124484-c2d031f0-11ca-440b-8847-17dceb8eeee3.png)  
1. Volume(Voxel): 박스를 이용해서 표현
- Three-dimension grid -> high memory usage
- 3D convolution -> many parameter
- Surface smoothing 필요
2. Mesh: Triangle mesh를 통해 표현(3 vertex, 3 edge)
- 순서가 달라도 같은 삼각형(Permutation invariance)이지만 DL에서는 같은 삼각형으로 인식하기 어려움  
3. Point Cloud: point로 표현
- raw sensor data와 유사, efficient memory usage
- Weak geometric relations: point 간의 관계를 표현하기 어려움
- Surface smoothing 필요