### Embedded Systems and IoT  - ISI LT - a.y. 2025/2026

## Assignment #03 - *Room Digital Twin* 

v1.0.0-20261201
 
We want to develop an IoT system to realise a simple *digital twin* of a room.

### General description 

A digital twin (DT) is a software system functioning as a sort of digital/virtual replica or *model* of some physical asset, its physical twin. In this case, the physical twin is a room. 

As a model, the DT is meant to keep track and represent some selected  set of properties of the physical twin, updating them in real-time. In particular, the room digital twin must capture: 
- the temperature of the room
- the state of the light (on, off)
- the state of the door (locked, unlocked)  
- if there is someone inside or not

In order to be updated in real-time, the digital twin is connected with its physical twin by means of an IoT system. This alignment/synchronisation process is called *twinning* or *shadowing*. For the room digital twin the MQTT protocol is used for this purpose.

Besides mirroring properties, a digital twin may augment the functionalities of the physical asset. The room digital twin allows to:
- turn on/off the light of the room
- lock/unlock the door of the room
- set/unset an ALARM modality

Finally, a digital twin is not a standalone application (in our case): it is a service, exposing an API to access the state of the physical asset and to interacti with it. The room digital twin exposes an HTTP API, that allow to get the properties and to do the actions described above. In this case, a simple dashboard is used to access and interact with the DT.

### Subsystems and components

 The system is composed of 3 subsystems: 

![layout](assignment-03-sketch.png)

- **Room Physical Twin Controller (RPT)** - based on ESP
  - Embedded system connected to the physical asset (the room)
  - It interacts with the Room Digital Twin Service via MQTT
- **Room Digital Twin Service (RDT)**  - Back-end, running on a PC
  - Software system presenting the digital twin of the room
  - It interacts via MQTT with the Room Physical Twin Controller  
  - It interacts via HTTP with the Room Digital Twin Dashboard 
- **Room Digital Twin Dashboard (RDB)** - Frontend/web app, running on the PC or any device
  - Front-end for users to visualise data and interact with the digital twin
  - it interacts via HTTP with the Room Digital Twin Service

#### Hardware components 

The **PTC** is a SoC ESP32 board controlling facilities of the room and with the required sensors to support the twinning process. In particular provides:
- a led to represent the light of the room
- a light switch (tactile button) to turn on/off the light
- a temperature sensor to detect the temperature of the room
- a servo motor to lock/unlock the door
- a light detector to detect the light intensity of the room
- a pir to detect the presence

### Functionalities

The dashboard provides users the possibility to:
- display in real-time the state state of the room (temperature, light state, door state, room occupancy)
  - for the temperature only, display the recent history, choosing some time interval (minutes, hours,...)
- turn on/off the light, to lock/unlock the door 
- set/unset the ALARM of the room
  - when setting the ALARM modality the door ls locked and the dashbord is notified (with an alarm) if someone is detected inside. 

Finally, the DT system must provide also "smart" functionalities:
- turn off the light if there is no one in the room, for more than T1 seconds
- turn on the light, if there is someone in the room, for at least T2 seconds, and the light intensity is low.

### The assignment

Design and develop a prototype of the Tank Monitoring system, considering as further  requirements:
- About the **RPT** subsystem:
  - it must run on an ESP32 (or an equivalent SoC board).
  - The control logic must be designed using the techniques described in the course (FSM, tasks) and implemented exploiting the RTOS support.
- About the **RDT** subsystem: 
  - It must run on a PC, as a server/back-end.
  - No specific constraints about the programming/sw technology to be used.
- About the **RDB** subsystem:
  - It must run on a PC
  - No specific constraints about the programming/sw technology to be used.

For any aspect not specified, you are free to choose the approach you consider more useful or valuable.

**The Deliverable**

The deliverable consists in a zipped folder assignment-03.zip including 4 subdirectories - one for each subsystem: `rpt`,`rdt`, `rdb``) - and a `doc` subdirectory, including the report. The report must be in PDF or MD (`report.pdf` or `report.md`) must include a high-level description of the behaviour of subsystems (using FSMs), a representation of the schema/breadboard and the link to a short video demonstrating the system.



