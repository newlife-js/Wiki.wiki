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

***
## Perception and Visual Patterns
### Gestalt Laws
전체는 부분의 합과 다르다  
가장 해석하기 쉬운 대로 해석함(Law of Pragnanz)  
![image](https://user-images.githubusercontent.com/86472107/170399483-59f8eb47-d363-4579-ab52-e94166eaa35f.png)
![image](https://user-images.githubusercontent.com/86472107/170399508-6dee258e-01e2-447f-b65f-84bbb01af6fb.png)

#### Grouping(Gestalt Principle)
proximity(가까이 있는 것끼리), similarity(비슷한 것끼리), continuity(연속적이고 부드럽게 이어지도록), Common fate(같이 움직이는 것끼리)

#### Perception of Forms
- closer: form complete, closed figures to increase regularity(삼각형이 존재하는 것처럼..)
- Area/Figure and Ground/Relative size: smaller one as figure, larger one as ground(작은 게 앞에 나와있는 것, 큰 것은 배경)
- Symmetry: 물체들을 symmetrical shape로 지각함

### Human Visual System
#### Fixation-Saccade cycle
fixation과 saccade가 1초에 3~4번씩 반복됨
- fixation: brief stationary period when detail information is acquired
- saccade: flicking rapidly to a new location during a brief period of blindness

#### Postattentive Amnesia
미리 물체들을 보여주고, search를 하게 해도 별 도움이 되지 않는다..

#### Preattentive Task
200-250ms만에 feature를 detect하는 task
- target detection, boundary detection, region tracking, counting and estimation
- 이를 잘 이용해서 user의 주의를 원하는 방향으로 끌고 가는 것이 중요

***
## Color
우리 눈은 절대적 밝기나 색을 인지(not light meters)하기보다는 difference in signal을 인지함(change meters)  

#### Color Space
- RGB: Red, Green, Blue
- HSL: Hue, Saturation, Lightness
- HSV: Hue, Saturation, Value
- CIEXYZ
-> 3 independent channel로 색을 표현함(Trichromacy)  
