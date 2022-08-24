by 연세대학교 김한준 교수님

# Compiler
Source Program을 Target Program으로 번역 + Optimizer  

### Accelerator Optimization
- Increase Parallelism  
 '# of cores(FLOPs) ↑
- High communication bandwidth(CPU-GPU, GPU-GPU)
- Domain specific customization
 CNN에 비해 RNN 계열의 compute-to-data ratio가 낮음 -> Customize한 HW 개발(TPU 등)  
- Approximate computing  
 Quantization, lower precision

#### Microsoft's BrainWave
DL Model을 compile해서 FPGA에 올림  
하나의 FPGA에 model 전체가 올라가지 못해서 partitioning을 통해 여러 개의 FPGA에 올릴 수 있도록 함  

#### TVM
End-to-end optimizing compiler for DNN  
![image](https://user-images.githubusercontent.com/86472107/186045619-c28e4c89-e311-4759-afe1-58d5f9626f91.png)

+ Nvidia Diesel, Google XLA, MLIR

### Front/Back end
- Front end: 코드를 직역  
- Back end: 성능 향상을 위한 최적화  
![image](https://user-images.githubusercontent.com/86472107/186049242-8cc6a812-16c9-4615-911c-67df15b3876d.png)

## Front End
### Lexical Analysis
A process of breaking a sequence of ASCII characters (source) into a sequence of tokens  
- recognize words by finite automata(Finite State Machine)  
![image](https://user-images.githubusercontent.com/86472107/186050224-49f7adb2-30af-471e-9e2b-eaadbbc2c7d5.png)  
- Lexer(Lexical Analyzer): program that performs lexical analysis  
![image](https://user-images.githubusercontent.com/86472107/186052155-2a417320-263f-458b-a4c9-4eeb46827657.png) 

#### Class of Finite Automata
- Deterministic Finite Automata (DFA)  
 Edges leaving a node are uniquely labeled
- Non-deterministic Finite Automata (NFA)  
 Two or more edges leaving a node can be identically labeled  
 An edge can be labeled with ϵ  
- Computers can understand only DFA, but directly transforming RE to DFA is difficult  
 Use NFA as an intermediate step  
 RE -> NFA -> DFA  
##### RE to NFA
![image](https://user-images.githubusercontent.com/86472107/186053215-e4f4bfd5-8456-465e-8ccb-8a940902f597.png)
##### NFA to DFA
![image](https://user-images.githubusercontent.com/86472107/186053442-8615e506-36eb-49a5-b531-d60ca3ff53ed.png)

### Syntax Analysis(Parsing)
parse phase structure  
recursive structures는 lexer가 잘 처리하지 못해 parser 필요  
![image](https://user-images.githubusercontent.com/86472107/186070378-2e8ce8d8-fcfd-4e78-b0bc-5a2c3b377d26.png)  
※ Context-free grammars  
![image](https://user-images.githubusercontent.com/86472107/186057346-9c3aa60e-e89b-4a16-a5bf-341caec42f9e.png)  
![image](https://user-images.githubusercontent.com/86472107/186057920-70a13196-3c38-422f-a4a9-b463e60ea242.png)  
※ Parsing tree  
![image](https://user-images.githubusercontent.com/86472107/186058271-54c6a6fb-2ecf-4c46-a384-9e6e574840b5.png)
-> Abstract Syntax Tree(메모리를 효율적으로 쓰기 위해)  
![image](https://user-images.githubusercontent.com/86472107/186058544-ae5d6882-8d21-4dac-bfcb-7b27deae009f.png)

#### Parser Generator(yacc, bison)
input: a set of context-free grammars specifying a parser  
output: parser in target language, description of state machine  
rules: pattern and action  
![image](https://user-images.githubusercontent.com/86472107/186070903-8e77b1b0-3336-44e4-8747-31c5b12a6b97.png)

### Semantic Analysis
checks if each expression is correct  
- All identifiers (variable, class, functions, methods, …) are declared only once
- Inheritance relationship
- Types are well defined and related
- Reserved identifiers are not misused

#### Type system
specifies which operations are valid for which types  
- Type checking: ensures that operations are used with the correct types  
- Type Inference: fills in missing type information  

### Intermediate Representation(IR)
abstract machine language  
![image](https://user-images.githubusercontent.com/86472107/186082941-54a2ed62-5ed5-4f03-9f39-eb88a069fb78.png)

### Instruction Selection
Process finding set of machine instructions that implement operations specified in IR tree  
![image](https://user-images.githubusercontent.com/86472107/186088958-e91b79dd-0eaf-4671-8898-24f2f817551e.png)
- instruction tree patterns  
![image](https://user-images.githubusercontent.com/86472107/186091245-ec216057-ffc6-4171-98fa-e80077666cd7.png)  
![image](https://user-images.githubusercontent.com/86472107/186091277-b30b22b4-813f-49c5-a564-eca1d32ff1a5.png)  
![image](https://user-images.githubusercontent.com/86472107/186091361-4fd43639-13ad-4183-b143-6e39c17e72ae.png)  
instruction tree patterns을 통해 instruction을 optimization할 수 있음  
9 reg, 10 inst -> 5 reg, 6 inst
![image](https://user-images.githubusercontent.com/86472107/186091619-289a2c62-0761-49db-877f-e2183c44db91.png)  
![image](https://user-images.githubusercontent.com/86472107/186091580-8f77f7a7-9611-44e8-90c7-b88368996563.png)

## Back End
### Control Flow Analysis
Determine how instructions are fetched during execution  
![image](https://user-images.githubusercontent.com/86472107/186290532-9ba04ca9-0e04-4e46-a2e8-319f301e00c5.png)
#### Dominator Analysis
Control flow graph(CFG)의 각 node들의 선후 관계에 대한 분석  
Node 𝑑 𝑑𝑜𝑚𝑖𝑛𝑎𝑡𝑒𝑠 node 𝑛 if every path of directed edges from 𝑠0 to 𝑛 must go through 𝑑(dominator)  
![image](https://user-images.githubusercontent.com/86472107/186290937-36c5b93d-db85-4076-9bbb-b8e6b971ff80.png)  
- Dominator Tree: efficient representation of dominator information  
- Immediate Dominator: last dominator of 𝑛 on any path from 𝑠0 to 𝑛  
![image](https://user-images.githubusercontent.com/86472107/186293865-6eec3063-ea4d-4a3e-9402-d4dad5b38180.png)
![image](https://user-images.githubusercontent.com/86472107/186293908-58ec63e0-705c-44f3-8b00-1d5ebcac4270.png)

### Data Flow Analysis
#### Live Variable Analysis
register allocation을 위해 각 node가 가지고 있어야 하는 register를 iterative하게 찾는 것  
• 𝑢𝑠𝑒s of node 𝑛 or register 𝑡: Source (RHS) registers of node 𝑛, Nodes where 𝑡 is used as source registers  
• 𝑑𝑒𝑓𝑖𝑛𝑖𝑡𝑖𝑜𝑛 of node 𝑛 or register 𝑡: Destination (LHS) register of node 𝑛, Node where t is defined  
• A register 𝑡 is 𝑙𝑖𝑣𝑒 on edge 𝑒: If there exists a path from 𝑒 to a use of 𝑡 that does not go through a definition of 𝑡  
• Register 𝑡 is 𝑙𝑖𝑣𝑒−𝑖𝑛 at CFG node 𝑛: If 𝑡 is live on any in-edge of 𝑛  
• Register 𝑡 is 𝑙𝑖𝑣𝑒−𝑜𝑢𝑡 at CFG node 𝑛: If 𝑡 is live on any out-edge of 𝑛  
■ Interference Graph  
Edge <𝑡𝑖,𝑡𝑗> exists if register 𝑡𝑖, 𝑡𝑗 have overlapping live range  
For some node 𝑛, if 𝐷𝐸𝐹 𝑛 = {𝑎} and 𝑂𝑈𝑇 𝑛 = 𝑏1, 𝑏2, … , 𝑏𝑘 , then add interference edges: 𝑎, 𝑏1 , 𝑎, 𝑏2 , … , 𝑎, 𝑏𝑘  
![image](https://user-images.githubusercontent.com/86472107/186300016-1a02f478-a494-4201-9df9-aa5804e8f6d8.png)  
■ Dead Code Elimination  
side-effect이 없는 코드를 지워서 성능을 올림  

#### Reaching Definition Analysis
A process to determine whether definition of register 𝑡 can affect use of t  
• 𝐺𝐸𝑁[𝑛]: the set of 𝑑𝑒𝑓𝑖𝑛𝑖𝑡𝑖𝑜𝑛 𝑖𝑑’𝑠 that 𝑛 creates  
• 𝐾𝐼𝐿𝐿[𝑛]: the set of 𝑑𝑒𝑓𝑖𝑛𝑖𝑡𝑖𝑜𝑛 𝑖𝑑’𝑠 that 𝑛 kills  
-> constant propagation, constant folding, copy propagation 적용 가능  

### Loop Optimization
Loop이란?  
There exists a header node ℎ in 𝑆 that dominates all nodes in 𝑆  
From any node in 𝑆, there exists a path of directed edges to ℎ  
header h로 돌아가는 edge를 back-edge라 하고, 이 back-edge 하나 당 natural loop 하나로 판별  
![image](https://user-images.githubusercontent.com/86472107/186330158-6ef5d3a3-e86c-447a-8e2a-5017e11185d2.png)

※ Loop Invariant Code Motion(LICM): 결과에 영향을 미치지 않으면서 loop 밖으로 code를 빼내는 것  
※ Induction Variable: loop마다 loop-invariant value만큼 증가/감소하는 변수  