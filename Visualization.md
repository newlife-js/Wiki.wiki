by 서울대학교 컴퓨터공학부 서진욱 교수

## Marks and Channels
### Mark: Basic graphical element
#### 공간 차원에 따른 분류
- Point(0D)
- Line(1D)
- Area(2D)
- Volume(3D)
#### Geometric primitives
- Marks as Items/Nodes: Point, Line, Area
- Marks  as Links: Containment, Connection

### Channels: way to control the appearance of marks
spatial dimensionality와는 independent함.  
- Position
- Color
- Shape
- Tilt
- Size

#### expressiveness principle
match channel and data characteristics

#### effectiveness principle
encode most important attributes with highest ranked channels

#### rankings
- accuracy
- discriminability
- separability: channel간 정보의 구분이 잘 되는지
- popout: 다른 점을 빠르게 지각할 수 있는지(Preattentive perception)
![image](https://user-images.githubusercontent.com/86472107/170393474-67e4be15-7262-4747-9a38-4275e53d5459.png)

#### Grouping 방법(by Gestalt Psychology)
Containment, Connection, Identity Channels(Proximity:Spatial region / Similarity:Color hue, Motion, Shape)