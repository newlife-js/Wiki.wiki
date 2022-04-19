## Matplotlib
파이썬 시각화의 기본([matplotlib.org](https://matplotlib.org/))

```python
import matplotlib.pyplot as plt
```

<details>
 <summary>

**※ 스타일**
</summary>

```python
plt.plot(x, y, 'ko--')
plt.plot(x, y, color='k', linestyle='dashed', marker='o'
```
k: 검정색(약자를 사용해도 되고, RGB 코드 사용해도 됨), o: 원모양, --: 점선
### color
![image](https://user-images.githubusercontent.com/86472107/163925737-fbd11d50-1735-41f6-b03f-f343bd25ddae.png)
![image](https://user-images.githubusercontent.com/86472107/163925667-404c1097-7cb1-408b-a223-708e0812e950.png)

### marker
![image](https://user-images.githubusercontent.com/86472107/163925903-c877d32e-53bc-4743-8212-c03562198d2a.png)
![image](https://user-images.githubusercontent.com/86472107/163925919-11641ecd-9963-484a-b439-65f1a8363518.png)
![image](https://user-images.githubusercontent.com/86472107/163925940-40447826-a4f1-4365-a631-2a4e84115c04.png)

### line
![image](https://user-images.githubusercontent.com/86472107/163926346-85e22f40-e199-496d-aa1b-07de9100cba9.png)

### label, title, legend
![image](https://user-images.githubusercontent.com/86472107/163925816-cc46ec44-c191-4628-a90b-3eaf1ae3aed3.png)


</details>

- figure: 그림이 그려지는 캔버스(matplotlib의 기본 컨테이너)
- axes: 하나의 플롯
- axis: 그래프의 x축, y축에 대한 눈금(tick)과 label을 가짐
- spines: 데이터 영역 경계를 나타내는 선
