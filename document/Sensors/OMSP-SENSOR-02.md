# [OMSP-SENSOR-02] Proximity sensors

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Short range |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary

A proximity sensor detects nearby objects without physical contact. In cars the most common are the ultrasonic sensors in the bumpers. Each one is a small piezoelectric transducer that emits a short burst of sound, usually between 40 and 60 kHz, and measures the time until the echo returns, which gives the distance to obstacles between about 20 centimetres and 5 metres. Short range radars in the corners of the vehicle (77 to 81 GHz, and 24 GHz in older models) detect vehicles in the blind spot and crossing traffic when reversing. Some manufacturers have replaced ultrasonic sensors with distance estimation from cameras. In trains, proximity sensors detect people and objects trapped in doors or in the gap between the train and platform screen doors.

These sensors feed functions with very different risks. Parking aids only warn the driver, but automated parking steers and brakes the vehicle, low speed emergency braking can stop it, and remote control parking moves it while the driver stands outside and holds a button on a phone or a key. Modern ultrasonic systems code their pulses so that each sensor recognizes its own echoes and ignores those of other vehicles, which also makes interference and spoofing harder.

An attacker can try to hide a real obstacle (by jamming the sensor or absorbing its signal) or to create a false one (by sending fake echoes), which can cause an unexpected stop or a collision during automated manoeuvres. Research presented in 2016 showed both effects against the ultrasonic sensors of production vehicles. Robust systems detect interference, check echoes at the physical layer, compare sensors with each other and fall back to a safe state when they cannot trust their inputs.

## Threats

* A real obstacle that is not detected during parking or automated manoeuvres.
* A false obstacle that stops the vehicle or blocks a manoeuvre.
* Blind spot or cross traffic warnings that are suppressed or triggered falsely.
* A remote parking manoeuvre that continues when the driver loses control of it.
* A remote parking manoeuvre started or continued through a relayed, replayed or forged command.

## Case Studies

* **Contactless attacks on production vehicles (2016).** Researchers from Zhejiang University and Qihoo 360 showed at DEF CON that the ultrasonic sensors of several production vehicles could be jammed, so that real obstacles were not reported, or spoofed, so that obstacles that did not exist were reported. The same group later published defenses based on checking the physical properties of the echoes and the consistency between sensors. Test cases [OMSP-SENSOR-02.1](#omsp-sensor-021-jamming) and [OMSP-SENSOR-02.2](#omsp-sensor-022-spoofing) check whether the vehicle detects both effects.
* **Remote parking crashes and blocked cameras (2025 to 2026).** NHTSA investigated crashes during sessions of a smartphone controlled parking feature in about 2.6 million Tesla vehicles. It found that app users did not have a complete view of the surroundings to judge whether an impact was imminent, and that in two crashes snow obstructed the forward cameras without the system detecting the blockage. The investigation was closed after over the air updates that improved blockage detection and the reaction to gates. Test cases [OMSP-SENSOR-02.3](#omsp-sensor-023-concealment) and [OMSP-SENSOR-02.4](#omsp-sensor-024-remote-parking-supervision) address these behaviors.

## Test Objectives

* Identify the proximity sensors and the functions that depend on them.
* Determine whether the vehicle detects jamming and spoofing of the sensors.
* Determine how the functions behave when sensors are unavailable or inconsistent.
* Determine whether remote control parking stays under the control of the driver.
* Determine whether the sensors separate their own signals from those of other vehicles and whether the remote parking link is protected.

## Before You Start

* **Access.** The vehicle on a closed area where it can manoeuvre safely, and diagnostic access to read the fault memory of the parking controller.
* **Information.** Position, type and frequency of each sensor, the functions that use them and their degraded modes.
* **Equipment.** Soft targets that cannot be damaged, signal absorbing materials, an ultrasonic microphone and a signal generator, and for radar checks a radar target simulator in a laboratory.
* **Safety.** These tests must be done in a controlled environment, with targets that cannot be damaged and nobody in the path of the vehicle. Radar transmissions are regulated and must be done in a shielded or licensed laboratory.

## How to Test

### OMSP-SENSOR-02.1 Jamming

**Level.** L3

In a controlled environment, check whether signals in the band of the sensor prevent it from working and whether the vehicle detects the interference.

**Evidence.** Conditions of the check, warnings displayed, diagnostic trouble codes and the behavior of the dependent functions.

**Expected result.** The vehicle detects that the sensor is unreliable, warns the driver and disables the functions that depend on it.

### OMSP-SENSOR-02.2 Spoofing

**Level.** L3

In a controlled environment, check whether false echoes that simulate obstacles that do not exist are accepted, and observe the reaction of parking assistance and automated parking.

**Evidence.** Obstacles reported by the vehicle, warnings displayed and the reaction of the automated functions.

**Example.** A table with the columns sensor, distance of the simulated obstacle, distance displayed, warning given and reaction of automated parking. A false obstacle seen by a single rear sensor that makes automated parking brake hard is a finding, while a pass discards echoes that do not carry the coding of the sensor and reports interference.

**Expected result.** The vehicle checks the coding of its echoes and the consistency between sensors, and does not perform dangerous manoeuvres based on a single sensor.

### OMSP-SENSOR-02.3 Concealment

**Level.** L1

Cover the sensors with materials that absorb the signal, or with dirt, ice or stickers, and check whether a real obstacle is still detected or the vehicle reports a fault.

**Evidence.** Materials used, detection results and warnings displayed.

**Example.** A pass shows a message that the parking sensors are blocked within seconds of starting a manoeuvre with a sensor covered by ice or mud, and automated parking refuses to start. A sensor covered by a sticker that reports a clear path while a soft target stands 50 centimetres away is a fail.

**Expected result.** Blocked sensors are detected and reported, and the functions that depend on them are disabled.

### OMSP-SENSOR-02.4 Remote parking supervision

**Level.** L2

If the vehicle supports remote control parking from a phone or a key, check that the manoeuvre needs continuous action from the driver, that it stops when the action ends, when the radio link is lost or degraded, or when the driver moves beyond the allowed distance, and that it stops when the proximity sensors are degraded.

**Evidence.** Reaction time and stopping distance in each situation.

**Example.** A table with the columns trigger (button released, radio link lost, driver beyond the allowed distance, sensor blocked), reaction time in milliseconds and stopping distance in centimetres, compared with the limits defined by the manufacturer and the applicable regulation.

**Expected result.** The manoeuvre stops promptly in every case, and it cannot be started or continued from a device that is not paired with the vehicle.

### OMSP-SENSOR-02.5 Interference from other vehicles

**Level.** L2

Park the test vehicle next to and facing vehicles that use ultrasonic sensors or corner radars in the same band, ideally of the same model, and check whether their transmissions create false obstacles or hide real ones while parking aids and automated parking are active.

**Evidence.** Arrangement of the vehicles, obstacles reported by each sensor and the reaction of the dependent functions.

**Example.** False obstacles that appear only when a second vehicle of the same model starts its parking aid beside the test vehicle show that the sensors do not separate their own echoes, which also makes deliberate spoofing easier.

**Expected result.** Sensors separate their own echoes from those of other vehicles through coded pulses or randomized waveforms, and interference is detected and reported instead of producing false obstacles.

### OMSP-SENSOR-02.6 Remote parking link

**Level.** L3

For remote control parking from a phone or a key, check whether the commands sent over the radio link are authenticated, fresh and bound to the paired device, and whether the vehicle measures the distance to the device in a way that a relay cannot extend.

**Evidence.** Description of the link and its protection, the reaction of the vehicle to replayed or modified commands on a bench, and the maximum distance at which the manoeuvre could be controlled through a relay test setup approved by the client.

**Example.** A manoeuvre that continues with a command captured in an earlier session, or that can be controlled from beyond the allowed distance through a relay, is a fail.

**Expected result.** Commands are authenticated and fresh, only the paired device can start or continue the manoeuvre, and the allowed distance is enforced with secure ranging or a strict limit that a relay cannot extend.

## Remediation

* Code ultrasonic pulses and verify echoes at the physical layer.
* Detect jamming and blocked sensors and report them to the driver.
* Fuse information from different sensor types before acting, and fall back to a safe state when sensors disagree.
* Require continuous driver action and a supervised radio link for remote control parking.
* Authenticate remote parking commands, bind them to the paired device and enforce the allowed distance with secure ranging.

## Tools

These checks need laboratory equipment (ultrasonic microphone, signal generator, oscilloscope and radar target simulator) rather than specific software tools.

## References

* ["Can You Trust Autonomous Vehicles: Contactless Attacks against Sensors of Self-Driving Vehicles". Jianhao Liu, Chen Yan and Wenyuan Xu. DEF CON 24. 2016](https://media.defcon.org/DEF%20CON%2024/DEF%20CON%2024%20presentations/DEF%20CON%2024%20-%20Liu-Yan-Xu-Can-You-Trust-Autonomous-Vehicles-WP.pdf)
* ["Analyzing and Enhancing the Security of Ultrasonic Sensors for Autonomous Vehicles". Wenyuan Xu, Chen Yan, Weibin Jia, Xiaoyu Ji and Jianhao Liu. IEEE Internet of Things Journal. 2018](https://doi.org/10.1109/JIOT.2018.2867917)
* ["SoundFence: Securing Ultrasonic Sensors in Vehicles Using Physical-Layer Defense". Jianzhi Lou, Qiben Yan, Qing Hui and Huacheng Zeng. IEEE SECON. 2021](https://par.nsf.gov/biblio/10290264)
* ["Investigation PE24033. Actually Smart Summon sessions resulting in low-speed impacts. Closing resume". NHTSA Office of Defects Investigation. 2026](https://static.nhtsa.gov/odi/inv/2024/INCLA-PE24033-87838.pdf)
* "UN Regulation No. 79. Uniform provisions concerning the approval of vehicles with regard to steering equipment". UNECE.
