# Welcome to the course Parallel Programming - CS471 wiki !

###### This course is teach by Dr. Bruce Lester in Maharishi University of Management(MUM)

Table of Contents

-->See right side menu bar


Hardware:

Processors

1. Single machine, single processor
2. Single machine, muti-core processors
3. Multiple processors
4. Multiple machines


Memory

1. Cache
2. RAM
3. Secondary


Communication

1. Bus
2. Network

What is meant by Granularity ?

Granularity is the amount of real work in the parallel task. If granularity is too fine, then performance can suffer from communication overhead. If granularity is too coarse, then performance can suffer from load imbalance. The goal is to determine the right granularity (usually larger is better) for parallel tasks, while avoiding load imbalance and communication overhead to achieve the best performance.

Notes: 

1. Memory contention happens only when there is shared memory as in multiprocessors.
2. Communication delay happens only multi-computers



##### References:
[The Art of Parallel Programming](http://www.amazon.com/Art-Parallel-Programming-Second/dp/1595408398) by Dr. Bruce Lester

[granularity and parallel performance](https://software.intel.com/en-us/articles/granularity-and-parallel-performance)

Note: This wiki is for summarizing my understanding about parallel programming course.