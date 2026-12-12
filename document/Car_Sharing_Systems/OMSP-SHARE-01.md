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
* Control of the unit through SMS or other management commands that do not require authentication.

## Case Studies

* **Smart alarms with remote immobilization (2019).** Pen Test Partners found that the cloud services of two aftermarket smart alarm systems, fitted to up to 3 million vehicles, allowed accounts to be taken over, the immobilizer to be enabled and disabled, and, on one of them, the engine to be stopped while the vehicle was moving, through an API function that the app did not show. Test cases [OMSP-SHARE-01.7](#omsp-share-017-remote-immobilization-and-vehicle-state) and [OMSP-SHARE-01.9](#omsp-share-019-virtual-key-lifetime-and-revocation) target the behavior of the unit, and the platform side is covered in [OMSP-SHARE-02](./OMSP-SHARE-02.md).
* **GPS tracker with a hard coded master password (2022).** CISA advisory ICSA-22-200-01 reported a vehicle GPS tracker whose server accepted a hard coded master password and whose SMS commands could be executed without authentication, giving control of location, alarms and fuel cut off. Test cases [OMSP-SHARE-01.6](#omsp-share-016-kit-firmware-and-debug-interfaces) and [OMSP-SHARE-01.8](#omsp-share-018-sms-and-cellular-management-commands) detect these weaknesses.
* **Relay of Bluetooth phone as a key (2022).** NCC Group showed a Bluetooth Low Energy relay at the link layer that added so little latency that it defeated latency bounding and link layer encryption, and used it to unlock and operate a vehicle whose authorized phone was out of range. Test case [OMSP-SHARE-01.3](#omsp-share-013-bluetooth-channel-between-the-phone-and-the-kit) checks relay protection when the kit offers passive entry.
* **Aftermarket Bluetooth remote control systems (2026).** Yu and colleagues analyzed six aftermarket Bluetooth Low Energy remote control systems that rely on proprietary application layer security, found critical vulnerabilities in three of them, including one whose units shared the same pairing key, and estimated that 1.4 million installed systems were exposed until the vendors patched them. Test cases [OMSP-SHARE-01.3](#omsp-share-013-bluetooth-channel-between-the-phone-and-the-kit) and [OMSP-SHARE-01.6](#omsp-share-016-kit-firmware-and-debug-interfaces) detect shared keys and weak application layer protocols.

## Test Objectives

* Determine whether the vehicle can be opened or started outside a valid rental.
* Determine whether the communication between the user's phone, the kit and the vehicle is authenticated, encrypted and bound to the rental.
* Determine whether the kit and its connection to the vehicle are protected against tampering.
* Determine whether the kit fails safely when it loses connectivity or power, and never immobilizes a moving vehicle.
* Determine whether management channels and virtual keys are limited to authorized senders and to the rental period.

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

**Example.** A table with one row per scenario (key removed during a rental, key removed outside a rental, spare key used outside a rental, key holder opened) and columns for the alarm received on the platform, the delay until the alarm, and whether the engine started.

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

**Example.** A summary of the captures like the following, with placeholder values, is a Fail, because the same open command is accepted again after the rental ended and the key material matches the one found on a second unit.

```text
Unit KIT-TEST-01  rental R-1001  open command  counter 0042  accepted  during rental
Unit KIT-TEST-01  no rental      open command  counter 0042  accepted  replayed after end of rental
Unit KIT-TEST-02  key id         same key id as KIT-TEST-01
```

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

**Example.** A kit that, after losing the cellular connection during a rental, keeps accepting the virtual key of that rental for days after its end time, or that sends no event when the connection returns, is a Fail.

**Expected result.** The vehicle can be returned safely, cannot be opened by an unauthorized user while offline, and the kit reports the event when the connection is restored.

### OMSP-SHARE-01.6 Kit firmware and debug interfaces

**Level.** L3

Check whether the kit exposes debug ports, whether its firmware can be read and modified, whether credentials, certificates and keys are unique to each unit and protected, and whether firmware updates over the air are signed and verified.

**Evidence.** Debug interfaces found, the content that could be read from memory, the uniqueness of the keys found and the result of installing a modified update in the laboratory.

**Example.** A table with one row per secret found in two units of the same model (platform credentials, Bluetooth pairing key, TLS client certificate, SMS password) and columns for where it is stored, whether it is protected, and whether it is identical in both units. Any secret that is identical in both units is a Fail.

**Expected result.** Debug ports are disabled or locked, the firmware is protected against reading, credentials are unique to each unit and kept in protected storage, and only signed updates are accepted, with protection against rollback.

### OMSP-SHARE-01.7 Remote immobilization and vehicle state

**Level.** L2

Check how the kit handles a lock or immobilize command, or the end of a rental, that arrives while the engine is running or the vehicle is moving, and whether it checks the vehicle speed and the ignition state before acting.

**Evidence.** Behavior of the vehicle when the command arrives in each state, recorded on a bench or on a closed test track.

**Example.** A table with one row per command (end of rental, lock, immobilize) and one column per vehicle state (ignition off, engine running and stationary, moving at low speed on a closed track), where each cell records what the kit did. A cell showing that the engine stopped while moving is a Fail.

**Expected result.** The kit never stops the engine or locks a vehicle in motion. It applies the command only when the vehicle is stationary with the ignition off, or prevents the next start instead.

### OMSP-SHARE-01.8 SMS and cellular management commands

**Level.** L2

Identify the management channels of the kit besides the platform connection, such as SMS commands, configuration over the cellular data link, voice or USSD functions, and check whether the kit accepts commands only from authenticated senders and whether default or shared passwords protect them. Use only test SIM cards and test units.

**Evidence.** List of management channels and commands, the authentication required by each one, and the result of sending a harmless configuration query from a number that is not authorized.

**Expected result.** The kit ignores SMS and other management commands that do not come from the platform through an authenticated channel, there are no default or shared passwords, and every management command is reported to the platform.

### OMSP-SHARE-01.9 Virtual key lifetime and revocation

**Level.** L2

Check how the kit learns the start and end of a rental, whether the virtual key stops working at the end of the rental, when the rental is cancelled and when the platform revokes it, and whether the kit relies on a clock or a counter that can be manipulated, for example when it has been offline or its power was interrupted.

**Evidence.** Times of the rental, of the revocation and of each later attempt to open the vehicle with the key, online and offline.

**Expected result.** The virtual key is accepted only within its validity period, revocation takes effect as soon as the kit is online and is never undone by a restart, and an offline kit applies a bounded validity that the user cannot extend.

## Remediation

* Monitor the physical key and the enclosure of the kit for tampering.
* Use per unit and per rental keys for the Bluetooth channel, with protection against replay and relay.
* Hide and protect the wiring of the kit, and limit the messages it can send to the vehicle network.
* Lock debug interfaces, protect the firmware and accept only signed updates.
* Define a safe behavior for offline operation and for immobilization, and never immobilize a moving vehicle.
* Disable unauthenticated SMS and management commands, and remove default and shared passwords.
* Bind virtual keys to the rental period with a trusted time source, and apply revocation as soon as the kit is online.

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
* ["Gone in six seconds? Exploiting car alarms". Ken Munro. Pen Test Partners. 2019](https://www.pentestpartners.com/security-blog/gone-in-six-seconds-exploiting-car-alarms/)
