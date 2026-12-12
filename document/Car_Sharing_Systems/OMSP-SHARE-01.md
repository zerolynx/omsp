# [OMSP-SHARE-01] Car sharing kits and on board units

| Attribute | Value |
|---|---|
| Applies to | Car sharing |
| Attack vector | Physical, Short range, Remote |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

Car sharing, rental and many corporate fleets add an on board unit to their vehicles after manufacturing, often called a car sharing kit or telematics box. It provides the functions the service needs and the factory vehicle lacks, such as keyless opening and closing for the user, release of the immobilizer during a rental, GNSS location, reading of the mileage, the fuel or battery level and the fault codes, and detection of the physical key. Some kits add a small display with buttons defined by the operator, an NFC reader for customer cards and an emergency call button. The unit talks to the operator platform through a cellular modem and to the user's phone through Bluetooth Low Energy, so that the vehicle can be opened in an underground car park without coverage.

To do this, the unit is wired into the vehicle. It reads data from the CAN bus, sends the messages that a factory module would send to open the doors, drives relays that interrupt the starter or immobilizer circuits, and in many installations it monitors the original key, which is left in a holder inside the vehicle (for example in the glove compartment). Newer fleets increasingly use the connected car functions of the manufacturer or digital keys based on the Car Connectivity Consortium Digital Key standard instead of an aftermarket unit, but the same questions apply.

Many suppliers sell these kits, often with the same hardware, firmware and even keys across customers, so a weakness in one model can affect many fleets. A study presented at USENIX Security 2026 found pairing keys shared across units and missing authentication in aftermarket Bluetooth remote control systems installed in an estimated 1.4 million vehicles. The tester should obtain the installation manual and the specifications of the kit before testing.

The figure shows how a rental is opened with a virtual key.

```mermaid
sequenceDiagram
    participant U as User app
    participant P as Car sharing platform
    participant K as On board unit
    participant V as Vehicle network
    U->>P: Book and start the rental
    P-->>U: Virtual key valid only for this rental
    P->>K: Rental data and key material over the cellular link
    U->>K: Authenticated open command over Bluetooth
    K->>K: Check the key, the rental period and the replay counter
    K->>V: Unlock the doors and release the immobilizer
    U->>P: End the rental
    P->>K: Revoke the key, lock and immobilize
    K->>P: Position, mileage, fuel or battery level and key status
```

![OMSP](../../images/mk3edr.jpg)

Example of a fleet tracking unit. Image from ebay.ie.

## Threats

* Opening or starting the vehicle outside a valid rental through the Bluetooth channel, a cloned card, the physical key or the vehicle network.
* Replay or relay of the commands of a legitimate user's phone.
* Access to the vehicle network through the wiring of the kit, which gives an attacker a path to inject messages.
* Extraction of credentials or keys that are shared by every unit of the fleet.
* Immobilization of a moving vehicle, or loss of service when the kit loses connectivity.
* Tracking of users through the location data reported by the kit.

## Test Objectives

* Determine whether the vehicle can be opened or started outside a valid rental.
* Determine whether the communication between the user's phone, the kit and the vehicle is authenticated, encrypted and bound to the rental.
* Determine whether the kit and its connection to the vehicle are protected against tampering.
* Determine whether the kit fails safely when it loses connectivity or power, and never immobilizes a moving vehicle.

## Before You Start

* **Access.** A fleet vehicle with the kit installed, or a kit on a bench with a simulation of the vehicle network, and test user accounts with rentals that the operator can create and end on request.
* **Information.** Installation manual of the kit, the wiring diagram, the list of CAN messages it sends and the description of the virtual key protocol.
* **Equipment.** A Bluetooth Low Energy sniffer, an RFID and NFC research tool, a CAN interface, and a way to block the cellular connection, such as a shielded enclosure.
* **Safety.** Tests that immobilize the vehicle or interrupt the engine must be done with the vehicle stationary, on a bench or on a closed test track, and never on public roads.

## How to Test

### OMSP-SHARE-01.1 Physical key and immobilizer

**Level.** L1

Check whether the key left in the vehicle can be removed without the kit detecting it, whether its holder is tamper evident, and whether the vehicle can be started with that key, or with a spare key, outside a rental.

**Evidence.** Behavior of the kit and of the platform when the key is removed, and the result of starting the vehicle outside a rental.

**Expected result.** Removing the key raises an alarm on the platform, and the immobilizer is only released during a valid rental.

### OMSP-SHARE-01.2 User card and NFC reader

**Level.** L2

When the service uses an NFC card, check whether the card can be cloned or emulated, following [OMSP-OPCLOSE-04](../Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md), and whether the kit accepts the card only during the rental of its holder.

**Evidence.** Card technology, the result of presenting a copied or emulated test card, and the result of presenting a valid card outside its rental.

**Expected result.** Cards use mutual authentication with diversified keys, cannot be cloned, and are only accepted during the rental of their holder.

### OMSP-SHARE-01.3 Bluetooth channel between the phone and the kit

**Level.** L2

Capture the traffic between the mobile application and the kit and check whether it is encrypted and authenticated at the link or application layer, whether commands are bound to a user and a rental, whether captured commands are accepted again later, and whether the kit uses keys shared with other units. If the kit offers passive entry when the phone is near, check whether the proximity detection can be relayed.

**Evidence.** Captures of the traffic, the origin and scope of the keys, and the results of the replay and, if in scope, relay tests.

**Expected result.** Commands are encrypted and authenticated with keys unique to the unit and valid only for the current rental, protected against replay, and passive entry, if offered, is protected against relay, for example with distance bounding.

### OMSP-SHARE-01.4 Interface between the kit and the vehicle

**Level.** L3

Inspect how the kit is connected to the vehicle network and to the starter or immobilizer circuits, whether that connection exposes the bus to an attacker who opens the dashboard, and which messages the kit is able to send.

**Evidence.** Photos of the installation, the list of messages sent by the kit and the effect of disconnecting it.

**Expected result.** The connection is hidden and tamper evident, the kit only sends the messages it needs, and it does not bridge commands from Bluetooth or the cellular link to the vehicle network beyond the functions of the service.

### OMSP-SHARE-01.5 Loss of connectivity

**Level.** L2

Check how the kit behaves when it loses the cellular connection, for example with the SIM card removed or in a shielded enclosure that simulates an underground car park, during a rental and outside of one, and when its power supply is interrupted.

**Evidence.** Behavior of the kit and of the vehicle in each scenario, and the events reported when the connection is restored.

**Expected result.** The vehicle can be returned safely, cannot be opened by an unauthorized user while offline, and the kit reports the event when the connection is restored.

### OMSP-SHARE-01.6 Kit firmware and debug interfaces

**Level.** L3

Check whether the kit exposes debug ports, whether its firmware can be read and modified, whether credentials, certificates and keys are unique to each unit and protected, and whether firmware updates over the air are signed and verified.

**Evidence.** Debug interfaces found, the content that could be read from memory, the uniqueness of the keys found and the result of installing a modified update in the laboratory.

**Expected result.** Debug ports are disabled or locked, the firmware is protected against reading, credentials are unique to each unit and kept in protected storage, and only signed updates are accepted, with protection against rollback.

### OMSP-SHARE-01.7 Remote immobilization and vehicle state

**Level.** L2

Check how the kit handles a lock or immobilize command, or the end of a rental, that arrives while the engine is running or the vehicle is moving, and whether it checks the vehicle speed and the ignition state before acting.

**Evidence.** Behavior of the vehicle when the command arrives in each state, recorded on a bench or on a closed test track.

**Expected result.** The kit never stops the engine or locks a vehicle in motion. It applies the command only when the vehicle is stationary with the ignition off, or prevents the next start instead.

## Remediation

* Monitor the physical key and the enclosure of the kit for tampering.
* Use per unit and per rental keys for the Bluetooth channel, with protection against replay and relay.
* Hide and protect the wiring of the kit, and limit the messages it can send to the vehicle network.
* Lock debug interfaces, protect the firmware and accept only signed updates.
* Define a safe behavior for offline operation and for immobilization, and never immobilize a moving vehicle.

## Tools

* [Proxmark3](https://github.com/RfidResearchGroup/proxmark3), a research platform for RFID and NFC.
* [Sniffle](https://github.com/nccgroup/Sniffle), an open source sniffer for Bluetooth Low Energy that works with Wireshark.
* [Wireshark](https://www.wireshark.org/), a protocol analyzer.
* [can-utils](https://github.com/linux-can/can-utils), the Linux CAN utilities, to record and replay the messages sent by the kit on a bench.
* [OpenOCD](https://openocd.org/), for on chip debugging of the kit in the laboratory.

## References

* ["BLE Theft Auto. Evaluating the Security of Aftermarket BLE-based Automotive Remote Control Systems". Jerry Yu et al. USENIX Security. 2026](https://www.usenix.org/conference/usenixsecurity26/presentation/yu-jerry)
* ["Fast and Vulnerable. A Story of Telematic Failures". Ian Foster, Andrew Prudhomme, Karl Koscher and Stefan Savage. USENIX WOOT. 2015](https://www.usenix.org/conference/woot15/workshop-program/presentation/foster)
* ["Technical Advisory. Tesla BLE Phone-as-a-Key Passive Entry Vulnerable to Relay Attacks". NCC Group. 2022](https://www.nccgroup.com/research/technical-advisory-tesla-ble-phone-as-a-key-passive-entry-vulnerable-to-relay-attacks/)
* ["MiCODUS MV720 GPS tracker". CISA. 2022](https://www.cisa.gov/news-events/ics-advisories/icsa-22-200-01)
* ["Keyless car sharing system. A security and privacy analysis". Iraklis Symeonidis, Mustafa A. Mustafa and Bart Preneel. IEEE ISC2. 2016](https://irisc-lab.uni.lu/keyless-car-sharing-system-a-security-and-privacy-analysis/)
* ["CCC Digital Key". Car Connectivity Consortium](https://carconnectivity.org/digital-key/)
* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
