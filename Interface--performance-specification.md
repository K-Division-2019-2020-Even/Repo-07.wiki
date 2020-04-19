## Interface performance specification
We have identified three subsystems. They are;

1. Subsystem 1: Movement unit
2. Subsystem 2: Sensing unit
3. Subsystem 3: Notifying unit

Movement of the device can be controlled through Bluetooth Module. The Ultrasonic sensor is fixed to identify the presence of obstacles in between the path. It is programed such that it identifies the obstacles present at a distance of 15cm from the device. When the obstacle is sensed it will notify the user through the LED bulbs that are connected. Then it changes its direction. It is done by the Motor 3. Thus, sensing unit is one that contributes to two other units in working

1.Subsystem 1: Movement unit

| Types | Movement unit | Sensing unit |
| --- | --- | --- |
| Energy interaction | 0 | 0 | 
| Data interaction | 1 | 0 | 
| Material interaction | 0 | 0 | 
| Spatial interaction | 1 | 1 | 

Interface specification details:

| Types | Movement unit | Sensing unit |
| --- | --- | --- |
| Energy interaction | -| - | 
| Data interaction | Receive the input from ultrasonic sensor to change the direction | - |
| Material interaction | - | - |
| Spatial interaction |1.The subsystems are connected each other.System starts to move in forward or backward direction.|1.Obstacle is sensed through ultrasonic sensor.|
|  |2.Sensing unit is connected.|2.Notifying unit is connected.|


2.Subsystem 2: Sensing unit

| Types | Sensing unit | Notifying unit |
| --- | --- | --- | 
| Energy interaction | 0 | 0 | 
| Data interaction | 0 | 1 | 
| Material interaction | 0 | 0 | 
| Spatial interaction | 1 | 1 | 

Interface specification details:
| Types | Sensing unit | Notifying unit |
| --- | --- | --- |
| Energy interaction | -| - | 
| Data interaction | - | Receive input from ultrasonic sensor and notify user. |
| Material interaction | - | - |
| Spatial interaction |1.The subsystems are connected each other.Obstacle is sensed  through ultrasonic sensor.|1.led blinks if obstacle is present.|
|  |2.Notifying unit is connected. |2.Sensing unit is connected. |


3. Subsystem 3: Notifying unit

| Types | Notifying unit | Movement unit |
| --- | --- | --- |
| Energy interaction | 0 | 0 | 
| Data interaction | 0 | 1 | 
| Material interaction | 0 | 0 | 
| Spatial interaction | 1 | 1 | 

Interface specification details:
| Types | Notifying unit | Movement unit |
| --- | --- | --- |
| Energy interaction | -| - | 
| Data interaction | Receive the input from ultrasonic sensor to change the direction | 0 | 
| Material interaction | - | - |
| Spatial interaction |1.The subsystems are connected each other.When obstacle is sensed led blinks.|1.The subsystems are connected each other.System moves in forward or backward direction.|
|  |2.Sensing unit is connected.|2.Sensing unit is connected.|