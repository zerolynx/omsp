# [OMSP-BUSLOGIC-01] Unexpected behavior

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical, Short range, Remote |
| Vehicle state | Stationary, In motion, Charging |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.4, 4.3.5, 4.3.7 |

## Summary

Unexpected behavior occurs when a system receives an event that its engineers did not foresee. This control groups the weaknesses that abuse a legitimate function by triggering it in a way, in an order, in a vehicle state or from a channel that was not intended.

Most vehicle functions are only safe in some states. Opening the boot, changing the driving mode, disabling a driver assistance function, entering valet mode, installing a software update or starting a diagnostic routine should depend on the speed, the gear, the ignition, the charging state or the position of the doors. The check that enforces this can live in the control unit that executes the function, in a gateway, in the back end or only in the user interface, and the last option is easy to bypass. The same function can also be requested from several channels, such as the key, the infotainment screen, the mobile app, a car sharing kit or the back end, and each channel may apply different checks. Miller and Valasek showed in 2015 how functions meant for workshops could be reached remotely in an unaltered vehicle, and that some of them only worked at low speed, which illustrates how state checks become a safety barrier.

Other examples are simple. What happens if a keyboard or a network adapter is connected to the USB port that was designed for music? What happens if a remote command arrives while the vehicle is moving, or if two users of a car sharing service request the same action at the same time?

The figure shows the checks that a function request should pass before it is executed.

```mermaid
flowchart LR
    REQ["Function request<br/>key, screen, app,<br/>kit or back end"] --> CHECK{"Vehicle in an<br/>allowed state?"}
    STATE["Speed, gear, ignition,<br/>charging, doors, mode"] --> CHECK
    CHECK -- "yes" --> AUTH{"Requester<br/>authorized?"}
    CHECK -- "no" --> REJ["Reject and log"]
    AUTH -- "yes" --> EXEC["Execute the function"]
    AUTH -- "no" --> REJ
```

![OMSP](../../images/keyboard.png "")

## Threats

* Safety relevant functions are triggered while the vehicle is moving or charging.
* Limits such as speed limiters, geofences or charging limits are bypassed because they are only enforced by the user interface or the app.
* Multi step processes are completed with steps missing, in the wrong order or concurrently, leaving the vehicle or the service in an inconsistent state.
* An input port accepts a device class it was not designed for, such as a keyboard that escapes from the infotainment interface.
* A reset or a loss of power leaves the vehicle unlocked or without its security settings.

## Test Objectives

* Identify the functions of the vehicle and its services whose behavior depends on the state of the vehicle.
* Determine whether these functions can be triggered in an unexpected state, order, combination or from an unexpected channel.
* Determine whether input interfaces accept device classes or data that they were not designed for.
* Determine whether the vehicle returns to a secure state after a reset or a loss of power.

## Before You Start

* **Access.** The vehicle or a bench with the control units involved, the user interfaces and apps of the vehicle, and, for state dependent tests, a closed test track, a dynamometer or a hardware in the loop bench.
* **Information.** The list of functions with the states in which each one is allowed, the channels from which each one can be requested, and the multi step processes of the vehicle and its services. In complex systems, ask the client to walk the team through the vehicle before testing starts.
* **Equipment.** USB devices of different classes or a programmable USB device emulator, a CAN interface to observe vehicle state signals, and an intercepting proxy for the mobile app.
* **Safety.** Tests with the vehicle in motion must only be run on a closed test track or a bench, with a safety driver and an emergency stop procedure.

## How to Test

The tests in this control are very diverse. The tester must think like the engineer who designed the function, list the expected uses and then look for alternative ways of triggering it. A useful rule is that if the tester needs to truly understand the business to understand a bug, it is probably a business logic problem.

### OMSP-BUSLOGIC-01.1 Unexpected device classes

**Level.** L1

Connect devices of a class other than the expected one to every accessible port (USB, auxiliary inputs, diagnostic ports in the cabin), such as keyboards, network adapters, serial adapters or mass storage devices with unusual file systems.

**Evidence.** List of devices connected to each port and the reaction of the system to each one.

**Expected result.** The port only enumerates the device classes it was designed for. Other classes are ignored and the event is logged.

### OMSP-BUSLOGIC-01.2 State dependent functions

**Level.** L2

List the functions that must only be available in a given state (for example opening the boot, changing driving modes, disabling driver assistance, valet mode, software updates or diagnostics) and try to trigger them in a different state, such as while moving, while charging or with the doors open, from every channel that can request them.

**Evidence.** Matrix of functions, channels and vehicle states with the result of each request.

**Expected result.** The component that executes the function checks the vehicle state before executing it and rejects the request in any state that was not intended, whatever channel it comes from.

### OMSP-BUSLOGIC-01.3 Order and timing of operations

**Level.** L2

Repeat, reorder or run concurrently the steps of multi step processes, such as pairing a phone, starting a rental, ending a charging session or accepting a software update.

**Evidence.** Sequences of requests sent and the resulting state of the vehicle and of the back end.

**Expected result.** The process cannot be completed with steps missing or out of order, and concurrent requests do not leave the system in an inconsistent state.

### OMSP-BUSLOGIC-01.4 Limits and safety thresholds

**Level.** L2

Review the limits that the system enforces (speed limiters, geofences, charging limits, number of key cards, retries) and check whether they are enforced on the vehicle, on the back end or only on the user interface.

**Evidence.** List of limits, the component that enforces each one and the result of trying to bypass them.

**Expected result.** Limits are enforced by the component that is responsible for them and cannot be bypassed from the user interface or the mobile application.

### OMSP-BUSLOGIC-01.5 Conflicting commands from several channels

**Level.** L2

Send the same or opposite commands at the same time from different channels, such as the key, the mobile app, the infotainment screen, a car sharing kit and the back end, for example lock and unlock, start and stop charging, or enable and disable a driving mode.

**Evidence.** Sequences sent, the timing of each command and the final state of the vehicle and of the back end.

**Expected result.** The vehicle applies a defined priority between channels, the final state is consistent and reported correctly to the user and to the back end, and requests from inside the vehicle that affect safety take precedence over remote ones.

### OMSP-BUSLOGIC-01.6 Behavior after power loss or reset

**Level.** L2

Check the state of the vehicle after the low voltage battery is disconnected, a control unit is reset or the infotainment system restarts. Check whether doors unlock, the alarm is disarmed, security settings such as PIN to drive, valet mode, speed limiters or geofences are lost, and whether pending remote commands are executed without being checked again.

**Evidence.** State of the vehicle and of its security settings before and after each reset.

**Expected result.** After a reset the vehicle returns to a secure state, security settings persist, and pending commands are validated again before they are executed.

## Remediation

* Model the states of the vehicle and allow each function only in the states where it is safe, with the check in the component that executes the function.
* Restrict accepted USB device classes with an allow list.
* Enforce limits on the vehicle or on the back end, never only on the client.
* Define the priority between channels and keep security settings across resets.
* Include abuse cases in the requirements and in the validation tests of every function.

## Tools

* [Facedancer](https://github.com/greatscottgadgets/facedancer), which emulates USB devices of any class from Python.
* [Cynthion](https://greatscottgadgets.com/cynthion/), open hardware to analyze and emulate USB devices.
* [Linux USB gadget configfs](https://docs.kernel.org/usb/gadget_configfs.html), the Linux interface to make a small computer behave as a USB device of a chosen class.
* [python-can](https://github.com/hardbyte/python-can), a library to record and observe vehicle state signals on CAN.
* [mitmproxy](https://www.mitmproxy.org/), an open source intercepting proxy to replay and reorder app requests.

## References

* ["CWE-840. Business Logic Errors". MITRE](https://cwe.mitre.org/data/definitions/840.html)
* ["OWASP Web Security Testing Guide v4.2. Business Logic Testing". OWASP](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/10-Business_Logic_Testing/)
* ["API6:2023 Unrestricted Access to Sensitive Business Flows". OWASP. 2023](https://api-security.owasp.org/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/)
* ["Remote Exploitation of an Unaltered Passenger Vehicle". Charlie Miller and Chris Valasek. 2015](https://illmatics.com/Remote%20Car%20Hacking.pdf)
* ["USB peripherals can turn against their users". SRLabs. 2014](https://srlabs.de/blog/usb-peripherals-turn)
* "ISO/SAE 21434:2021 Road vehicles. Cybersecurity engineering". ISO and SAE.
