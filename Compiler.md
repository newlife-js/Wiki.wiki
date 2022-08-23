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
![image](https://user-images.githubusercontent.com/86472107/186049242-8cc6a812-16c9-4615-911c-67df15b3876d.png)

## Lexical Analysis
A process of breaking a sequence of ASCII characters (source) into a sequence of tokens  
- recognize words by finite automata(Finite State Machine)  
![image](https://user-images.githubusercontent.com/86472107/186050224-49f7adb2-30af-471e-9e2b-eaadbbc2c7d5.png)  
- Lexer(Lexical Analyzer): program that performs lexical analysis  
![image](https://user-images.githubusercontent.com/86472107/186052155-2a417320-263f-458b-a4c9-4eeb46827657.png) 

### Class of Finite Automata
- Deterministic Finite Automata (DFA)  
 Edges leaving a node are uniquely labeled
- Non-deterministic Finite Automata (NFA)  
 Two or more edges leaving a node can be identically labeled  
 An edge can be labeled with ϵ  
- Computers can understand only DFA, but directly transforming RE to DFA is difficult  
 Use NFA as an intermediate step  
 RE -> NFA -> DFA  
#### RE to NFA
![image](https://user-images.githubusercontent.com/86472107/186053215-e4f4bfd5-8456-465e-8ccb-8a940902f597.png)
#### NFA to DFA
![image](https://user-images.githubusercontent.com/86472107/186053442-8615e506-36eb-49a5-b531-d60ca3ff53ed.png)

## Syntax Analysis(Parsing)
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

### Parser Generator(yacc, bison)
input: a set of context-free grammars specifying a parser  
output: parser in target language, description of state machine  
rules: pattern and action  
![image](https://user-images.githubusercontent.com/86472107/186070903-8e77b1b0-3336-44e4-8747-31c5b12a6b97.png)

## Semantic Analysis
checks if each expression is correct  
- All identifiers (variable, class, functions, methods, …) are declared only once
- Inheritance relationship
- Types are well defined and related
- Reserved identifiers are not misused

### Type system
specifies which operations are valid for which types  
- Type checking: ensures that operations are used with the correct types  
- Type Inference: fills in missing type information  

## Intermediate Representation(IR)
abstract machine language  
![image](https://user-images.githubusercontent.com/86472107/186082941-54a2ed62-5ed5-4f03-9f39-eb88a069fb78.png)

## Instruction Selection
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




