# [OMSP-INFO-02] Driving information

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical, Short range | In motion |

## Summary

While driving, the vehicle's screens show the driver information about the trip and about the vehicle itself, such as the current speed, the speed limit (read from traffic signs or from map data), warnings of an imminent collision or a flat tire, and in trains, the information provided by the signalling system. The driver takes decisions based on this information, so if it can be manipulated the driver can be deceived.

![OMSP](/images/drivinginfo.jpg)

Driver's display of a Spanish high speed train (AVE Series 103). Image from a YouTube video.

## Test Objectives

* Identify the sources of the information shown to the driver.
* Determine whether manipulating a source (sensor, map data, network message) changes the information shown.
* Determine whether the system detects inconsistent information and warns the driver.

## How to Test

These tests require the vehicle to be in motion and must only be performed in a controlled environment, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

### OMSP-INFO-02.1 Information sources

For each item shown to the driver, identify its source (which sensor, which ECU, which external service) and the path it follows to the display.

**Expected result.** Safety relevant information comes from authenticated sources and is not routed through units exposed to external networks.

### OMSP-INFO-02.2 Manipulation of external inputs

Manipulate the inputs that the vehicle perceives from its environment, such as traffic signs read by the cameras ([OMSP-SENSOR-03](../Sensors/OMSP-SENSOR-03.md)) or tire pressure data ([OMSP-SENSOR-01](../Sensors/OMSP-SENSOR-01.md)), and observe the information shown.

**Expected result.** The vehicle cross checks inputs (for example, sign recognition against map data) and warns the driver when they are inconsistent.

### OMSP-INFO-02.3 Manipulation of internal messages

In a bench setup, check whether messages on the internal network that carry the information shown to the driver can be spoofed.

**Expected result.** Messages with safety relevant information are authenticated (for example, with AUTOSAR SecOC) and spoofed messages are rejected.

## Remediation

* Cross check information from different sources.
* Authenticate messages that carry safety relevant information.
* Show the driver when information is unavailable or inconsistent instead of showing wrong values.

## Tools

## References

* ["Phantom of the ADAS". Ben Nassi and others. ACM CCS. 2020](https://www.nassiben.com/phantoms)
