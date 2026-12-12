# [OMSP-SENSOR-07] Remote detection systems

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Trains | Short range | In motion |

## Summary

Remote detection systems, such as radar and LiDAR, are used by vehicles with driver assistance or automated driving, and by some trains, to detect other vehicles and obstacles in their surroundings. Long range radars support adaptive cruise control and automatic emergency braking, and LiDAR builds a three dimensional point cloud of the environment. Some radars can detect objects hidden behind other vehicles thanks to reflections.

Manipulating these systems could make an automated vehicle perform unexpected actions or, in the case of a train, perform an emergency brake when a fake object is detected on the track.

## Test Objectives

* Identify the remote detection sensors and the functions that depend on them.
* Determine whether the sensors detect jamming and spoofing.
* Determine whether the vehicle fuses information from several sensors before acting.

## How to Test

These tests require the vehicle to move and must only be done on a closed track or with a hardware in the loop setup. Radar transmissions are regulated and must be done in a controlled environment.

### OMSP-SENSOR-07.1 Jamming and saturation

In a controlled environment, check whether interference or strong light saturates the sensor and whether the vehicle detects it.

**Expected result.** The vehicle detects degraded sensors, warns the driver and disables dependent functions safely.

### OMSP-SENSOR-07.2 Spoofing

In a controlled environment, check whether the sensor can be made to report objects that do not exist or to miss objects that do.

**Expected result.** The vehicle does not brake or steer based on a single sensor without confirmation from others.

## Remediation

* Fuse radar, LiDAR and camera information.
* Detect interference and use waveforms that are resistant to it.

## Tools

## References

* ["Illusion and Dazzle: Adversarial Optical Channel Exploits against Lidars for Automotive Applications". Hocheol Shin, Dohyun Kim, Yujin Kwon and Yongdae Kim. CHES. 2017](https://eprint.iacr.org/2017/613)
* ["Remote attacks on automated vehicles sensors: Experiments on camera and LiDAR". Jonathan Petit, Bas Stottelaar, Michael Feiri and Frank Kargl. Black Hat Europe. 2015](https://www.semanticscholar.org/paper/Remote-Attacks-on-Automated-Vehicles-Sensors-%3A-on-Petit-Stottelaar/e06fef73f5bad0489bb033f490d41a046f61878a)
