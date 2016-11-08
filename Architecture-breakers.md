**Heartbeat –**
* Force close (Sender is dead but receiver did not find)
* Sender and receiver not in sync

**Recovery -**

* When active node is force closed, it should switch to redundant
* if redundant is force closed, the active node should warn

