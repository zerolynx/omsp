# [OMSP-BUSLOGIC-01] Unexpected behavior

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical, Short range, Remote | Stationary, In motion |

## Summary

Unexpected behavior occurs when a system is not designed to respond to an event that its engineers did not foresee. This control groups the weaknesses that abuse a function by triggering it in a way, in an order or in a vehicle state that was not intended.

For example, what happens if a keyboard or a network adapter is connected to the USB port that was designed for music? What happens if a remote command arrives while the vehicle is moving, or if two users of a car sharing service request the same action at the same time?

![OMSP](/images/keyboard.png "")

## Test Objectives

* Identify the functions of the vehicle and its services whose behavior depends on the state of the vehicle.
* Determine whether these functions can be triggered in an unexpected state, order or combination.
* Determine whether input interfaces accept device classes or data that they were not designed for.

## How to Test

The tests in this control are very diverse. The tester must think like the engineer who designed the function, list the expected uses and then look for alternative ways of triggering it. A useful rule is that if the tester needs to truly understand the business to understand a bug, it is probably a business logic problem. In complex systems with many ECUs, ask the client to walk the team through the vehicle before testing starts.

### OMSP-BUSLOGIC-01.1 Unexpected device classes

Connect to every accessible port (USB, auxiliary inputs, diagnostic ports in the cabin) devices of a class other than the expected one, such as keyboards, network adapters, serial adapters or mass storage devices with unusual file systems.

**Expected result.** The port only enumerates the device classes it was designed for. Other classes are ignored and the event is logged.

### OMSP-BUSLOGIC-01.2 State dependent functions

List the functions that must only be available in a given state (for example, opening the boot, changing driving modes, disabling driver assistance, valet mode, software updates or diagnostics) and try to trigger them in a different state, such as while moving, while charging or with the doors open.

**Expected result.** The vehicle checks its state before executing the function and rejects the request in any state that was not intended.

### OMSP-BUSLOGIC-01.3 Order and timing of operations

Repeat, reorder or run concurrently the steps of multi step processes, such as pairing a phone, starting a rental, ending a charging session or accepting a software update.

**Expected result.** The process cannot be completed with steps missing or out of order, and concurrent requests do not leave the system in an inconsistent state.

### OMSP-BUSLOGIC-01.4 Limits and safety thresholds

Review the limits that the system enforces (speed limiters, geofences, charging limits, number of key cards, retries) and check whether they are enforced on the vehicle, on the back end or only on the user interface.

**Expected result.** Limits are enforced by the component that is responsible for them and cannot be bypassed from the user interface or the mobile application.

## Remediation

* Model the states of the vehicle and allow each function only in the states where it is safe.
* Restrict accepted USB device classes with an allow list.
* Enforce limits on the vehicle or on the back end, never only on the client.
* Include abuse cases in the requirements and in the validation tests of every function.

## Tools

* [USB Rubber Ducky](https://shop.hak5.org/products/usb-rubber-ducky), a keystroke injection device with a simple scripting language, useful to test how a USB port reacts to a keyboard.
* Standard USB keyboards and network adapters, useful to escape from a kiosk style interface.

## References

* ["CWE Category: Business Logic Errors". MITRE](https://cwe.mitre.org/data/definitions/840.html)
* ["ISO/SAE 21434:2021 Road vehicles. Cybersecurity engineering". ISO](https://www.iso.org/standard/70918.html)
