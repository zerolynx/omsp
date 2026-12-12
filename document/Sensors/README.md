# [OMSP-SENSOR] Sensors

## Summary

Every industrial system relies on sensors to know the context in which it operates. In a vehicle, some of them are essential to know its own state (temperature, wheel speed, battery state, tire pressure). Others are not needed to move the vehicle, but improve safety, make it easier to drive or prevent accidents, such as cameras, radars, LiDAR and ultrasonic sensors. In vehicles with driver assistance (ADAS) or automated driving, these perception sensors take part directly in driving decisions such as emergency braking, lane keeping and automated parking, and in the European Union many of these functions have been mandatory for new vehicles since the General Safety Regulation (EU) 2019/2144.

Perception works as a chain. Each sensor has a controller that turns raw signals into detections (objects, lanes, traffic signs, free space). A sensor fusion function, usually in an ADAS domain controller, combines the detections of different sensor types with map and vehicle data, checks that they are plausible (an object seen by the radar should also be seen by the camera, and it should move consistently over time), and passes a model of the environment to the planning function, which commands the brakes, the steering and the powertrain. Functional safety (ISO 26262) and the safety of the intended functionality (ISO 21448) deal with faults and performance limits. Cybersecurity adds deliberate manipulation, which an attacker can design to defeat those plausibility checks.

Sensor attacks usually do not need access to any network of the vehicle, because it is enough to manipulate what the sensor perceives. Jamming saturates a sensor so that it sees nothing, spoofing injects false echoes or objects, and adversarial inputs are objects or images designed to be misclassified by machine learning models. They must therefore be considered even for vehicles without connectivity. Sensors can also leak data, such as the fixed identifiers of tire sensors or the recordings of cameras. In railways, trains read trackside balises to know their position and speed limits, automated trains use obstacle detection, and the driver's vigilance is supervised by on board devices.

The figure shows a simplified perception architecture and where each control applies.

```mermaid
flowchart LR
    TPMS["Tire pressure sensors<br/>SENSOR-01"] --> BCM["Body controller<br/>and driver warnings"]
    US["Ultrasonic sensors and<br/>corner radars<br/>SENSOR-02"] --> FUS
    CAM["Driving cameras<br/>SENSOR-03"] --> FUS
    RAD["Radar and LiDAR<br/>SENSOR-07"] --> FUS
    DMS["Driver monitoring and<br/>hands on detection<br/>SENSOR-06"] --> FUS
    FUS{"Sensor fusion and<br/>plausibility checks"} --> PLAN["Planning"]
    PLAN --> ACT["Brakes, steering<br/>and powertrain"]
    SEC["Security cameras<br/>SENSOR-04"] --> TCU["Telematics unit<br/>and back end"]
    BAL["Balises and beacons<br/>SENSOR-05"] --> OBU["ETCS on board unit"]
    OBU --> BRK["Train speed supervision<br/>and braking"]
```

## Controls

* [**OMSP-SENSOR-01** Tire pressure monitoring system (TPMS)](./OMSP-SENSOR-01.md)
* [**OMSP-SENSOR-02** Proximity sensors](./OMSP-SENSOR-02.md)
* [**OMSP-SENSOR-03** Driving cameras](./OMSP-SENSOR-03.md)
* [**OMSP-SENSOR-04** Security cameras](./OMSP-SENSOR-04.md)
* [**OMSP-SENSOR-05** External beacons](./OMSP-SENSOR-05.md)
* [**OMSP-SENSOR-06** Cabin safety sensors](./OMSP-SENSOR-06.md)
* [**OMSP-SENSOR-07** Radar and LiDAR](./OMSP-SENSOR-07.md)
