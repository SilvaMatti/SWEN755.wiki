
Choice of project
We chose the system "Self-Driving Car". As we explored various systems, we found this to be more interesting to understand. As we are implementing the architectural tactics for the first time, we didn't want to choose a skeptical or much complex domain and get lost in it.

Choice of Subsystem
In order to be more specific as the self-driving car is a broad topic, we had to implement a sub system or functionality. We chose automatic parking or self-parking sub-system to implement the Heartbeat tactic. We are focusing on checking whether the system has all the sensors in a perfectly working condition. These are proximity sensors which helps in detecting the closer objects (if any) and park the car accordingly.

Implementation

Choice of language
The language we chose was Java as it was a common knowledge for both team members.

Choice of techniques 

1. We created three classes that implement the actual functionality of the heartbeat (HeartbeatSender, HeartbeatReciever and FaultMonitor). When we started programming, we were not sure whether we should use packages and create objects of heartbeat classes in our actual system implementation or inherit them. But we decided to inherit the heartbeat classes. We then inherited these classes for the self-parking sub system. We had ‘Sensor’ class that extended ‘HeartbeatSender’, ‘SensorProcessor’ that extended ‘HeartbeatReciever’. This will help if we keep adding the sub systems in future (for example, if we want to specify Sensors type, we could easily extend Sensor functionality). The same scenario is applicable for Fault Monitor as well (visual, audio).

2.  We found that, the sender and receiver threads were not synchronizing when we ran the program. Hence we tried using the Sockets to implement the synchronization. As per the instructor’s advice, the subsystem need not use sockets and we had to decide between ‘threads and function calls’ or ‘processes’.  As we implemented the heartbeat tactic with threads already, we decided to keep threads and address the synchronization problem with the help of method calls. But for the next architectural tactic implementation, we are planning to create separate processes. 

3. For injecting the fault in the system, we used random number generator to kill the beat and wait if there is a lag in the system.
