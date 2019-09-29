This page contains a link to the artifacts (in the form of a docker container)
as well as detailed instruction explaining how to reproduce the security and
performance evaluation from the paper.


# Introduction

This wiki is written for artifact evaluation and for those who want to
reproduce our numbers. We provide a docker image that contains all the sources
and scripts we used to get our results.

Please refer __Section 6__ of SlimGuard paper for our computer specifications, 
we recommend to use similar CPU as well as RAM.

In order to get the docker up and running, use following commands:

```bash
docker pull bcliu430/slimguard
docker run -it bcliu430/slimguard /bin/bash
```

You will then get a bash shell. 

To view the graphs in PDF format, we recommend to copy the PDFs to your host
machine. To do so, please use ```docker cp```  command. For more information.
please visit [docker
doc](https://docs.docker.com/engine/reference/commandline/cp/)

# Macro-benchmark

### Single thread with all benchmarks

Estimated time: 2 hours 

In the ```/home``` directory, there is a script called ```run_parsec.sh```.
simply type ```./run_parsec.sh```.

This will generate 4 files, including: `vanilla`, `openbsd`, `guarder`, and
`slimguard`. Each file contains __three__ columns, the first column is name of
the benchmark, the second column is execution time in seconds, the third column
is Maximum memory foorprints. 

### MiBench

Estimated time: 30s 

In ```/home/mibench```, there is a ```run.sh```, in order to run the mibench
results, you will need to just use ```./run.sh```. It will generate 2 files for
each allcoator, one file is memory consumption in MB, the other one is
execution time in us. Refer ```run.sh``` for more details.

__Figure 8__ is obtained based on this benchmark.

To get the plot:
1. Generate Parsec results

   run single thread script(__run_parsec.sh__) in ```home```, this will
   generate result files in ```/home/result/<allocator>.parsec```, where
   __allocator__ is the name of different allocators. 

2. Generate Mibench raw data

   run mibench script(__run.sh__) in ```/home/mibench```,  this generates 
   the raw data in ```/home/mibench/result```

3. Pre-processing mibench raw data

   run ```./merge.sh```. This will merge the mibench data, and put it in
   ```/home/result/<allocator>.mibench```, where __allocator__ should be the
   corresponding allocator name.

4. Merge parsec and mibench result togegher
   
   In ```/home/result```, run ```./merge.sh```, it will generate
   ```./<allocator>.csv``` for each allocator

5. Plot Figure 8 
  
   In ```/home/result```, simply run ```python3 plot_macro.py``` and it will
   plot two graphs named __time_overhead.pdf__ and __mem_overhead.pdf__

### Multi-thread with selected benchmarks

Estimated time: 1 hour 

In the ```/home``` directory, there is a script called ```run_parsec_mt.sh```.
simply type ```./run_parsec_mt.sh```. It will run a subset of parsec, and save
the results to files. Each file contains __three__ columns, the first column is
name of the benchmark, the second column is execution time in seconds, the
third column is Maximum memory foorprints. 

__Figure 9__ is obtained based on this benchmark.

To reproduce this result:
1. Generate raw data
   
   In ```/home```, run ```./run_parsec_mt.sh```. It will generate __< allocator >_mt__ 
   in ```/home/result``` for Glibc, SlimGuard and Guarder

2. Plot Figure 9

    In ```/home/result```, simply run ```python3 plot_mt.py```, this will generate a graph named __multithreading.pdf__

# Micro-benchmark

### Entropy Study

Estimated time: 10min

We believe, ideally, number of entropy bits has negligible impact on
performance. We setup different number of entropy bits(2, 4, 6, 8, 10) for both
Guarder and SlimGuard, we use a simple malloc/free microbenchmark to evaluate
the impacts. To modify the entropy bits for each allocator, slimguard has a
macro defined in ```/home/SlimGuard/include/slimguard.h:20```; guarder defines
its entropy bits at ```/home/Guarder/xdefines.hh:118```. 

In order to run the benchmarks, following:

```bash
cd /home/microbench/entropy_study
./run.sh
``` 

The results are in __slimguard*.csv__ and __guarder*.csv__, each should contain
two columns first column is malloc time, and the second column is free time,
both in CPU ticks, please refer __Figure 5__ for more details. There is also
result files named __slimguard\_< iteration >\_< entropy bit >.txt__, it contains the
over-provisioning ratio on different situations, see __table 2__ for more
details.

__Figure 4__, __Figure 5__  and __Table 2__ are obtained based on this benchmark.

To reproduce __Figure 4/5__, run ```python3 plot.py```

To reproduce __Table 2__, simply do ```python3 overprovisioning.py```, this
will give you a simple table in the shell showing the table 2

### Guard Pages

Estimated time: 10min

We measure the impact of numbers of guard pages on both SlimGuard and Guarder.
We setup different guard page ratios for both allocators. In SlimGuard, we set
up the guard page ratio at ```/home/SlimGuard/include/slimguard.h:19```;  for
Guarder, we can modify its guard page ratio at
```/home/Guarder/xdefines.hh:137```. 

To run this set of benchmark, run:
```bash
cd /home/microbench/guard_page
./run.sh
``` 

The results are in __slimguard.csv__ and __guarder.csv__, each should contain
two columns first column is malloc time, and the second column is free time,
both in CPU ticks.


__Figure 6__ is obtained based on this benchmark.

To plot this, run ```python3 plot.py``` in ```/home/microbench/guard_page```.
It will generate a pdf named __gp_ratio.pdf__

### Initialization Time

Estimated time: 10min

In order to measure the initialization time between SlimGuard and guarder, we
use a very simple program with only a ```malloc()``` and ```free()``` in it. We
also use different guard page ratios obtained from previous step to see the
impact for initialization time. Use the following commands to obtain results. 

```bash
cd /home/microbench/init_time
./run.sh
``` 
There are two files generated, __guarder.csv__ and __slimguard.csv__, it
contains 50 execution times of each allocator.


__Figure 7__ is obtained based on this benchmark.

To plot this, run ```python3 plot.py``` in ```/home/microbench/init_time```.
It will generate a pdf named __init.pdf__

# Security Evaluation

Since some of the vulnerabilities are patched, or it needs to convert from
stack to heap, we have provided the source code in order to easily reproduce
the bugs. 


See __Section 5.3__ of [SlimGuard
paper](https://www.ssrg.ece.vt.edu/papers/middleware19-slimguard.pdf) for more
details. 

### gzip
```bash
cd /home/bugbench/gzip-1.2.4/script
./run_bug
```

### ncompress
```bash
cd /home/bugbench/ncompress/script
./run_bug
```

### gnu-ed
```bash
cd /home/gnu-ed-1.14.1
./run_bug.sh
```

### ImageMagick
```bash
cd /home/ImageMagick-7.0.7-25/utilities
./run_bug.sh
```

