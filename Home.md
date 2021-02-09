# Distributed Systems (521290S) - Course Project Report

## Jakuri

|Group Member|Student ID|Email|
|--|--|--|
|Jarkko Kotaniemi|2676270|jarkko.kotaniemi@gmail.com|
|Vili Tiinanen|2612506|vili.tiinanen@live.fi|

## Course project overview 
This project is a distributed function solving program. A broker distributes functions to workers that solve the function and return the output. Distribution of the functions relates to code migration topic. We might have to virtualize our function running environments. The broker works as a coordinator to the workers. The system uses publish-subscribe architecture with event based coordination. We plan to use python for this. Some open-source Function-as-a-Service solutions might be usable to the problem.

We will measure our code migration solution against static code implementation. Results per second is the measured performance indicator. We'll measure this performance in different scales (1..10..100..1000..10000 instances). Well measure each case 10 times and use the average. Atleast two different functions are tested and we plan to use 1. computationally heavy one and 2. memory heavy one.

To reduce our scope we plan to implement static code part first. If we have enough time we will do the code migration part.

## 1. Architecture
Design: Describe the software architecture of your application and the distributed system that implements it. For all components describe its role (client, server, peer, broker, monitor, etc ), logical connections and (shared) data. 

## 2. Implementation
Describe how you implemented the functionality for each system component (e.g. database server), including software and possible hardware. 

## 3. Communication
Design: Describe how the components communicate including the used interaction pattern (e.g. publish/subscribe).
Add detailed description of the application-level protocol you developed, atop the communication protocol (stack) that you utilized (e.g. HTTP atop TCP/IP).

## 4. Naming
Design: Describe briefly how the components in your distributed system identify / discover (shared) resources. (e.g. P2P peers know their neighbors)
A brief description of the naming / addressing scheme of your application & distributed system.

## 5. Coordination
Design: Brief description if your project implements a synchronization / coordination / election / etc scheme or uses a such protocol. (e.g. dispatcher / broker / etc)
Detailed description how your solution works.

## 6. Consistency and replication
Design: Brief description if your project implements caching, replication, consistency, etc,  scheme or uses a such protocol. 
Detailed description how your solution works.

## 7. Fault tolerance
Design: Brief description if your project implements a solution for fault tolerance.
Detailed description how your solution works.

## 8. Security
Design: Brief description if your project implements a security policy and/or mechanism, such as authentication and/or authorization. 
Detailed description how your solution works.

## Evaluation
A table with numeric data speaks thousand words. Include a (very) brief analysis of the evaluation results.. what can be seen, is something missing, etc.

## Workload distribution
Plan of sharing the workload (wl )and estimated hours. Please fill in the real calculated workload only on the final submission of the report.

|Student name|Tasks|Estimated wl. (h)|Real wl. (h)|
|--|--|--|--|
|Jarkko Kotaniemi|blaa|100000|1|
|Vili Tiinanen|blaa|1|1000000|

















References
In case you utilized existing work or software in your project, please list the sources here.
