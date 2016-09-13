**Availability Scenarios**
1.
Source: random event.
Stimulus: causes a sensor to stop.
Artifact: Sensor processing unit.
Environment: while car is parking.
Response: detect sensor blackout, stop the car, and warn driver (audio, dashboard) to switch to manual mode
Response measure: car brakes completely after 3 seconds of not receiving heartbeat.

A random event causes the sensor to stop. this will effect the sensor processing unit while the car is parking. the car should brake completely after 3 seconds of detecting the black out and warn the driver to switch to manual mode.
 
2.
Source: random event.
Stimulus: VisualDisplay --> visual warning doesn't work.
Artifact: Visual Display unit.
Environment: Car moving (including parking).
Response: detect visual warning problem, and warn driver (audio warning).
Response measure: car switches to other warning modes and activates them if disabled (if off) in 3 seconds.

A random event will cause the visual warnings to not being displayed. The visual display unit malfunctions while car is moving. In 3 seconds the system should warn the user with other warning systems (audio) and switch to other warning modes if they are disabled.

**Modifiability**
Source: System Developer/ Architect
Stimulus: Adding capacity (Adding more parking sensors for accuracy)
Artifact: System hard ware devices
Environment: Design time or development 
Response:design document is modified and the feature is implemented without any faults. Make changes in the design and to update the software so that the system parks perfectly and with high accuracy.
Response measure: It would take two sprint cycles 

A System Architect/ developer wants to add more parking sensors for accuracy. This can be done in development time by adding more instances of the sensor. This will take two sprint cycles to make changes to the system design and developers implementing them so as to achieve high accuracy while parking.


**Usability**
Source: end user
Stimulus: wants to learn the system and adapt to the system
Artifact: self driving car
Environment: Runtime
Response:become familiar with the system warning procedure and feel comfortable
Response measure: gain of user knowledge

The end user tries to learn the system and adapt easily to it. At runtime in the self driving car, if the system sends a warning message, user is already aware of how to manage the scenario and feels comfortable.

**Performance**
Source: one of the parking sensor (front, rear, blind spot) is down 
Stimulus: periodic events
Artifact: parking sensors
Environment: normal mode
Response: processes stimuli
Response measure: data loss

The fault detection component will check periodically, if one of the parking sensors is down while in normal mode. The system should then respond to the raised stimulus immediately as there is no data found from the sensor which is down.

**Security**
Source: External to the system
Stimulus: Tries to access system service
Artifact: System services
Environment: connected
Response: block access to services
Response measure: extent to which data services have been denied

If an intruder breaks in to the car, the system services should be reduced as the person in the car is not authorized. This should enable the services to be blocked to maximum extent so that he/she should not be able to do anything.