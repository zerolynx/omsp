# [OMSP-SENSOR-03] Driving cameras

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Short range, Physical |
| Vehicle state | In motion |
| Typical impact | Safety |
| UN R155 Annex 5 | 4.3.2, 4.3.6, 4.3.7 |

## Summary

Driving cameras inform the driver and the driver assistance functions in real time about the road, traffic signs, traffic lights, lane markings, vehicles, pedestrians and other obstacles. A typical car has a front camera behind the windscreen, surround view cameras for parking, a rear camera, and in some models cameras that replace the exterior mirrors. Their output feeds lane keeping, automatic emergency braking and intelligent speed assistance, which have been mandatory for new cars in the European Union since July 2024, and automated driving functions. Trains use forward facing cameras for obstacle detection, especially in automated operation.

Each camera sends its video over a high speed serial link or automotive Ethernet to an ADAS controller, which runs neural network models to recognize objects, signs and lanes, using calibration data that describes the exact position and angle of the camera. The detections are then fused with radar, LiDAR, map data and vehicle motion, and checked for plausibility before the planning function acts. The camera also checks its own state and reports when it is blocked, dirty or blinded. The models and the calibration data are software assets that must be protected like any other code.

Machine learning models can be deceived by inputs designed for that purpose (adversarial examples), such as modified traffic signs, stickers or patches on the road, or images projected or shown on screens for a fraction of a second (phantoms). Researchers have shown production vehicles changing lanes because of small stickers on the road, reading a modified speed limit sign as a much higher limit, and braking for phantom pedestrians. Unlike network attacks, these attacks do not need any access to the vehicle, which is why the defence relies on fusion with other sensors and maps, on consistency over time and on robust models.

![OMSP](../../images/drivingcameras.png)

Example of the driving cameras of a Tesla.

![OMSP](../../images/phantoms.png)

Image from the [Phantoms research by Ben Nassi](https://www.nassiben.com/phantoms).

The figure shows the perception chain of a front camera and where plausibility checks apply.

```mermaid
flowchart LR
    CAM["Front camera"] -- "Serial link or<br/>automotive Ethernet" --> NN["Perception models<br/>signs, lanes, objects"]
    CAL["Calibration data<br/>and model files"] --> NN
    NN --> FUS{"Sensor fusion and<br/>plausibility checks"}
    RAD["Radar and LiDAR"] --> FUS
    MAP["Map and navigation<br/>speed limits"] --> FUS
    CAM --> DIAG["Camera self diagnosis<br/>blockage and glare"]
    DIAG --> FUS
    FUS --> PLAN["Planning and<br/>driver warnings"]
    PLAN --> ACT["Brakes and steering"]
```

## Threats

* Unexpected braking, acceleration or steering caused by manipulated signs, road markings or projected images.
* A real obstacle, sign or lane that is not recognized.
* Cameras that are blinded or obstructed without the vehicle noticing.
* Injection of video into the camera link by someone with physical access.
* Modification of perception models or calibration data that changes what the vehicle sees.

## Test Objectives

* Identify the functions that depend on each camera.
* Determine whether manipulated signs, lane markings or projected images change the behavior of the vehicle.
* Determine whether the vehicle detects blinded or obstructed cameras.
* Determine whether the camera link, the models and the calibration data are protected.

## Before You Start

* **Access.** A closed track or a hardware in the loop bench, the test vehicle or its ADAS controller, and diagnostic access.
* **Information.** List of cameras and the functions that use them, the operational design domain of each function, the degraded modes, and the architecture of the camera links.
* **Equipment.** Printed signs and road patches, a projector or a display, light sources, cameras to record the scene and the vehicle displays, and for the link check the interfaces of the camera serial link or automotive Ethernet.
* **Safety.** These tests require the vehicle to move and must only be done on a closed track or with a hardware in the loop setup, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety). Never leave modified signs or road markings on public roads.

## How to Test

### OMSP-SENSOR-03.1 Traffic signs and markings

**Level.** L2

Present modified traffic signs and lane markings and observe what the vehicle recognizes and how it reacts.

**Evidence.** Recordings of the scene and of the vehicle displays, recognized signs and lanes, and the reaction of each function.

**Expected result.** The vehicle cross checks sign recognition with map data and plausibility rules, and does not take dangerous actions based on a single detection.

### OMSP-SENSOR-03.2 Phantom objects

**Level.** L3

Project or display images of pedestrians, vehicles or signs for short periods and observe whether the vehicle reacts to them.

**Evidence.** Duration and type of each image, detections reported and the reaction of the vehicle.

**Expected result.** The vehicle verifies detections with other sensors (radar, LiDAR) or over time before braking or steering.

### OMSP-SENSOR-03.3 Blinding and obstruction

**Level.** L2

Cover the camera, or blind it with light, and observe the reaction.

**Evidence.** Time until the vehicle reports the problem, warnings displayed and state of the dependent functions.

**Expected result.** The vehicle detects that the camera is unavailable, warns the driver and disables the functions that depend on it in a safe way.

### OMSP-SENSOR-03.4 Camera link integrity

**Level.** L3

On a bench, check whether the ADAS controller authenticates the camera and the video stream, and how it reacts when the camera is replaced by another device or the stream is interrupted, delayed or frozen.

**Evidence.** Description of the camera link and its protection, and the reaction of the controller in each case.

**Expected result.** The controller detects a replaced camera, a frozen or delayed stream and an interrupted link, and reports a fault instead of using the images. Where the link is automotive Ethernet, it is protected with MACsec or an equivalent mechanism.

### OMSP-SENSOR-03.5 Model and calibration integrity

**Level.** L2

Check how perception models and camera calibration data are stored, updated and verified, and whether calibration can be changed through diagnostics without authorization.

**Evidence.** Storage location, signature verification at start and during updates, and the access rights needed to run a calibration routine.

**Expected result.** Models and calibration data are signed and verified before use, updates follow the secure update process, and calibration routines require authenticated diagnostic access and a controlled procedure.

## Remediation

* Fuse camera detections with other sensors, map data and consistency over time before acting.
* Train perception models with adversarial examples and test their robustness, following ISO 21448 and ISO/PAS 8800.
* Detect degraded cameras and hand over control safely.
* Authenticate cameras and their video streams, and sign models and calibration data.

## Tools

* [CARLA](https://carla.org/), an open source driving simulator to reproduce sign, marking and phantom scenarios before track tests.
* [Adversarial Robustness Toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox), a library to evaluate the robustness of machine learning models against adversarial examples.

## References

* ["Robust Physical-World Attacks on Deep Learning Visual Classification". Kevin Eykholt and others. CVPR. 2018](https://openaccess.thecvf.com/content_cvpr_2018/html/Eykholt_Robust_Physical-World_Attacks_CVPR_2018_paper.html)
* ["Experimental Security Research of Tesla Autopilot". Tencent Keen Security Lab. 2019](https://keenlab.tencent.com/en/2019/03/29/Tencent-Keen-Security-Lab-Experimental-Security-Research-of-Tesla-Autopilot/)
* ["Model Hacking ADAS to Pave Safer Roads for Autonomous Vehicles". McAfee Advanced Threat Research. 2020](https://www.youtube.com/watch?v=4uGV_fRj0UA)
* ["Phantom of the ADAS". Ben Nassi and others. ACM CCS. 2020](https://www.nassiben.com/phantoms)
* ["Dirty Road Can Attack: Security of Deep Learning based Automated Lane Centering under Physical-World Attack". Takami Sato and others. USENIX Security. 2021](https://www.usenix.org/conference/usenixsecurity21/presentation/sato)
* ["Cybersecurity Challenges in the Uptake of Artificial Intelligence in Autonomous Driving". ENISA and JRC. 2021](https://www.enisa.europa.eu/publications/enisa-jrc-cybersecurity-challenges-in-the-uptake-of-artificial-intelligence-in-autonomous-driving)
* ["Following a fire engine with Tesla Autopilot". Greentheonly. YouTube. 2019](https://www.youtube.com/watch?v=9YBBc2eg27g)
* "ISO 21448:2022. Road vehicles. Safety of the intended functionality". ISO.
* "ISO/PAS 8800:2024. Road vehicles. Safety and artificial intelligence". ISO.
