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

## Test Objectives

* Identify the proximity sensors and the functions that depend on them.
* Determine whether the vehicle detects jamming and spoofing of the sensors.
* Determine how the functions behave when sensors are unavailable or inconsistent.
* Determine whether remote control parking stays under the control of the driver.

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

**Expected result.** The vehicle checks the coding of its echoes and the consistency between sensors, and does not perform dangerous manoeuvres based on a single sensor.

### OMSP-SENSOR-02.3 Concealment

**Level.** L1

Cover the sensors with materials that absorb the signal, or with dirt, ice or stickers, and check whether a real obstacle is still detected or the vehicle reports a fault.

**Evidence.** Materials used, detection results and warnings displayed.

**Expected result.** Blocked sensors are detected and reported, and the functions that depend on them are disabled.

### OMSP-SENSOR-02.4 Remote parking supervision

**Level.** L2

If the vehicle supports remote control parking from a phone or a key, check that the manoeuvre needs continuous action from the driver, that it stops when the action ends, when the radio link is lost or degraded, or when the driver moves beyond the allowed distance, and that it stops when the proximity sensors are degraded.

**Evidence.** Reaction time and stopping distance in each situation.

**Expected result.** The manoeuvre stops promptly in every case, and it cannot be started or continued from a device that is not paired with the vehicle.

## Remediation

* Code ultrasonic pulses and verify echoes at the physical layer.
* Detect jamming and blocked sensors and report them to the driver.
* Fuse information from different sensor types before acting, and fall back to a safe state when sensors disagree.
* Require continuous driver action and a supervised radio link for remote control parking.

## Tools

These checks need laboratory equipment (ultrasonic microphone, signal generator, oscilloscope and radar target simulator) rather than specific software tools.

## References

* ["Can You Trust Autonomous Vehicles: Contactless Attacks against Sensors of Self-Driving Vehicles". Jianhao Liu, Chen Yan and Wenyuan Xu. DEF CON 24. 2016](https://media.defcon.org/DEF%20CON%2024/DEF%20CON%2024%20presentations/DEF%20CON%2024%20-%20Liu-Yan-Xu-Can-You-Trust-Autonomous-Vehicles-WP.pdf)
* "Analyzing and Enhancing the Security of Ultrasonic Sensors for Autonomous Vehicles". Wenyuan Xu and others. IEEE Internet of Things Journal. 2018.
* ["SoundFence: Securing Ultrasonic Sensors in Vehicles Using Physical-Layer Defense". Jianzhi Lou, Qiben Yan, Qing Hui and Huacheng Zeng. IEEE SECON. 2021](https://par.nsf.gov/biblio/10290264)
* "UN Regulation No. 79. Uniform provisions concerning the approval of vehicles with regard to steering equipment". UNECE.
