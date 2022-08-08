by 서울대학교 이재욱 교수님

## Performance Analysis
### Performance Metrics
#### Time
- Wall-clock time, response time, elapsed time: time from start to completion
- CPU time: spent time for given program  
= seconds/program = (cycles/program) x (seconds/cycle)  
= (instructions/program) x (cycles x instruction) x (seconds/cycle)  
-> Iron Law of CPU Performance  
- CPI(Cycles per instruction)  
![image](https://user-images.githubusercontent.com/86472107/183318542-2b4001b5-7c4f-488f-b6dd-9a33c26b8d25.png)
- Factors involve in the CPU Time  
![image](https://user-images.githubusercontent.com/86472107/183318861-9a1c0f91-76be-45f5-8a92-b3b4143de50f.png)  
ISA: RISC(명령어 세팅 개수가 적음) vs CISC(복잡한 명령어 세팅)  

#### Rate(throughput)
- MIPS(million instructions per second)  
MIPS가 클수록 빠른 CPU  
- MELOPS(million floating-point operations per second)

#### Mean
- Arithmetic mean(performance in times)  
&sum;Execution Times / n  
각 benchmark가 같은 횟수만큼 실행된다고 가정  
-> Weighted Arithmetic Mean: &sum;W x Execution Times / &sum;W  

- Harmonic Mean(performance in rates)  
n / &sum;(1/R)
-> Weighted Harmonic Mean: &sum;W / &sum; (W/R)  

## Roofline Model
### Performance of accelerators
#### Computation
Floating point performance(GFLOP/sec) is the main target  
- peak performance: ample parallelism, balanced combination of floating point inst., rare branch mispredictions, no thread divergence

#### Communication
DRAM bandwidth(GB/sec) is the main concern  
- peak bandwidth: few unit stride access streams, locality-aware NUMA allocation and usage, SW prefetching, memory coalescing

#### Locality
Maximize cache locality to minimize communication overhead  
hardware change: larger cache capacity, higher cache associativity, non-allocating caches  
sw optimization: padding avoids conflict misses, blocking avoids capacity misses, non-allocating stores minimize compulsory traffic