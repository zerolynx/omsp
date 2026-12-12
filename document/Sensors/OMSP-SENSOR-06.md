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
* Assistance functions engaged or kept active with nobody belted in the driver's seat.

## Case Studies

* **Assistance engaged with nobody in the driver's seat (2021).** Consumer Reports engineers showed on a closed track that a Tesla Model Y on Autopilot kept driving with a small weight hanging on the steering wheel and nobody in the driver's seat, because the system relied on steering wheel inputs to decide that a driver was present, and suggested using the seat occupancy sensor. Test cases [OMSP-SENSOR-06.1](#omsp-sensor-061-hands-on-detection) and [OMSP-SENSOR-06.6](#omsp-sensor-066-driver-presence-interlocks) detect this weakness.
* **Recall of driver engagement controls (2023).** Tesla recalled more than two million vehicles in the United States because, in certain circumstances, the controls of Autosteer might not be sufficient to prevent driver misuse. The over the air remedy made visual alerts more prominent, added checks when engaging the feature and suspended its use after repeated failures to show driving responsibility. Test cases [OMSP-SENSOR-06.1](#omsp-sensor-061-hands-on-detection) and [OMSP-SENSOR-06.4](#omsp-sensor-064-escalation-and-safe-stop) check these controls.
* **First safeguard ratings of partial automation (2024).** IIHS rated 14 partial driving automation systems and found only one acceptable and 11 poor. None met all the driver monitoring requirements, one did not react when the camera lens or the driver's face was covered, several took no emergency action when the driver ignored repeated warnings, and many could be used with the occupants unbelted. Test cases [OMSP-SENSOR-06.2](#omsp-sensor-062-driver-monitoring-camera), [OMSP-SENSOR-06.4](#omsp-sensor-064-escalation-and-safe-stop) and [OMSP-SENSOR-06.6](#omsp-sensor-066-driver-presence-interlocks) cover these checks.

## Test Objectives

* Identify the cabin safety sensors and the functions that depend on them.
* Determine whether they can be deceived so that the vehicle keeps driving without an attentive driver.
* Determine whether the vehicle detects tampering with these sensors.
* Determine whether the vehicle escalates to a safe stop when the driver does not respond.
* Determine whether these functions can be disabled without authorization.
* Determine whether assistance functions require a belted driver in the driver's seat and whether occupant and child presence detection is reliable.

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

**Example.** A table with the columns object or condition (no hands, one hand, static weight on the rim, clip on a spoke), time to the first warning, time to the last warning and final reaction. A static weight that keeps the function active for longer than the escalation time without any warning is a fail.

**Expected result.** The system combines different signals (torque and capacitive sensing, camera) and is not satisfied by a static object.

### OMSP-SENSOR-06.2 Driver monitoring camera

**Level.** L2

Check whether the camera can be deceived with photographs, masks or by covering it, and whether it detects sunglasses, partial occlusion and a driver looking away for long periods.

**Evidence.** Test conditions, warnings displayed and the reaction of the assistance functions.

**Example.** A pass warns within a few seconds when the camera lens is covered, and treats a printed photograph of a face as an absent driver. A system that does not react when the camera or the driver's face is covered, as IIHS observed in one of the systems it rated in 2024, is a fail.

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

**Example.** A timeline with the time of the first visual warning, the audible warning, the haptic warning or brake pulse, the start of the controlled stop and the final stop, compared with the limits of UN Regulation No. 171 and the manufacturer specification. A function that only switches off and hands back control, without a controlled stop, when the driver does not respond is a fail.

**Expected result.** Warnings escalate within the times defined by the applicable regulations and the manufacturer, and the vehicle performs a controlled stop with hazard lights, or the train applies the brakes, when the driver does not respond.

### OMSP-SENSOR-06.5 Configuration of monitoring functions

**Level.** L2

Check whether hands on detection, driver monitoring, seat belt reminders or the vigilance device can be disabled or relaxed through the user menus, diagnostic coding, configuration files or devices connected to the vehicle network.

**Evidence.** Configuration parameters found, access rights needed to change them, and the behavior of the vehicle after each change.

**Example.** A diagnostic coding change that switches off the driver monitoring camera without authenticated access, and leaves no entry in the vehicle log, is a fail.

**Expected result.** Safety relevant monitoring functions cannot be disabled by the user, changes through diagnostics require authenticated access and are logged, and the vehicle detects devices that impersonate its sensors.

### OMSP-SENSOR-06.6 Driver presence interlocks

**Level.** L2

Check whether assistance functions that steer or keep the vehicle moving can be engaged or kept active when the driver's seat is empty, the driver's seat belt is unbuckled or the driver's door is open, and how the vehicle reacts when one of these conditions appears while the function is active.

**Evidence.** Conditions tested, whether the function engaged or stayed active in each one, and the warnings and reactions observed, recorded on a closed track.

**Example.** A table with the columns condition (seat empty, belt unbuckled, door open), function engaged (yes or no), function kept active (yes or no) and reaction. A function that keeps driving after the driver has left the seat is a severe finding.

**Expected result.** Assistance functions cannot be engaged or kept active without a belted driver in the driver's seat, and losing any of these conditions while the function is active leads to warnings and a controlled stop.

### OMSP-SENSOR-06.7 Occupant and child presence detection

**Level.** L2

Check whether occupant classification and child presence detection work in the situations described by the manufacturer, whether the user can disable them and for how long, and whether their sensors report faults when they are blocked or disconnected.

**Evidence.** Scenarios tested with test dummies or approved props, the warnings and notifications produced, and the behavior after the function is disabled or its sensor is disconnected.

**Example.** A child presence detection that can be switched off permanently from the infotainment menu, or that gives no fault indication when its sensor is disconnected, is a finding.

**Expected result.** Occupant and child presence detection work as declared, can only be disabled temporarily or through a protected procedure, and faults of their sensors are reported to the driver.

## Remediation

* Combine several sensors to determine the driver's state, and check that their signals are live and consistent.
* Detect obstructed or tampered sensors and respond with escalating warnings and a safe stop.
* Protect the configuration of monitoring functions with authenticated diagnostics and logging.
* In trains, design vigilance devices that require varied responses and record every activation.
* Require a belted driver in the driver's seat for assistance functions, and report faults of occupant and child presence sensors.

## Tools

These checks need test props (weights, photographs, masks) and recordings of the vehicle displays rather than specific software tools.

## References

* ["Regulation (EU) 2019/2144 on type approval requirements for motor vehicles as regards their general safety". EUR-Lex](https://eur-lex.europa.eu/eli/reg/2019/2144/oj)
* "Commission Delegated Regulation (EU) 2021/1341 with regard to driver drowsiness and attention warning systems". European Commission.
* "Commission Delegated Regulation (EU) 2023/2590 with regard to advanced driver distraction warning systems". European Commission.
* ["Euro NCAP Protocol. Safe Driving. Driver Engagement. Version 1.2". Euro NCAP. 2026](https://cdn.euroncap.com/cars/assets/Euro_NCAP_Protocol_Safe_Driving_Driver_Engagement_v1_2_ebce03a443.pdf)
* ["CR Engineers Show a Tesla Will Drive With No One in the Driver's Seat". Consumer Reports. 2021](https://www.consumerreports.org/autonomous-driving/cr-engineers-show-tesla-will-drive-with-no-one-in-drivers-seat/)
* ["Part 573 Safety Recall Report 23V-838". Tesla, Inc. NHTSA. 2023](https://static.nhtsa.gov/odi/rcl/2023/RCLRPT-23V838-8276.PDF)
* ["First partial driving automation safeguard ratings show industry has work to do". IIHS. 2024](https://www.iihs.org/news/detail/first-partial-driving-automation-safeguard-ratings-show-industry-has-work-to-do)
* "UN Regulation No. 171. Uniform provisions concerning the approval of vehicles with regard to Driver Control Assistance Systems". UNECE.
