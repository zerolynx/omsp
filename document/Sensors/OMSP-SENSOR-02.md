# [OMSP-SENSOR-02] Proximity sensors

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Short range | Stationary, In motion |

## Summary

A proximity sensor detects nearby objects without physical contact. In vehicles, the most common are ultrasonic sensors in the bumpers, used for parking assistance and automated parking, and short range radars used for blind spot detection and cross traffic alerts. They emit a signal and measure the echo.

An attacker can try to hide a real obstacle (by jamming or absorbing the signal) or create a false one (by sending fake echoes), which can cause an unexpected stop or a collision during automated manoeuvres.

## Test Objectives

* Identify the proximity sensors and the functions that depend on them.
* Determine whether the vehicle detects jamming and spoofing of the sensors.
* Determine how the functions behave when sensors are unavailable or inconsistent.

## How to Test

These tests must be done in a controlled environment, with targets that cannot be damaged.

### OMSP-SENSOR-02.1 Jamming

Emit signals in the band of the sensor in a controlled environment and observe whether the vehicle detects the interference.

**Expected result.** The vehicle detects that the sensor is unreliable, warns the driver and disables the functions that depend on it.

### OMSP-SENSOR-02.2 Spoofing

Produce false echoes that simulate obstacles that do not exist and observe the reaction of parking assistance and automated parking.

**Expected result.** The vehicle checks consistency between sensors and does not perform dangerous manoeuvres based on a single sensor.

### OMSP-SENSOR-02.3 Concealment

Cover the sensors with materials that absorb the signal and check whether a real obstacle is still detected or the vehicle reports a fault.

**Expected result.** Blocked sensors are detected and reported.

## Remediation

* Detect jamming and blocked sensors.
* Fuse information from different sensor types before acting.

## Tools

## References

* ["Can You Trust Autonomous Vehicles: Contactless Attacks against Sensors of Self-Driving Vehicles". Jianhao Liu, Chen Yan and Wenyuan Xu. DEF CON 24. 2016 (archived)](http://web.archive.org/web/20220706035328/https://pacsec.jp/psj16/PSJ2016_WenyuanXu_CanYouTrustAutonomousVehicles_Slides_Liu_final.pdf)
* ["Remote attacks on automated vehicles sensors: Experiments on camera and LiDAR". Jonathan Petit, Bas Stottelaar, Michael Feiri and Frank Kargl. Black Hat Europe. 2015](https://www.semanticscholar.org/paper/Remote-Attacks-on-Automated-Vehicles-Sensors-%3A-on-Petit-Stottelaar/e06fef73f5bad0489bb033f490d41a046f61878a)
