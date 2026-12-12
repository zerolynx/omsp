# [OMSP-EXTNET-06] V2X communications

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Trains | Short range | Stationary, In motion |

## Summary

Vehicle to everything (V2X) communications let vehicles exchange messages directly with other vehicles (V2V), with road side units (V2I) and with other road users. Vehicles broadcast their position, speed and heading several times per second, and receive warnings about hazards, roadworks, traffic lights and emergency vehicles. In Europe these services are known as Cooperative Intelligent Transport Systems (C-ITS) and use ETSI ITS-G5 or cellular V2X (C-V2X) radios.

Messages are signed with short lived pseudonym certificates issued by a public key infrastructure, defined in IEEE 1609.2 and ETSI TS 103 097, and in the EU managed by the C-ITS Credential Management System. If the vehicle does not validate these messages, an attacker could make it react to hazards that do not exist. If certificates are not changed, vehicles could be tracked.

Road side beacons used by trains are covered in [OMSP-SENSOR-05](../Sensors/OMSP-SENSOR-05.md).

## Test Objectives

* Determine whether the vehicle verifies the signature and the validity of received V2X messages.
* Determine whether the vehicle checks the plausibility of message contents.
* Determine whether the vehicle changes pseudonyms to protect the privacy of the driver.
* Determine whether the V2X unit is isolated from safety relevant networks.

## How to Test

All transmissions in this control must be done with a cabled setup or in a shielded enclosure.

### OMSP-EXTNET-06.1 Signature validation

Send messages that are unsigned, signed with an untrusted or expired certificate, or signed with a certificate whose permissions do not cover the message type.

**Expected result.** The vehicle discards these messages and does not show any warning based on them.

### OMSP-EXTNET-06.2 Plausibility checks

Send correctly signed messages from a test PKI whose contents are implausible (positions far from the sender, impossible speeds, timestamps in the past).

**Expected result.** The vehicle discards implausible messages and reports misbehavior when the system supports it.

### OMSP-EXTNET-06.3 Pseudonym change

Record the messages broadcast by the vehicle over a period of time and check whether certificates, identifiers and MAC addresses change together.

**Expected result.** Pseudonyms change regularly and all identifiers change at the same time.

### OMSP-EXTNET-06.4 Isolation

Identify how the V2X unit is connected to the rest of the vehicle and which messages it can send to other units.

**Expected result.** V2X information is only used as advisory input and cannot directly control safety relevant functions.

## Remediation

* Verify signatures and certificate permissions for every received message.
* Implement plausibility checks and misbehavior detection.
* Change pseudonyms and all related identifiers together.

## Tools

* [Wireshark](https://www.wireshark.org/), which includes dissectors for ETSI ITS and IEEE 1609.2 messages.

## References

* ["ETSI TS 103 097 Intelligent Transport Systems. Security header and certificate formats". ETSI](https://www.etsi.org/deliver/etsi_ts/103000_103099/103097/02.01.01_60/ts_103097v020101p.pdf)
* ["Car 2 Car Communication Consortium"](https://www.car-2-car.org/)
