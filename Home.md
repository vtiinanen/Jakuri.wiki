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
![architecture](https://github.com/vtiinanen/Jakuri/blob/main/pictures/architecture.PNG)

The clients subscribe to the event bus, where the broker server publishes a desired output and a function (the function is contained in the clients) e.g., a hash that it wants decrypted. The clients then indicate their readiness to complete the task and the broker gives them a set of inputs to compute. The clients then compute the function with the set of inputs and return whether they were successful or not. If successful they also return the correct input.

Middleware is used to send and receive instructions from the event bus.

The current design demonstrates process migration, but it can be expanded to also demonstrate code migration. Processes are distributed to the clients so that as the number of clients increases, so does the performance of the system.

We have a strong feeling that we can pull the implementation off by using off the shelf programs and libraries like MQTT. The evaluation is conducted by invoking a function call from the server and clock all the runs. The dynamic code migration seems to slip out of our scope day by day. But at the end of the day we treat it as a bonus task.

## 2. Implementation
We spin the MQTT broker with docker.

A Dispatcher server is a python program which coordinates the dispatching.

A worker runs a python program. The inner “function” of the worker can be requested with a common interface. Worker waits for a specific event to occur and only through these events the working is started.

On top of a publish/subscribe communication we create a middleware layer which handles the function invoking and worker assignment handling.

We can expand our worker capacity with external machines if the system firewalls allow it. This will of course introduce latency to our communication.


## 3. Communication
Communication is done using TCP/IP.

## 4. Naming
BusID/MachineID/WorkerID/FunctionID. Not the main point but relevant! 

Clients that indicate readiness to receive function calls are named by the broker server with an ID.

## 5. Coordination
Dispatcher server must coordinate the whole procedure of invoking workers to start working. We do this by using event matching, or more precisely, notification filtering. We do this in a centralized manner and that will allow us to use the publish-subscribe system more efficiently. 

## 6. Consistency and replication
Replica management, Permanent replicas, mirroring
In a push-based approach, also referred to as server-based protocols, updates are propagated to other replicas without those replicas even asking for the updates.

## 7. Fault tolerance
Not gonna implement really. Some tolerance mechanisms are possible to implement since we are running multiple workers.
Faults will become more common when the number of workers increases.

## 8. Security
Security is implemented by the fact that the communication between server and client(s) is limited to a certain set of commands. Escaping those limitations and to escalate access is highly unlikely. 
Simplicity should be favored according to the book. Complexity will introduce insecurities (Unix philosophy enforces simplicity too).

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
