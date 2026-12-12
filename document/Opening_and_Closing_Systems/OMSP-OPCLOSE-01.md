# [OMSP-OPCLOSE-01] Physical key

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical |
| Vehicle state | Stationary |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary

The traditional way of opening and closing doors is a lock with a mechanical key. A tumbler lock only turns when the cuts of the key place every pin or wafer at the right height, and one of the oldest ways of bypassing it is picking, which moves those elements one by one without the key. Locks have become more complex to resist picking, decoding and impressioning, and car manufacturers moved to high security (laser cut) keys and to cylinders that spin freely when they are forced.

Almost every modern car still has a mechanical lock, at least on the driver's door and often hidden under a cap on the handle, as a backup when the battery of the vehicle or of the electronic key is flat. The mechanical blade is stored inside the key fob or the key card. In these cars the mechanical key should only open the door. Starting the engine must still be authorized by the immobilizer, which authenticates the transponder or the digital key electronically, and the alarm must stay armed until a valid electronic key is detected. Vehicles sold without an immobilizer in some markets showed why this separation matters, when a wave of thefts in 2022 and 2023 used simple tools to turn the ignition of models that relied only on the mechanical lock.

Thieves also bypass locks without touching them. In CAN injection thefts, the attacker reaches the wiring of a headlight or another exterior component, connects a device to the vehicle bus and sends the messages that the smart key unit would send after validating a key, so that the doors unlock and the engine can be started. This works because many body networks still trust any message with the right identifier.

In trains, mechanical locks protect cabs, electrical cabinets, service doors and the local controls of passenger doors. Many of them use standard keys (such as square or triangular keys) shared by a whole fleet or even by several operators, and these keys can be bought easily.

![OMSP](../../images/lockpicking.jpg)

Image from autolockswork.co.uk.

## Threats

* Opening of the vehicle, the boot, the bonnet or a train cab with picking or decoding tools, without leaving visible damage.
* Starting the vehicle with the mechanical key or a forced ignition when the immobilizer is missing or does not depend on an electronic key.
* Unlocking and starting the vehicle by injecting messages into wiring that can be reached from outside the cabin.
* Access to train cabs, cabinets or passenger door controls with generic staff keys.
* Opening that is not detected by the alarm, which delays the reaction of the owner or the operator.

## Case Studies

* **Thefts of vehicles sold without an immobilizer (2022 to 2024).** A viral theft trend in the United States targeted Hyundai and Kia models from 2011 to 2022, many of which had no electronic immobilizer and could be started without a valid key. IIHS-HLDI found that vehicles that received the manufacturer's anti theft software upgrade, which only lets the vehicle start with the owner's key in the ignition, had 53% fewer theft claims, and noted that this software immobilizer is only armed when the vehicle is locked with the key fob. Test case [OMSP-OPCLOSE-01.3](#omsp-opclose-013-alarm-and-immobilizer-behavior) detects vehicles that start, or stay disarmed, without an authenticated electronic key.
* **CAN injection through a headlight (2023).** Ken Tindell analyzed the theft of a Toyota RAV4 whose bumper and headlight had been pulled apart, in which a device connected to the headlight wiring sent the message that the smart key unit sends after validating a key, so that the immobilizer was released and the doors unlocked. The vehicle only recorded fault codes about lost communication with the lighting unit and other units. Test cases [OMSP-OPCLOSE-01.4](#omsp-opclose-014-exterior-access-to-the-vehicle-network) and [OMSP-OPCLOSE-01.6](#omsp-opclose-016-detection-of-exterior-bus-tampering) target this path.

## Test Objectives

* Identify every mechanical lock that gives access to the vehicle, its cabin, its engine compartment or its cabinets, and the key each one uses.
* Determine whether the locks resist common non destructive opening techniques.
* Determine whether opening with the mechanical key is detected by the alarm and whether starting always needs a valid electronic key.
* Determine whether wiring that can be reached from outside carries the messages that unlock or start the vehicle.
* Determine whether tampering with wiring that can be reached from outside is detected and recorded.
* In trains, determine whether staff door and cab controls are adequately protected.

## Before You Start

* **Access.** The vehicle, written authorization for each lock that will be tested, and if possible spare lock cylinders for analysis on the bench.
* **Information.** Location of the mechanical locks and emergency releases, the alarm and immobilizer behavior described in the owner's manual, wiring diagrams of the exterior lights and the body network, and for trains the list of staff key types and the door control architecture.
* **Equipment.** Lock picking and decoding tools suited to the lock types, an endoscope, a CAN or CAN FD interface for passive monitoring and a stable power supply.
* **Safety.** Picking tools can damage cylinders, so agree which locks can be tested. Do not remove trim or exterior parts unless the client allows it, and never test train doors or cabs on a train in service.

## How to Test

### OMSP-OPCLOSE-01.1 Lock inventory

**Level.** L1

List the mechanical locks of the vehicle (doors, boot, fuel or charging flap, bonnet release, cabs, cabinets, local door controls) and the type of key each one uses, including emergency releases that can be reached from outside.

**Evidence.** Table of locks with their location, function and key type, with photographs.

**Example.** A table with the columns location, function, key or tool needed, restricted profile (yes or no) and photograph reference. A bonnet release that can be pulled through the front grille, or a charging flap release that can be reached from outside, is recorded as a finding even when the door locks themselves are strong.

**Expected result.** Locks that protect sensitive areas use restricted key profiles that are not shared by many vehicles, and no exterior release bypasses them.

### OMSP-OPCLOSE-01.2 Non destructive opening

**Level.** L2

With the client's authorization, check the resistance of the locks to common non destructive techniques, such as picking, decoding, impressioning and tools that act directly on the door mechanism through the seals or the window.

**Evidence.** Techniques attempted, time spent on each lock and result, with photographs of any visible marks.

**Expected result.** Locks resist these techniques for the time agreed in the security requirements, and the door mechanism cannot be operated from outside.

### OMSP-OPCLOSE-01.3 Alarm and immobilizer behavior

**Level.** L1

Open the vehicle with the mechanical key while no electronic key is nearby and check whether the alarm reacts. Then check whether the vehicle can be started with only the mechanical blade, with the electronic key out of range, or with the electronic key battery removed.

**Evidence.** Behavior of the alarm and of the start function in each case, with timestamps.

**Example.** A pass looks like this. After the driver's door is opened with the blade, the alarm sounds at the end of the entry delay, and pressing the start button only shows a message that no key was detected. A vehicle whose immobilizer or alarm is only armed when it was locked with the key fob, and not when it was locked with the switch on the door handle, is a fail, because owners commonly use both.

**Expected result.** Opening with the mechanical key does not disarm the immobilizer, the alarm sounds unless a valid electronic key is authenticated in time, and the vehicle only starts after the immobilizer has authenticated a valid key (with a backup reader for a key with a flat battery).

### OMSP-OPCLOSE-01.4 Exterior access to the vehicle network

**Level.** L2

Identify wiring that can be reached from outside the locked cabin without visible damage (headlights, wheel arches, mirrors, bumpers, charging port, trailer connector) and check, by passive monitoring, whether it carries the bus that transports unlock requests, key validation results or start authorization. Where the client allows it, check on a bench whether the receiving units accept those messages when they are not authenticated.

**Evidence.** Map of the connectors that can be reached from outside, with the buses and message identifiers observed on each one and the result of the bench check.

**Example.** A map with one row per exterior connector (left and right headlights, rear lamps, mirrors, trailer socket), the bus found on each one and whether the identifiers of the smart key unit, the door controller or the immobilizer authorization were observed on it. A headlight connector that carries the same bus as the immobilizer authorization message is a finding even before any bench check.

**Expected result.** Buses that can be reached from outside do not carry unlock or start authorization messages, or those messages are authenticated (for example with AUTOSAR SecOC) and messages that are not authenticated are rejected. See also [OMSP-INTNET-01](../Internal_Network/OMSP-INTNET-01.md).

### OMSP-OPCLOSE-01.5 Train staff keys and door controls

**Level.** L2

In trains, check which staff keys open cabs, cabinets and the local controls of passenger doors (local opening, door isolation, reset of emergency handles), whether those keys are generic, and whether the use of these controls is shown to the driver and recorded by the train control and monitoring system.

**Evidence.** List of staff controls with the key each one needs, and the indications and log entries produced when each control is used on a stationary test train.

**Example.** A local door control that opens a passenger door with a triangular key that can be bought in hardware shops, and that leaves no entry in the train control and monitoring system log, is a finding. A pass shows a message to the driver and records the door, the time and the staff card used.

**Expected result.** Controls that can open a door or isolate it from the door loop need a restricted key or an authenticated staff card, their use is shown to the driver and recorded, and no door can be opened from the outside while the train is moving.

### OMSP-OPCLOSE-01.6 Detection of exterior bus tampering

**Level.** L2

With the vehicle locked and the alarm armed, and with the client's agreement, disconnect an exterior component that is connected to a vehicle bus (for example a headlight or a mirror) and check whether the vehicle raises the alarm, records a security event and informs the owner. Check also whether the event can be read later by the manufacturer or a workshop.

**Evidence.** Reaction of the alarm, diagnostic trouble codes and security log entries recorded, and notifications received, with timestamps.

**Example.** A vehicle that only stores fault codes about lost communication with the lighting unit, without sounding the alarm or recording a security event, is a fail. A pass sounds the alarm within seconds of the disconnection, records a security event that names the affected bus and sends a notification to the owner through the connected services.

**Expected result.** Loss of an exterior node or unexpected traffic on a bus that can be reached from outside while the vehicle is locked triggers the alarm and a security event, the owner is notified where the vehicle has connected services, and the event is kept for later analysis.

## Remediation

* Use high security locks with restricted key profiles for sensitive areas and protect the door mechanism against tools inserted through seals and windows.
* Make starting depend on an immobilizer that authenticates an electronic key, never on the mechanical key alone.
* Keep the alarm armed after a mechanical opening until a valid electronic key has been authenticated.
* Do not route unlock and start authorization messages over buses that can be reached from outside the cabin, and authenticate them with SecOC or an equivalent mechanism.
* Treat the loss of an exterior node or unexpected traffic on an exterior bus while the vehicle is locked as an intrusion, raise the alarm and record a security event.
* In trains, replace generic staff keys with restricted keys or authenticated staff cards for door and cab controls, and record every use.

## Tools

* [can-utils](https://github.com/linux-can/can-utils), the Linux CAN utilities, to monitor buses that can be reached from outside.
* [SavvyCAN](https://github.com/collin80/SavvyCAN), a cross platform tool to capture and analyze CAN traffic.

## References

* ["Awesome Lockpicking". Meitar M. (fabacab)](https://github.com/fabacab/awesome-lockpicking)
* ["CAN Injection: keyless car theft". Ken Tindell. 2023](https://kentindell.github.io/2023/04/03/can-injection/)
* ["Anti-theft software tamps down viral theft trend targeting Hyundai, Kia vehicles". IIHS-HLDI. 2024](https://www.iihs.org/news/detail/anti-theft-software-tamps-down-viral-theft-trend-targeting-hyundai-kia-vehicles)
* "UN Regulation No. 162. Uniform technical prescriptions concerning approval of immobilizers and approval of a vehicle with regard to its immobilizer". UNECE.
* "UN Regulation No. 163. Uniform provisions concerning the approval of vehicle alarm system and approval of a vehicle with regard to its vehicle alarm system". UNECE.
* "EN 14752. Railway applications. Bodyside entrance systems for rolling stock". CEN.
