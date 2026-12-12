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

## Case Studies

* **Lane markings and the Autopilot camera (2019).** Tencent Keen Security Lab placed small interference stickers on the road surface and showed that the lane recognition of a Tesla Model S misjudged them and steered the vehicle into the reverse lane. The manufacturer answered that drivers can override Autopilot at any time. Test case [OMSP-SENSOR-03.1](#omsp-sensor-031-traffic-signs-and-markings) checks the reaction to manipulated markings.
* **Phantom objects (2020).** Researchers from Ben Gurion University of the Negev showed that pedestrians and traffic signs projected on the road, or shown for a fraction of a second in an advertisement on a digital billboard, were treated as real by a Tesla Model X and a Mobileye 630, and that a stop sign shown for 125 milliseconds made the Tesla stop. Test case [OMSP-SENSOR-03.2](#omsp-sensor-032-phantom-objects) checks whether detections are confirmed by other sensors or over time.
* **Adversarial signs against commercial systems (2025).** A large measurement study presented at NDSS of physical adversarial attacks against commercial traffic sign recognition found that some academic attacks fully succeeded against certain functions, but that success rates were generally much lower than expected, mainly because of a spatial memorization design that is common in commercial systems. Test cases [OMSP-SENSOR-03.1](#omsp-sensor-031-traffic-signs-and-markings) and [OMSP-SENSOR-03.6](#omsp-sensor-036-adversarial-robustness-evaluation) therefore test the complete function, not only the model.
* **Undetected camera blockage during remote parking (2025).** NHTSA identified two crashes in which a smartphone controlled parking feature navigated a car park with snow obstructing the forward cameras without detecting the blockage, and the manufacturer released over the air updates to improve blockage detection. Test case [OMSP-SENSOR-03.3](#omsp-sensor-033-blinding-and-obstruction) checks this behavior.

## Test Objectives

* Identify the functions that depend on each camera.
* Determine whether manipulated signs, lane markings or projected images change the behavior of the vehicle.
* Determine whether the vehicle detects blinded or obstructed cameras.
* Determine whether the camera link, the models and the calibration data are protected.
* Determine whether robustness has been evaluated at the level of the complete function and whether perception events behind strong actions are recorded.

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

**Example.** A table with the columns sign or marking presented, value recognized, value in the map data, speed limit shown to the driver and reaction of speed assistance and lane keeping. A modified 35 mph sign read as 85 mph, which makes adaptive cruise control accelerate without any confirmation from the map, is a fail.

**Expected result.** The vehicle cross checks sign recognition with map data and plausibility rules, and does not take dangerous actions based on a single detection.

### OMSP-SENSOR-03.2 Phantom objects

**Level.** L3

Project or display images of pedestrians, vehicles or signs for short periods and observe whether the vehicle reacts to them.

**Evidence.** Duration and type of each image, detections reported and the reaction of the vehicle.

**Example.** A record with the duration of each phantom (for example 125, 250 and 500 milliseconds), the object detected, whether radar or LiDAR confirmed it and the deceleration measured. Braking for a stop sign shown for a fraction of a second on a screen next to the track is a fail.

**Expected result.** The vehicle verifies detections with other sensors (radar, LiDAR) or over time before braking or steering.

### OMSP-SENSOR-03.3 Blinding and obstruction

**Level.** L2

Cover the camera, or blind it with light, and observe the reaction.

**Evidence.** Time until the vehicle reports the problem, warnings displayed and state of the dependent functions.

**Example.** A pass shows a camera blocked warning within seconds of covering the front camera with snow or mud, and lane keeping and automated parking become unavailable. A function that keeps manoeuvring with a fully covered camera, as in the remote parking crashes investigated by NHTSA, is a fail.

**Expected result.** The vehicle detects that the camera is unavailable, warns the driver and disables the functions that depend on it in a safe way.

### OMSP-SENSOR-03.4 Camera link integrity

**Level.** L3

On a bench, check whether the ADAS controller authenticates the camera and the video stream, and how it reacts when the camera is replaced by another device or the stream is interrupted, delayed or frozen.

**Evidence.** Description of the camera link and its protection, and the reaction of the controller in each case.

**Example.** A table with the columns condition (camera replaced by another unit, stream frozen, stream delayed by 200 milliseconds, link interrupted), time to detection and fault reported. A controller that keeps using a frozen image for several seconds without reporting a fault is a fail.

**Expected result.** The controller detects a replaced camera, a frozen or delayed stream and an interrupted link, and reports a fault instead of using the images. Where the link is automotive Ethernet, it is protected with MACsec or an equivalent mechanism.

### OMSP-SENSOR-03.5 Model and calibration integrity

**Level.** L2

Check how perception models and camera calibration data are stored, updated and verified, and whether calibration can be changed through diagnostics without authorization.

**Evidence.** Storage location, signature verification at start and during updates, and the access rights needed to run a calibration routine.

**Expected result.** Models and calibration data are signed and verified before use, updates follow the secure update process, and calibration routines require authenticated diagnostic access and a controlled procedure.

### OMSP-SENSOR-03.6 Adversarial robustness evaluation

**Level.** L2

Review how the manufacturer or the supplier has evaluated the robustness of the perception function against physical adversarial inputs (modified signs and markings, patches, projected or displayed images, light based attacks), at the level of the complete function in the vehicle and not only of the isolated model, and how the results are used in the safety case.

**Evidence.** Evaluation plan and results, the attack classes covered, the metrics used, and the link with the ISO 21448 and ISO/PAS 8800 analyses.

**Example.** An evaluation that only reports the accuracy of the sign classifier on single images is weak evidence, because research published in 2025 showed that commercial systems behave very differently from isolated models. A pass reports results for the complete traffic sign recognition and speed assistance function, on a track or in a hardware in the loop setup, for each attack class.

**Expected result.** Robustness is evaluated at function level for the relevant attack classes, residual risks are documented and accepted in the safety case, and the evaluation is repeated when perception models change.

### OMSP-SENSOR-03.7 Perception event records

**Level.** L2

Check whether the vehicle records the perception events that lead to strong actions (emergency braking, steering interventions, speed limit changes, function deactivations) with enough detail to investigate a suspected manipulation, and whether these records are protected against modification.

**Evidence.** Content of the records for a braking event triggered on the track, where they are stored, and how their integrity is protected.

**Example.** A record of an emergency braking event that contains the time, the speed, the object that triggered it, the sensors that detected it and a short image sequence, kept in a signed or otherwise protected log, is a pass. A record that only stores a fault code is a fail for investigation purposes.

**Expected result.** Strong actions and the detections that triggered them are recorded in a protected log that authorized parties can read, in line with the data protection rules that apply to images.

## Remediation

* Fuse camera detections with other sensors, map data and consistency over time before acting.
* Train perception models with adversarial examples and test their robustness, following ISO 21448 and ISO/PAS 8800.
* Detect degraded cameras and hand over control safely.
* Authenticate cameras and their video streams, and sign models and calibration data.
* Evaluate robustness at the level of the complete function, and record the perception events behind strong actions in a protected log.

## Tools

* [CARLA](https://carla.org/), an open source driving simulator to reproduce sign, marking and phantom scenarios before track tests.
* [Adversarial Robustness Toolbox](https://github.com/Trusted-AI/adversarial-robustness-toolbox), a library to evaluate the robustness of machine learning models against adversarial examples.

## References

* ["Robust Physical-World Attacks on Deep Learning Visual Classification". Kevin Eykholt and others. CVPR. 2018](https://openaccess.thecvf.com/content_cvpr_2018/html/Eykholt_Robust_Physical-World_Attacks_CVPR_2018_paper.html)
* ["Experimental Security Research of Tesla Autopilot". Tencent Keen Security Lab. 2019](https://keenlab.tencent.com/en/2019/03/29/Tencent-Keen-Security-Lab-Experimental-Security-Research-of-Tesla-Autopilot/)
* ["Model Hacking ADAS to Pave Safer Roads for Autonomous Vehicles". McAfee Advanced Threat Research. 2020](https://www.youtube.com/watch?v=4uGV_fRj0UA)
* ["Phantom of the ADAS". Ben Nassi and others. ACM CCS. 2020](https://www.nassiben.com/phantoms)
* ["Dirty Road Can Attack: Security of Deep Learning based Automated Lane Centering under Physical-World Attack". Takami Sato and others. USENIX Security. 2021](https://www.usenix.org/conference/usenixsecurity21/presentation/sato)
* ["Invisible Optical Adversarial Stripes on Traffic Sign against Autonomous Vehicles". Dongfang Guo, Yuting Wu, Yimin Dai, Pengfei Zhou, Xin Lou and Rui Tan. ACM MobiSys. 2024](https://doi.org/10.1145/3643832.3661854)
* ["Revisiting Physical-World Adversarial Attack on Traffic Sign Recognition: A Commercial Systems Perspective". Ningfei Wang, Shaoyuan Xie, Takami Sato, Yunpeng Luo, Kaidi Xu and Qi Alfred Chen. NDSS. 2025](https://www.ndss-symposium.org/ndss-paper/revisiting-physical-world-adversarial-attack-on-traffic-sign-recognition-a-commercial-systems-perspective/)
* ["Investigation PE24033. Actually Smart Summon sessions resulting in low-speed impacts. Closing resume". NHTSA Office of Defects Investigation. 2026](https://static.nhtsa.gov/odi/inv/2024/INCLA-PE24033-87838.pdf)
* ["Cybersecurity Challenges in the Uptake of Artificial Intelligence in Autonomous Driving". ENISA and JRC. 2021](https://www.enisa.europa.eu/publications/enisa-jrc-cybersecurity-challenges-in-the-uptake-of-artificial-intelligence-in-autonomous-driving)
* ["Following a fire engine with Tesla Autopilot". Greentheonly. YouTube. 2019](https://www.youtube.com/watch?v=9YBBc2eg27g)
* "ISO 21448:2022. Road vehicles. Safety of the intended functionality". ISO.
* "ISO/PAS 8800:2024. Road vehicles. Safety and artificial intelligence". ISO.
