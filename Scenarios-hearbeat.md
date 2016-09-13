**Availability Scenarios**
1.
Source: random event.
Stimulus: causes a sensor to stop.
Artifact: Sensor processing unit.
Environment: while car is parking.
Response: detect sensor blackout, stop the car, and warn driver (audio, dashboard) to switch to manual mode
Response measure: car brakes completely after 3 seconds of not receiving heartbeat.

2.
Source: random event.
Stimulus: VisualDisplay --> visual warning doesn't work.
Artifact: Visual Display unit.
Environment: Car moving (including parking).
Response: detect visual warning problem, and warn driver (audio warning).
Response measure: car switches to other warning modes (if off) in 3 seconds.

**Modifiability**
Source: System Administrator
Stimulus: Adding capacity (Adding more parking sensors for accuracy)
Artifact: System hard ware devices
Environment: Design time or development 
Response:design document is modified and the feature is implemented without any faults. Now the system parks perfectly and with high accuracy. 
Response measure: since it is a design time decision, it would take few days to make changes in the design and it would involve architects to come up with proper arch.



**Usability**
Source: end user
Stimulus: wants to learn the system and adapt to the system
Artifact: self driving car
Environment: Runtime
Response:become familiar with the system warning procedure and feel comfortable
Response measure: gain of user knowledge

**Performance**
Source: one of the parking sensor (front, rear, blind spot) is down 
Stimulus: periodic events
Artifact: parking sensors
Environment: normal mode
Response: processes stimuli
Response measure: miss rate


**Security**
Source: External to the system
Stimulus: Reduce availability to system services
Artifact: System services
Environment: connected
Response: block access to services
Response measure: extent to which data services have been denied

