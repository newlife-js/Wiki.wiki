# Matplotlib
파이썬 시각화의 기본([matplotlib.org](https://matplotlib.org/))

```python
import matplotlib.pyplot as plt
```

<details>
 <summary>※ 스타일</summary> 

```python
plt.plot(x, y, 'ko--')
plt.plot(x, y, color='k', linestyle='dashed', marker='o'
```
k: 검정색(약자를 사용해도 되고, RGB 코드 사용해도 됨), o: 원모양, --: 점선
### color
<img src="https://user-images.githubusercontent.com/86472107/163925737-fbd11d50-1735-41f6-b03f-f343bd25ddae.png" width=600/>
<img src="https://user-images.githubusercontent.com/86472107/163925667-404c1097-7cb1-408b-a223-708e0812e950.png" width=600/>

### marker
<img src="https://user-images.githubusercontent.com/86472107/163925903-c877d32e-53bc-4743-8212-c03562198d2a.png" width=400/>
<img src="https://user-images.githubusercontent.com/86472107/163925919-11641ecd-9963-484a-b439-65f1a8363518.png" width=400/>
<img src="https://user-images.githubusercontent.com/86472107/163925940-40447826-a4f1-4365-a631-2a4e84115c04.png" width=400/>

### line
<img src="https://user-images.githubusercontent.com/86472107/163926346-85e22f40-e199-496d-aa1b-07de9100cba9.png" width=600/>

### label, title, legend
<img src="https://user-images.githubusercontent.com/86472107/163925816-cc46ec44-c191-4628-a90b-3eaf1ae3aed3.png" width=600/>

</details>


***

■ figure: 그림이 그려지는 캔버스(matplotlib의 기본 컨테이너)
> 모든 그림은 Figure 객체임  
> 일반적으로 plot명령 등을 실행하면 자동으로 Figure를 생성함  
```python
fig = plt.Figure(figsize=(10,5))
```

■ axes: 하나의 플롯
```python
# plt.subplot(행,열,index)
plt.subplot(211) # plt.subplot(2,1,1)
plt.plot()
plt.subplot(212)
plt.plot()
```
```python
fig=plt.figure()
ax1=fig.add_subplot(2,1,1)
ax1.plot()
ax2 = fig.add_subplot(2,1,2)
ax2.plot()

plt.tight_layout() # subplot끼리 겹치지 않도록
```
예)
3번째 플랏은 figure를 2개로 나눈거의 2번째라는 뜻임(1번째는 그리지 않은 것)
<img src="https://user-images.githubusercontent.com/86472107/163938620-e70d9fea-dfae-48d7-a4ed-66cf6d24d8d8.png" width=400/>


■ axis: 그래프의 x축, y축에 대한 눈금(tick)과 label을 가짐  
■ spines: 데이터 영역 경계를 나타내는 선  
■ 저장: plt.savefig('figpath.png', dpi=400, bbox_inched='tight')
 - dpi: 해상도
 - bbox_inches: 저장할 그래프의 영역

#### OO-style(객체지향 스타일)
figure와 axes 객체를 명시적으로 선언해준 후에 플랏
```python
fig, ax = plt.subplots()
```

■ axis limit  
equal: x축과 y축의 scale을 동일하게 맞춤

<img src="https://user-images.githubusercontent.com/86472107/163935863-ca90358f-2436-4a27-a69f-d8e0abe09893.png" width=400/>

■ rcParams 설정  
matplotlib의 rc 설정은 matplotlib.rc 라고 불리는 dictionary-like 변수에 저장되어 있다.  
```python
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.linestyle'] = '--'
```

■ 텍스트  
matplotlib은 LaTex 표현식 허용  
<img src="https://user-images.githubusercontent.com/86472107/163938869-13bd2e95-0375-4d09-adb7-8946000071c5.png" width=400/>

■ Annotate: 주석 달기  
<img src="https://user-images.githubusercontent.com/86472107/163939000-4eec5049-77e9-4d12-8de2-c7d7f0e7ca10.png" width=400/>

***
# Seaborn
Matplotlib 기반으로 다양한 색상 테마와 통계용 차트 등의 기능을 추가([seaborn.pydata.org](https://seaborn.pydata.org/))  
통계 기능은 Statsmodels 패키지에 의존  
Matplotlib에 비해 쉽고 직관적, 시각화 결과가 훨씬 보기 좋음  
pandas와 궁합이 좋아서 dataframe의 입력을 받아 그릴 수 있음  
시각화에 필요한 통계량 계산을 내부적으로 처리  
sample 데이터셋을 제공(sns.load_dataset())
<img src="https://user-images.githubusercontent.com/86472107/163946737-95958eec-e81b-456a-a518-dca3f7c50a66.png" width=600/>

■ Figure level plot  
<img src="https://user-images.githubusercontent.com/86472107/163948174-221c848e-31dc-4b4e-806f-e382574e09a2.png" width=600/>

■ Wide format 지원  
<img src="https://user-images.githubusercontent.com/86472107/163949432-852c0a8e-e36c-434f-ad71-f46a540ce7d2.png" width=600/>

***
### ※ Pandas
[pandas plot doc](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.plot.html)  
DataFrame을 직접 사용하여 시각화를 할 수 있음  
plot이라는 메소드를 사용, matplotlib을 내부에서 임포트하고 있음  
plot메소드의 kind 인수로 다양한 종류의 플롯을 하거나, df.plot.bar()와 같이 직접 메소드 사용 가능  

[dataframe style 참고](https://pandas.pydata.org/pandas-docs/stable/user_guide/style.html)  
예)  
<img src="https://user-images.githubusercontent.com/86472107/164121404-ad536dc6-2c8f-448b-806f-baa11f5e14b5.png" width=400/>


***
# Plotly
Plotly Javascript library 기반 interactive 플랏 라이브러리([plotly.com](https://plotly.com/))
복잡한 플로팅 옵션(zoom, 저장등), hovering 기능 제공  
#### 장점: 코드의 간편함, interactivity, Dashboard 작성이 용이

- graph_object: 저수준 api를 통해 일일이 지정해서 그림(그래프 커스터마이징에 이점)  
- **express**: 다양한 유형의 데이터에서 작동, 스타일 지정이 쉬운 그림 생성, graph_object 위에 구축, 가장 권장하는 방식  
- figure_factory: express 이전에 특정 유형의 플롯을 쉽게 생성해주는 모듈(지금은 잘 사용하지 않음)  

예 1) express
```python
import plotly.express as px
fig = px.bar(df, x="Fruit", y="Number Eaten", color="Contestant", barmode="group")
```

예 2) graph_object
```python
import plotly.graph_objects as go
fig = go.Figure()
for contestant, group in df.groupby("Contestant"):
    fig.add_trace(go.Bar(x=group["Fruit"], y=group["Number Eaten"], name=contestant,
      hovertemplate="Contestant=%s<br>Fruit=%%{x}<br>Number Eaten=%%{y}<extra></extra>"% contestant))
fig.update_layout(legend_title_text = "Contestant")
fig.update_xaxes(title_text="Fruit")
fig.update_yaxes(title_text="Number Eaten")
```

- add_trace: figure에 차트 추가
- update_layout: 레이아웃의 속성 변경
- update_traces: 여러 trace의 속성 변경
```python
# update_traces 를 통해서 막대그래프의 색깔을 모두 변경한다.
fig.update_traces(marker=dict(color="RoyalBlue"),
                  selector=dict(type="bar"))
```
- for_each_trace: 각 trace에 조건별로 속성 변경
```python
fig.for_each_trace(
    lambda trace: trace.update(marker_symbol="square") if trace.name == "setosa" else (),
)
```

■ subplot  
```python
from plotly.subplots import make_subplots

fig = make_subplots(rows=1, cols=2)
fig.add_trace(go.Scatter(y=[4, 2, 1], mode="lines"), row=1, col=1)
fig.add_trace(go.Bar(y=[2, 1, 3]), row=1, col=2)
```

※ pandas로도 plotly 그릴 수 있음
[plotly docs](https://plotly.com/python/pandas-backend/)
```python
pd.options.plotting.backend = "plotly"

df = pd.DataFrame(dict(a=[1,3,2], b=[3,2,1]))
fig = df.plot(title="Pandas Backend Example", template="simple_white",
              labels=dict(index="time", value="money", variable="option"))
fig.update_yaxes(tickprefix="$")
```

***
### 수량 데이터 시각화
#### countplot: 범주별 빈도수  
<img src="https://user-images.githubusercontent.com/86472107/164152571-8f64c081-39a9-4e04-8a6f-a50ff993c251.png" width=600/>

#### barplot: 범주별 합계  
<img src="https://user-images.githubusercontent.com/86472107/164152648-4718f468-d10d-43a9-b0a8-3e77a70c650c.png" width=600/>  
※ ci: 신뢰구간(error bar 표시)

#### catplot(figure-level categorical plot)  
<img src="https://user-images.githubusercontent.com/86472107/164152792-fdd55303-d3b7-4682-b6ba-b6b79eb0fc1e.png" width=500/>

#### pointplot: 막대의 끝을 점으로, error bar를 선으로 표시  
<img src="https://user-images.githubusercontent.com/86472107/164153186-ebf07fd6-fcd4-4acf-b7d9-c920d35ccb0c.png" width=500/>

***
### 데이터 분포 시각화
#### histogram
<img src="https://user-images.githubusercontent.com/86472107/164166829-dd45d089-773c-4d18-b81a-50438be61279.png" width=400/>

#### KDE(Kernel Density Estimation)
관측 데이터 각각마다 데이터 값을 중심으로 하는 커널 함수 생성  
이렇게 만들어진 커널 함수들을 모두 더한 후 전체 데이터 개수로 나눔  
가우시안 커널 함수를 가장 많이 사용  
<img src="https://user-images.githubusercontent.com/86472107/164162419-c114c0ad-429d-4430-9ac3-a2989fb811ea.png" width=300/>  
<img src="https://user-images.githubusercontent.com/86472107/164166861-24b2e26c-f11c-44ce-8232-c32ceddaf1bf.png" width=400/>
<img src="https://user-images.githubusercontent.com/86472107/164167257-3780710f-2102-4c17-baca-ba08cc2d458a.png" width=400/>

#### Box plot
각 범주별 연속형 수치 데이터의 분포 특성 비교  
<img src="https://user-images.githubusercontent.com/86472107/164174221-954c896a-e2ad-4dd4-b08d-6f70d3c1bbd0.png" width=500/>  
IQR에 1.5를 곱하는 이유눈 3시그마 정도(99.xx%)

#### Violin plot
Box plot에 KDE를 같이 표현한 형태(데이터의 분포를 더 자세히 알 수 있음)  
<img src="https://user-images.githubusercontent.com/86472107/164236211-864c387d-4009-43eb-8586-ca5ce3fa939b.png" width=500/>  

***
### 비율 데이터 시각화
파이차트 / 누적 막대 그래프 / 병렬막대그래프
※ 파이차트는 오히려 비율 비교에 비효율적일 수 있음 -> 병렬막대그래프가 효과적(ex: 연도별 회사 점유율 비교)  

#### Mosaic Plot
다변량 범주형 데이터의 비율을 효과적으로 나타내기 위한 차트  
<img src="https://user-images.githubusercontent.com/86472107/164351104-70176daa-eb1a-45ce-8d30-31fd7ea9e885.png" width=500/>  

#### Tree Map
계층구조의 다변량 범주형 데이터 시각화  
많은 범주 간의 부분-전체 관계 시각화  
Plotly가 편함  
![image](https://user-images.githubusercontent.com/86472107/164354912-619f064a-24d8-44de-9001-afa69bc49e1d.png)

***
### 정량 변수 관계 시각화

**산점도**
#### Scatter plot: 상관관계, outlier 확인  
※ overplotting: 수치가 똑같은 관측 값이 여러 개가 한 포인트에 찍히는 것  
-> 투명도(alpha) 적용, jittering, hexagonal binning, 밀도 등고선 그래프   
<img src="https://user-images.githubusercontent.com/86472107/164357512-a3371d24-4e00-4eff-91e5-5ad3c2214c69.png" width=400/>  

#### Strip chart: 범주별 데이터 포인트들을 일일일 점 형태로 찍어서 표시
#### Swarm plot: strip chart + jittering
![image](https://user-images.githubusercontent.com/86472107/164357918-4e773157-701d-462d-8d40-d35c823225d8.png)

#### Sina plot: strip chart/swarm plot + violin plot/box plot
<img src="https://user-images.githubusercontent.com/86472107/164357844-a2269d4d-f8c3-4185-b02a-62b7c5bebb1e.png" width=600/>  

#### Bubble chart: 산점도에 점의 크기 속성을 이용
<img src="https://user-images.githubusercontent.com/86472107/164363982-ee950609-e9dd-44d5-9d40-4c7dd4aa9e6d.png" width=600/>  

#### Pair plot: 여러 개의 연속형 변수에 대해서 각 쌍을 이루어 산점도를 그림
<img src="https://user-images.githubusercontent.com/86472107/164364072-5a6b87e0-50fe-4ccb-bf51-e0b2d8192f55.png" width=600/>  

#### correlogram/corrgram: 상관계수 행렬을 도표화(heat map, contour map)  
<img src="https://user-images.githubusercontent.com/86472107/164384827-959702a0-ad82-4cae-9387-59222437c393.png" width=500/>  

***
**※ 시각화시 주의해야할 것들**  
- 색약을 위한 색상표(https://remain.co.kr/page/designsystem/color-wraning.php)
![image](https://user-images.githubusercontent.com/86472107/164570693-d8011103-e7e7-43f1-b299-0bf55983436f.png)

- 캡션을 넣는다면 도표의 제목은 캡션과 함께 배치하도록 한다
- 3D 차트는 가독성을 해칠 수 있으니 사용을 자제한다
- 비율을 나타낼 때는 파이차트보다 막대차트가 가독성이 더 좋다

***
## Dashboard
- plotly dash: production/enterprise 환경에 중점
- streamlit 신속한 prototyping 생성에 중점(dash에 비해 기능은 적지만 쉽고 간단)  

### Plotly Dash
[Dash Documnet](https://dash.plotly.com/)
Flask, Plotly.js, React.js 위에 구축
#### 장점: 커스터마이즈된 사용자 인터페이스를 사용하여 데이터 시각화 앱을 빌드하는 데 이상적
#### 단점: html/css에 대한 학습이 필요

layout(전체적인 디자인)과 callback(interaction)으로 구성됨  
■ layout: dash_html_components(html태그와 속성 class 제공), dash_core_components(plotly 그래프, 탭, 슬라이더, 입력 등)  
■ callback: 상호작용 제어 함수  
@app.callback 데코레이터 사용  
Input(or State) 컴포넌트의 값이 변할 때마다 Output 컴포넌트의 children을 업데이트하라고 알려주는 것  
callback 함수의 인수는 input과 state의 순서대로 들어가야 함  
```python
@app.callback(Output('output-state', 'children'), 
              Input('submit-button-state', 'n_clicks'), 
              State('input-1-state', 'value'), 
              State('input-2-state', 'value')) 
def update_output(n_clicks, input1, input2): 
    return u''' 
    The Button has been pressed {} times, Input 1 is "{}", and Input 2 is "{}" 
    '''.format(n_clicks, input1, input2) 
```

■ dash_table: datatable 시각화 모듈  
```python
app.layout = html.Div([
    html.H3("Display DataTable"),
    dash_table.DataTable(df.to_dict('records'), [{"name": i, "id": i} for i in df.columns],
                         style_table={'overflowX': 'auto', 'overflowY':'auto'}, 
                         page_size=10)
])
```
![image](https://user-images.githubusercontent.com/86472107/164606799-5e7eef8a-c064-4b16-a115-144bf61a20c0.png)


### Streamlit
[Streamlit Gallery](https://streamlit.io/gallery?category=streamlit-templates)
파이썬 기반 웹 어플리케이션 개발 오픈소스  
#### 장점: 배우기 쉽고, 개발속도 빠름, API 간단
#### 단점: 복잡한 대화형 패턴 만들기 힘듦, 사용자정의 콜백함수 정의할 방법이 없음

예)  
@app.py
```python
import streamlit as st
import pandas as pd

st.title('My first app')
st.write("Here's our first attempt at using data to create a table:")
st.write(pd.DataFrame({
    'first column': [1, 2, 3, 4],
    'second column': [10, 20, 30, 40]
}))
```
실행 ``` streamlit run app.py ```  
<kbd><image src="https://user-images.githubusercontent.com/86472107/164614243-6fc85307-2d8a-48f4-b0ec-ddc744cbeabe.png"/></kbd>

■ write: 문자열뿐 아니라, 데이터프레임, figure 객체 손쉽게 write  

■ chart element: 다양한 library의 figure 객체 허용  
> st.line_chart, st.bar_chart: streamlit 기본 차트  
> st.pyplot(fig), st.plotly_chart(fig) 사용 가능  

■ interactive widget: interactive 컴포넌트  
> st.slider, st.button, st.selectbox, ...

■ Layout: sidebar, columns, expander, container, empty 등 다양한 배치 요소 가능  

■ Caching: 화면의 일부만 변경돼도 모든 함수가 리로드되기 때문에, 속도 향상을 위해 캐싱 가능  
- 함수가 호출될 때마다 매개변수나 사용 변수, 본체 등의 변경사항을 확인하여, 변경도지 않으면 실행하지 않고 로컬 캐시에서 결과를 가져옴  
```python
@st.cache(persist=True)
def load_data():
    data = pd.read_csv(DATA_URL)
    data['tweet_created'] = pd.to_datetime(data['tweet_created'])
    return data

data = load_data()
```

