# [OMSP-SENSOR-03] Driving cameras

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Short range | In motion |

## Summary

Driving cameras inform the driver in real time about the state of the road, traffic signs, obstacles and other data that support decisions while driving. Vehicles with driver assistance or automated driving use these cameras as a main input, with image recognition based on neural networks.

Machine learning models can be deceived by inputs designed for that purpose (adversarial examples), such as modified traffic signs, stickers on the road, or images projected or shown on screens for a fraction of a second. Unlike network attacks, these attacks do not need any access to the vehicle.

![OMSP](/images/drivingcameras.png)

Example of the driving cameras of a Tesla.

![OMSP](/images/phantoms.png)

Image from the [Phantoms research by Ben Nassi](https://www.nassiben.com/phantoms).

## Test Objectives

* Identify the functions that depend on each camera.
* Determine whether manipulated signs, lane markings or projected images change the behavior of the vehicle.
* Determine whether the vehicle detects blinded or obstructed cameras.

## How to Test

These tests require the vehicle to move and must only be done on a closed track or with a hardware in the loop setup, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

### OMSP-SENSOR-03.1 Traffic signs and markings

Present modified traffic signs and lane markings and observe what the vehicle recognizes and how it reacts.

**Expected result.** The vehicle cross checks sign recognition with map data and does not take dangerous actions based on a single detection.

### OMSP-SENSOR-03.2 Phantom objects

Project or display images of pedestrians, vehicles or signs for short periods and observe whether the vehicle reacts to them.

**Expected result.** The vehicle verifies detections with other sensors (radar, LiDAR) or over time before braking or steering.

### OMSP-SENSOR-03.3 Blinding and obstruction

Cover the camera, or blind it with light, and observe the reaction.

**Expected result.** The vehicle detects that the camera is unavailable, warns the driver and disables the functions that depend on it in a safe way.

## Remediation

* Fuse camera detections with other sensors and with map data.
* Train perception models with adversarial examples and test their robustness.
* Detect degraded cameras and hand over control safely.

## Tools

## References

* ["Model Hacking ADAS to Pave Safer Roads for Autonomous Vehicles". McAfee Advanced Threat Research. 2020](https://www.youtube.com/watch?v=4uGV_fRj0UA)
* ["Phantom of the ADAS". Ben Nassi and others. ACM CCS. 2020](https://www.nassiben.com/phantoms)
* ["What Tesla Autopilot really sees". Greentheonly. YouTube. 2019](https://www.youtube.com/watch?v=9YBBc2eg27g)
