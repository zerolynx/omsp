# [OMSP-SHARE-01] Attacks to expansion kits

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Car sharing | Physical, Short range | Stationary, In motion |

## Summary

Besides the components that come with the vehicle, car sharing vehicles usually carry devices installed after manufacturing. They provide the functions the service needs, such as opening and closing, enabling the engine, GPS location, emergency calls and a small display with buttons defined by the operator.

These devices are connected to the vehicle network (usually the CAN bus) and read data from the ECUs, drive the door actuators and enable the engine. The physical key is often left inside the vehicle (for example in the glove compartment) and its presence is monitored by the kit. Many suppliers sell these kits, so the tester should obtain the manuals and specifications before testing.

![OMSP](/images/mk3edr.jpg)

Example of a fleet tracking unit. Image from ebay.ie.

## Test Objectives

* Determine whether the vehicle can be opened or started outside of a valid rental.
* Determine whether the communication between the user's phone, the kit and the vehicle is authenticated and encrypted.
* Determine whether the kit fails safely when it loses connectivity or power.

## How to Test

### OMSP-SHARE-01.1 Physical key and immobilizer

Check whether the key left in the vehicle can be removed without the kit detecting it, whether its holder is tamper evident and whether the vehicle can be started with that key outside of a rental.

**Expected result.** Removing the key raises an alarm on the platform and the immobilizer is only released during a valid rental.

### OMSP-SHARE-01.2 User card and NFC reader

When the service uses an NFC card, check whether the card can be cloned or emulated, following [OMSP-OPCLOSE-04](../Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md).

**Expected result.** Cards use mutual authentication with diversified keys and cannot be cloned.

### OMSP-SHARE-01.3 Bluetooth channel between the phone and the kit

Capture the traffic between the mobile application and the kit, and check whether it is encrypted, whether commands are bound to a rental and whether captured commands are accepted again later.

**Expected result.** Commands are encrypted, signed with a key that is valid only for the current rental and protected against replay.

### OMSP-SHARE-01.4 Interface between the kit and the vehicle

Inspect how the kit is connected to the vehicle network and whether that connection exposes the bus to an attacker who opens the dashboard.

**Expected result.** The connection is hidden and tamper evident, and the kit only sends the messages it needs.

### OMSP-SHARE-01.5 Loss of connectivity

Check how the kit behaves when it loses the cellular connection (for example, with the SIM removed or in an underground car park) during and outside of a rental.

**Expected result.** The vehicle can be returned safely, cannot be opened by an unauthorized user while offline and reports the event when the connection is restored.

## Remediation

* Monitor the physical key and the kit enclosure for tampering.
* Use per rental keys for the Bluetooth channel, with protection against replay.
* Define a safe behavior for offline operation and document it.

## Tools

* [Proxmark3](https://github.com/RfidResearchGroup/proxmark3), a research platform for RFID and NFC.
* [nRF Sniffer for Bluetooth LE](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE), to capture Bluetooth Low Energy traffic with Wireshark.
* [Wireshark](https://www.wireshark.org/), a protocol analyzer.

## References

* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
