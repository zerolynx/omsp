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

![USB keyboard connected to a car](../../images/keyboard.jpg)

A USB keyboard connected to the port of a car that was designed for music, during an assessment.

## Threats

* Safety relevant functions are triggered while the vehicle is moving or charging.
* Limits such as speed limiters, geofences or charging limits are bypassed because they are only enforced by the user interface or the app.
* Multi step processes are completed with steps missing, in the wrong order or concurrently, leaving the vehicle or the service in an inconsistent state.
* An input port accepts a device class it was not designed for, such as a keyboard that escapes from the infotainment interface.
* A reset or a loss of power leaves the vehicle unlocked or without its security settings.
* A window opened for convenience, such as the time to drive away after unlocking, also authorizes sensitive actions such as adding a new key.
* Hidden engineering or factory modes are reachable by users in production vehicles.

## Case Studies

* **Key enrollment during the drive away window (2022).** Martin Herfurt showed that the 130 second period in which a vehicle could be driven after being unlocked with its NFC card also allowed a new key to be enrolled without authentication and without any indication on the display. Test cases [OMSP-BUSLOGIC-01.3](#omsp-buslogic-013-order-and-timing-of-operations) and [OMSP-BUSLOGIC-01.8](#omsp-buslogic-018-key-and-user-enrollment) target this weakness.
* **Infotainment unit trusting a USB device (2024).** The Zero Day Initiative disclosed vulnerabilities in an infotainment unit where the serial number reported by a spoofed Apple device connected to the USB port was used in a database query that ran with root privileges, together with other flaws in the handling of update files from USB storage. At the time of publication the vendor had not patched them. Test case [OMSP-BUSLOGIC-01.1](#omsp-buslogic-011-unexpected-device-classes) checks how ports handle devices and data they were not designed for.
* **Anti theft state of a head unit (2025).** While building a test bench for an infotainment head unit, Kaspersky found that some CAN messages forced the head unit to repeat its anti theft check, leaving it accessible for a few seconds each time, so that sending them in a loop kept the unit usable for a long time without the authentication it normally expects from the vehicle. Test case [OMSP-BUSLOGIC-01.6](#omsp-buslogic-016-behavior-after-power-loss-or-reset) checks that state transitions and restarts always return to a secure state.
* **Concurrency in a charging stack (2026).** Lee and Lee found 11 concurrency vulnerabilities in an open source charging framework, caused by inconsistent locking, non atomic state transitions and missing validation of asynchronous events, which could let charging continue after a remote stop command or bypass the withdrawal of an authorization. Test cases [OMSP-BUSLOGIC-01.3](#omsp-buslogic-013-order-and-timing-of-operations) and [OMSP-BUSLOGIC-01.5](#omsp-buslogic-015-conflicting-commands-from-several-channels) detect this class of flaw.

## Test Objectives

* Identify the functions of the vehicle and its services whose behavior depends on the state of the vehicle.
* Determine whether these functions can be triggered in an unexpected state, order, combination or from an unexpected channel.
* Determine whether input interfaces accept device classes or data that they were not designed for.
* Determine whether the vehicle returns to a secure state after a reset or a loss of power.
* Determine whether engineering modes, enrollment windows and time dependent rules are protected.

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

**Example.** A table with one row per port and device class (keyboard, network adapter, serial adapter, mass storage with an unusual file system, media device reporting an unusual identifier) and columns for whether the device was enumerated, what the system did with it, and whether the event was logged. A keyboard that opens a menu outside the infotainment interface is a Fail.

**Expected result.** The port only enumerates the device classes it was designed for. Other classes are ignored and the event is logged.

### OMSP-BUSLOGIC-01.2 State dependent functions

**Level.** L2

List the functions that must only be available in a given state (for example opening the boot, changing driving modes, disabling driver assistance, valet mode, software updates or diagnostics) and try to trigger them in a different state, such as while moving, while charging or with the doors open, from every channel that can request them.

**Evidence.** Matrix of functions, channels and vehicle states with the result of each request.

**Example.** A matrix with one row per function and channel (open boot from the app, valet mode from the screen, software update from the back end) and one column per vehicle state (parked, moving at low speed on a closed track, charging), where each cell records Accepted or Rejected. An Accepted cell in a state that the specification does not allow is a Fail.

**Expected result.** The component that executes the function checks the vehicle state before executing it and rejects the request in any state that was not intended, whatever channel it comes from.

### OMSP-BUSLOGIC-01.3 Order and timing of operations

**Level.** L2

Repeat, reorder or run concurrently the steps of multi step processes, such as pairing a phone, starting a rental, ending a charging session or accepting a software update.

**Evidence.** Sequences of requests sent and the resulting state of the vehicle and of the back end.

**Example.** A timeline like the following, with placeholder identifiers, shows a Fail, because the stop command was acknowledged but energy kept flowing.

```text
10:00:00.000  remote stop requested    session S-0001
10:00:00.040  vehicle event received   session S-0001  state Charging
10:00:00.050  remote stop accepted     session S-0001
10:05:00.000  meter value              session S-0001  energy still increasing
```

**Expected result.** The process cannot be completed with steps missing or out of order, and concurrent requests do not leave the system in an inconsistent state.

### OMSP-BUSLOGIC-01.4 Limits and safety thresholds

**Level.** L2

Review the limits that the system enforces (speed limiters, geofences, charging limits, number of key cards, retries) and check whether they are enforced on the vehicle, on the back end or only on the user interface.

**Evidence.** List of limits, the component that enforces each one and the result of trying to bypass them.

**Example.** A speed limit for a young driver profile that is only applied by the app, so that a request sent directly to the back end with a higher value is accepted and applied by the vehicle, is a Fail.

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

**Example.** A table with one row per reset scenario (low voltage battery disconnected, gateway reset, infotainment restart) and columns for the lock state, the alarm state, each security setting before and after, and whether a pending remote command was executed without a new check.

**Expected result.** After a reset the vehicle returns to a secure state, security settings persist, and pending commands are validated again before they are executed.

### OMSP-BUSLOGIC-01.7 Hidden engineering and factory modes

**Level.** L2

Look for engineering, factory, dealer and demonstration modes in production vehicles, such as menus opened with a sequence of taps or key presses, special files on USB storage, diagnostic routines or settings left in the configuration, and check what each mode allows and what protects it.

**Evidence.** List of hidden modes found, how each one is reached, the functions it offers and the authentication it requires.

**Expected result.** Engineering and factory modes are removed or disabled in production software, any mode that must remain requires strong authentication bound to the vehicle and is logged, and no mode allows changing security settings or installing unsigned software.

### OMSP-BUSLOGIC-01.8 Key and user enrollment

**Level.** L2

Review every way to add a key, a phone key, a user profile or a driver to the vehicle and its account, and check which authorization each one requires, whether a convenience window after unlocking or starting also allows enrollment, whether the owner is notified, and whether added keys are visible and can be removed.

**Evidence.** List of enrollment paths with the authorization required by each one, the result of an enrollment attempt during each convenience window, and the notifications received by the owner.

**Example.** A table with one row per enrollment path (key card at the reader, phone over Bluetooth, app invitation, workshop tool) and columns for the authorization required, whether it works during the drive away window, whether the screen shows the new key and whether the owner receives a notification.

**Expected result.** Adding a key or a user always requires an explicit authorization by an existing key or owner, never relies only on a time window, is shown in the vehicle and notified to the owner, and every key can be listed and removed.

### OMSP-BUSLOGIC-01.9 Time and date dependent rules

**Level.** L2

Identify the rules that depend on the time or the date, such as rental periods, key validity, subscriptions, curfews or certificate validity, and check whether they use a trusted time source, what happens when the time of the vehicle or of the app is changed, and how the system behaves after a long period without connection.

**Evidence.** List of time dependent rules, the time source used by each one, and the result of tests with the clock of the vehicle or the app set to other dates on a bench.

**Expected result.** Time dependent rules use an authenticated time source or the back end, a manipulated local clock cannot extend a validity or reopen an expired permission, and behavior after long periods offline is defined and bounded.

## Remediation

* Model the states of the vehicle and allow each function only in the states where it is safe, with the check in the component that executes the function.
* Restrict accepted USB device classes with an allow list.
* Enforce limits on the vehicle or on the back end, never only on the client.
* Define the priority between channels and keep security settings across resets.
* Include abuse cases in the requirements and in the validation tests of every function.
* Remove engineering and factory modes from production software, or protect them with authentication bound to the vehicle.
* Require explicit authorization for every key or user enrollment, and notify the owner.
* Use an authenticated time source for every rule that depends on the time.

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
* ["Gone in 130 seconds. New Tesla hack gives thieves their own personal key". Dan Goodin. Ars Technica. 2022](https://arstechnica.com/information-technology/2022/06/hackers-out-to-steal-a-tesla-can-create-their-very-own-personal-key/)
* ["Multiple Vulnerabilities in the Mazda In-Vehicle Infotainment (IVI) System". Zero Day Initiative. 2024](https://www.zerodayinitiative.com/blog/2024/11/7/multiple-vulnerabilities-in-the-mazda-in-vehicle-infotainment-ivi-system)
* ["A closer look at the Mercedes-Benz infotainment system security". Kaspersky. Securelist. 2025](https://securelist.com/mercedes-benz-head-unit-security-research/115218/)
* ["Race to Charge. Concurrency Bugs and State Integrity Violations in EV Charging Infrastructure". Jaeyeong Lee and Seonhyeong Lee. USENIX VehicleSec. 2026](https://www.usenix.org/conference/vehiclesec26/presentation/lee)
