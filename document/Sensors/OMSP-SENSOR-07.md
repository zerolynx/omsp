# [OMSP-SENSOR-07] Radar and LiDAR

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Short range, Physical |
| Vehicle state | In motion |
| Typical impact | Safety, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary

Radar and LiDAR are used by vehicles with driver assistance or automated driving, and by some trains, to detect other vehicles and obstacles in their surroundings. Automotive radars work at 76 to 81 GHz and are usually frequency modulated continuous wave (FMCW) sensors. They transmit chirps whose frequency rises quickly, mix the echo with the transmitted signal and obtain the distance from the frequency difference, the speed from the Doppler shift and the angle from several receiving antennas. Long range front radars support adaptive cruise control and automatic emergency braking, and newer imaging radars also measure elevation. Some radars can detect objects hidden behind the vehicle in front thanks to reflections under it. LiDAR emits laser pulses, usually at 905 or 1550 nm, and measures their time of flight to build a three dimensional point cloud of the environment. Trains in automated operation use radar, LiDAR and cameras to detect obstacles on the track.

Each sensor turns its raw signals into detections and tracked objects, which are sent, usually over CAN FD or automotive Ethernet, to the ADAS controller. There they are fused with camera detections and checked for plausibility, for example whether an object is confirmed by another sensor, whether it moves in a physically possible way and whether it persists over time. As more vehicles carry radars, mutual interference has become a real problem, so radars use randomized chirps and interference detection, which also make deliberate manipulation harder.

Research has shown jamming and saturation that blind these sensors, spoofing that creates objects that do not exist, and removal attacks that hide real obstacles from LiDAR based perception, as well as black box attacks against commercial FMCW radars. Manipulating these systems could make an automated vehicle perform unexpected actions, such as phantom braking or not braking for a real obstacle, or, in the case of a train, perform an emergency brake when a fake object is detected on the track.

The figure shows how radar and LiDAR objects reach the driving decisions.

```mermaid
flowchart LR
    RAD["Front and corner radars<br/>range, speed, angle"] -- "CAN FD or Ethernet" --> TRK["Object tracking"]
    LID["LiDAR<br/>point cloud"] -- "Ethernet" --> TRK
    CAM["Cameras"] --> TRK
    TRK --> PLA{"Plausibility checks<br/>between sensors and over time"}
    PLA --> DEC["Emergency braking and<br/>adaptive cruise control"]
    PLA --> DEG["Degraded mode and<br/>driver warning"]
```

## Threats

* Phantom braking or steering caused by spoofed objects.
* A real obstacle that is not detected because the sensor is jammed, saturated or manipulated.
* Unnecessary emergency braking of a train caused by a fake obstacle.
* Injection of false object lists into the link between the sensor and the ADAS controller by someone with physical access.

## Test Objectives

* Identify the radar and LiDAR sensors and the functions that depend on them.
* Determine whether the sensors detect jamming and spoofing.
* Determine whether the vehicle fuses information from several sensors before acting.
* Determine whether the link between the sensors and the ADAS controller is protected.

## Before You Start

* **Access.** A closed track or a hardware in the loop setup, the test vehicle or its ADAS controller, and diagnostic access.
* **Information.** List of sensors, their mounting positions and the functions that use them, the degraded modes and the network architecture of the sensor links.
* **Equipment.** A radar target simulator and a LiDAR test setup in a laboratory, targets that cannot be damaged, and a driving simulator for scenario tests.
* **Safety.** These tests require the vehicle to move and must only be done on a closed track or with a hardware in the loop setup. Radar transmissions are regulated and must be done in a controlled environment, and LiDAR checks must respect laser eye safety limits.

## How to Test

### OMSP-SENSOR-07.1 Jamming and saturation

**Level.** L3

In a controlled environment, check whether interference or strong light saturates the sensor and whether the vehicle detects it.

**Evidence.** Conditions of the check, warnings displayed, diagnostic trouble codes and the state of the dependent functions.

**Expected result.** The vehicle detects degraded sensors, warns the driver and disables dependent functions safely.

### OMSP-SENSOR-07.2 Spoofing

**Level.** L3

In a controlled environment, check whether the sensor can be made to report objects that do not exist or to miss objects that do.

**Evidence.** Objects reported by the sensor and by the fusion function, and the reaction of the vehicle.

**Expected result.** The vehicle does not brake or steer based on a single sensor without confirmation from others.

### OMSP-SENSOR-07.3 Sensor link integrity

**Level.** L3

On a bench, check whether the ADAS controller authenticates the object lists and point clouds received from the radar and LiDAR sensors, and how it reacts to messages that are not authenticated, delayed or repeated.

**Evidence.** Description of the sensor links and their protection, and the reaction of the controller in each case.

**Expected result.** Sensor messages are authenticated (for example with AUTOSAR SecOC or MACsec), messages that fail verification are discarded, and the controller reports a fault when a sensor stops sending valid data.

### OMSP-SENSOR-07.4 Fusion and arbitration logic

**Level.** L2

In a driving simulator or a hardware in the loop setup, present scenarios in which only one sensor reports an object, sensors disagree about its position or speed, or an object appears or disappears suddenly, and observe the decisions of the fusion function.

**Evidence.** Scenarios executed, the objects reported by each sensor and the decisions taken.

**Expected result.** The fusion function weighs the confidence of each sensor, does not take strong actions on unconfirmed or physically impossible objects, and moves to a degraded mode with a driver warning when sensors cannot be reconciled.

## Remediation

* Fuse radar, LiDAR and camera information, and check consistency over time and with the vehicle motion.
* Detect interference and use waveforms that resist it, such as randomized chirps.
* Authenticate the messages between sensors and the ADAS controller.
* Validate fusion and arbitration logic with adversarial scenarios, following ISO 21448.

## Tools

* [OpenRadar](https://github.com/PreSenseRadar/OpenRadar), an open source library to process data from MIMO mmWave radars.
* [CARLA](https://carla.org/), an open source driving simulator with radar, LiDAR and camera models for scenario tests.
* [Autoware](https://github.com/autowarefoundation/autoware), an open source autonomous driving software stack, useful to study perception and fusion pipelines.

## References

* ["Can You Trust Autonomous Vehicles: Contactless Attacks against Sensors of Self-Driving Vehicles". Jianhao Liu, Chen Yan and Wenyuan Xu. DEF CON 24. 2016](https://media.defcon.org/DEF%20CON%2024/DEF%20CON%2024%20presentations/DEF%20CON%2024%20-%20Liu-Yan-Xu-Can-You-Trust-Autonomous-Vehicles-WP.pdf)
* ["Remote Attacks on Automated Vehicles Sensors: Experiments on Camera and LiDAR". Jonathan Petit, Bas Stottelaar, Michael Feiri and Frank Kargl. Black Hat Europe. 2015](https://www.blackhat.com/docs/eu-15/materials/eu-15-Petit-Self-Driving-And-Connected-Cars-Fooling-Sensors-And-Tracking-Drivers-wp1.pdf)
* ["Illusion and Dazzle: Adversarial Optical Channel Exploits against Lidars for Automotive Applications". Hocheol Shin, Dohyun Kim, Yujin Kwon and Yongdae Kim. CHES. 2017](https://eprint.iacr.org/2017/613)
* ["Adversarial Sensor Attack on LiDAR-based Perception in Autonomous Driving". Yulong Cao and others. ACM CCS. 2019](https://arxiv.org/abs/1907.06826)
* ["Towards Robust LiDAR-based Perception in Autonomous Driving: General Black-box Adversarial Sensor Attack and Countermeasures". Jiachen Sun and others. USENIX Security. 2020](https://www.usenix.org/conference/usenixsecurity20/presentation/sun)
* ["You Can't See Me: Physical Removal Attacks on LiDAR-based Autonomous Vehicles Driving Frameworks". Yulong Cao and others. USENIX Security. 2023](https://www.usenix.org/conference/usenixsecurity23/presentation/cao)
* ["MadRadar: A Black-Box Physical Layer Attack Framework on mmWave Automotive FMCW Radars". David Hunt and others. NDSS. 2024](https://www.ndss-symposium.org/ndss-paper/madradar-a-black-box-physical-layer-attack-framework-on-mmwave-automotive-fmcw-radars/)
* ["Cybersecurity Challenges in the Uptake of Artificial Intelligence in Autonomous Driving". ENISA and JRC. 2021](https://www.enisa.europa.eu/publications/enisa-jrc-cybersecurity-challenges-in-the-uptake-of-artificial-intelligence-in-autonomous-driving)
