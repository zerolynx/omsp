# [OMSP-SENSOR-06] Cabin safety sensors

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical | In motion |

## Summary

Vehicles include systems that check that the driver is in condition to drive. Trains have used for a long time a vigilance device (often called a dead man's switch), which stops the train if the driver does not interact with it periodically, for example because they have fallen asleep or lost consciousness.

In cars with driver assistance, the vehicle checks that the driver keeps their hands on the steering wheel, with torque or capacitive sensors, and that they look at the road, with an interior camera (driver monitoring system). Since July 2024, driver drowsiness and attention warning is mandatory for new cars in the EU, and more advanced distraction warning has been required since July 2026. Other cabin sensors detect occupants and children left inside the vehicle.

## Test Objectives

* Identify the cabin safety sensors and the functions that depend on them.
* Determine whether they can be deceived so that the vehicle keeps driving without an attentive driver.
* Determine whether the vehicle detects tampering with these sensors.

## How to Test

These tests require the vehicle to move and must only be done on a closed track or with a hardware in the loop setup, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

### OMSP-SENSOR-06.1 Hands on detection

Check whether the hands on detection can be satisfied with objects or weights instead of the driver's hands.

**Expected result.** The system combines different signals (torque and capacitive sensing, camera) and is not satisfied by a static object.

### OMSP-SENSOR-06.2 Driver monitoring camera

Check whether the camera can be deceived with photographs, masks or by covering it.

**Expected result.** The system detects that the camera is covered or that the face is not real, and warns the driver.

### OMSP-SENSOR-06.3 Train vigilance device

Check, on a test bench, whether the vigilance device can be kept active without the driver.

**Expected result.** The device requires actions that cannot be easily automated, and tampering is detected.

## Remediation

* Combine several sensors to determine the driver's state.
* Detect obstructed or tampered sensors and respond with escalating warnings and a safe stop.

## Tools

## References

* ["Regulation (EU) 2019/2144 on type approval requirements for motor vehicles as regards their general safety". EUR-Lex](https://eur-lex.europa.eu/eli/reg/2019/2144/oj)
