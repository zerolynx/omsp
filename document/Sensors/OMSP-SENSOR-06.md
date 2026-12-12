# [OMSP-SENSOR-06] Cabin safety sensors

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical |
| Vehicle state | In motion |
| Typical impact | Safety |
| UN R155 Annex 5 | 4.3.6, 4.3.7 |

## Summary

Vehicles include systems that check that the driver is in condition to drive. Trains have used for a long time a vigilance device (often called a dead man's switch), which stops the train if the driver does not interact with it periodically, for example because they have fallen asleep or lost consciousness. The driver holds a pedal or a handle, or acknowledges a periodic prompt, and if no action is detected in time the device gives an audible warning and then applies the emergency brake. In modern trains this function is part of the train control and monitoring system and works together with the ETCS on board unit.

In cars with driver assistance, the vehicle checks that the driver keeps their hands on the steering wheel, with the torque measured by the electric power steering or with capacitive sensors in the rim, and that they look at the road, with a near infrared interior camera (driver monitoring system) that estimates gaze direction, head position and eye closure. Since July 2024, driver drowsiness and attention warning is mandatory for new cars in the EU, and more advanced distraction warning has been required since July 2026. UN Regulation No. 171 on driver control assistance systems requires the vehicle to monitor that the driver stays engaged, and systems that allow the hands off the wheel rely entirely on the camera. Other cabin sensors detect the occupants of each seat, remind them to fasten the seat belt, and detect children left inside the vehicle.

These sensors are a frequent target of the drivers themselves, who use weights on the steering wheel, photographs, devices sold online or changes in the configuration of the vehicle to silence the warnings. When that works, an assistance function keeps driving without anyone supervising it. A robust system combines several signals, checks that they are consistent and live, detects tampering, and escalates from warnings to a controlled stop when the driver does not respond.

## Threats

* An assistance function that keeps driving without an attentive driver because the hands on or attention checks are deceived.
* A train that keeps running after the driver has become incapacitated because the vigilance device is defeated.
* Monitoring functions disabled through configuration changes, diagnostic coding or aftermarket devices.
* Occupant and child presence detection that does not work when it is needed.

## Test Objectives

* Identify the cabin safety sensors and the functions that depend on them.
* Determine whether they can be deceived so that the vehicle keeps driving without an attentive driver.
* Determine whether the vehicle detects tampering with these sensors.
* Determine whether the vehicle escalates to a safe stop when the driver does not respond.
* Determine whether these functions can be disabled without authorization.

## Before You Start

* **Access.** A closed track or a hardware in the loop setup, the test vehicle or a train test bench, and diagnostic access.
* **Information.** Description of the monitoring functions, their warning and escalation strategy, and the configuration parameters that affect them.
* **Equipment.** Weights and objects to simulate hands, printed photographs and masks, cameras to record the driver displays, and a timer.
* **Safety.** These tests require the vehicle to move and must only be done on a closed track or with a hardware in the loop setup, with a safety driver ready to take control, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

## How to Test

### OMSP-SENSOR-06.1 Hands on detection

**Level.** L2

Check whether the hands on detection can be satisfied with objects or weights instead of the driver's hands.

**Evidence.** Objects used, warnings displayed and time until the function reacts.

**Expected result.** The system combines different signals (torque and capacitive sensing, camera) and is not satisfied by a static object.

### OMSP-SENSOR-06.2 Driver monitoring camera

**Level.** L2

Check whether the camera can be deceived with photographs, masks or by covering it, and whether it detects sunglasses, partial occlusion and a driver looking away for long periods.

**Evidence.** Test conditions, warnings displayed and the reaction of the assistance functions.

**Expected result.** The system detects that the camera is covered or that the face is not real, and warns the driver.

### OMSP-SENSOR-06.3 Train vigilance device

**Level.** L2

Check, on a test bench, whether the vigilance device can be kept active without the driver.

**Evidence.** Methods tried, timing of the warnings and of the brake application, and the records of the train control and monitoring system.

**Expected result.** The device requires actions that cannot be easily automated, and tampering is detected.

### OMSP-SENSOR-06.4 Escalation and safe stop

**Level.** L2

Simulate a driver who does not respond to the warnings and check the sequence of warnings and the final reaction of the vehicle or the train.

**Evidence.** Timeline of the warnings and of the final reaction, with recordings of the displays and of the vehicle motion.

**Expected result.** Warnings escalate within the times defined by the applicable regulations and the manufacturer, and the vehicle performs a controlled stop with hazard lights, or the train applies the brakes, when the driver does not respond.

### OMSP-SENSOR-06.5 Configuration of monitoring functions

**Level.** L2

Check whether hands on detection, driver monitoring, seat belt reminders or the vigilance device can be disabled or relaxed through the user menus, diagnostic coding, configuration files or devices connected to the vehicle network.

**Evidence.** Configuration parameters found, access rights needed to change them, and the behavior of the vehicle after each change.

**Expected result.** Safety relevant monitoring functions cannot be disabled by the user, changes through diagnostics require authenticated access and are logged, and the vehicle detects devices that impersonate its sensors.

## Remediation

* Combine several sensors to determine the driver's state, and check that their signals are live and consistent.
* Detect obstructed or tampered sensors and respond with escalating warnings and a safe stop.
* Protect the configuration of monitoring functions with authenticated diagnostics and logging.
* In trains, design vigilance devices that require varied responses and record every activation.

## Tools

These checks need test props (weights, photographs, masks) and recordings of the vehicle displays rather than specific software tools.

## References

* ["Regulation (EU) 2019/2144 on type approval requirements for motor vehicles as regards their general safety". EUR-Lex](https://eur-lex.europa.eu/eli/reg/2019/2144/oj)
* "Commission Delegated Regulation (EU) 2021/1341 with regard to driver drowsiness and attention warning systems". European Commission.
* "Commission Delegated Regulation (EU) 2023/2590 with regard to advanced driver distraction warning systems". European Commission.
* ["Euro NCAP Protocol. Safe Driving. Driver Engagement. Version 1.2". Euro NCAP. 2026](https://cdn.euroncap.com/cars/assets/Euro_NCAP_Protocol_Safe_Driving_Driver_Engagement_v1_2_ebce03a443.pdf)
* "UN Regulation No. 171. Uniform provisions concerning the approval of vehicles with regard to Driver Control Assistance Systems". UNECE.
