# [OMSP-EXTNET-06] V2X communications

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Trains |
| Attack vector | Short range |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Operational, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.6, 4.3.7 |

## Summary

Vehicle to everything (V2X) communications let vehicles exchange messages directly with other vehicles (V2V), with road side units (V2I) and with other road users, without going through a back end. Vehicles broadcast Cooperative Awareness Messages (CAM) with their position, speed and heading several times per second, and send and receive Decentralized Environmental Notification Messages (DENM) about hazards such as an accident, roadworks or an emergency vehicle. Road side units add traffic light phases and intersection maps (SPATEM and MAPEM), in-vehicle signage (IVIM), and newer message types share objects detected by sensors (CPM) and warn about vulnerable road users (VAM). Buses, trams and emergency vehicles can request priority at traffic lights with SREM messages. In Europe these services are known as Cooperative Intelligent Transport Systems (C-ITS).

Two radio technologies share the 5.9 GHz band. ITS-G5, derived from Wi-Fi (IEEE 802.11p), has been fitted to some volume models in Europe since 2019, and cellular V2X (C-V2X) uses the direct PC5 sidelink defined by 3GPP, first in LTE and then in 5G NR. Both carry the same ETSI ITS messages in Europe. In the United States the band is now reserved for C-V2X, which carries SAE J2735 messages.

Messages are not encrypted, but they are signed. IEEE 1609.2 and ETSI TS 103 097 define the signed message and certificate formats, and ETSI TS 102 941 defines how a vehicle obtains its certificates. A vehicle first enrols with an Enrolment Authority, which gives it a long term enrolment credential, and then requests from an Authorization Authority short lived pseudonym certificates called authorization tickets, which it uses to sign its messages. Each certificate states which message types and permissions it covers. In the EU the root certificate authorities are listed in the European Certificate Trust List published by the C-ITS Point of Contact, as part of the C-ITS Credential Management System, and in the United States the equivalent is the Security Credential Management System.

The figure shows the European trust model and the checks a receiving vehicle must perform.

```mermaid
flowchart LR
    CPOC["C-ITS Point of Contact<br/>European Certificate Trust List"] --> RCA["Root CA"]
    RCA --> EA["Enrolment Authority"]
    RCA --> AA["Authorization Authority"]
    EA -- "enrolment credential" --> TX["Sending vehicle or<br/>road side unit"]
    AA -- "pseudonym<br/>authorization tickets" --> TX
    TX -- "signed CAM, DENM,<br/>SPATEM over ITS-G5 or PC5" --> RX["Receiving vehicle"]
    RX --> CHK["Checks<br/>signature and chain<br/>permissions and validity<br/>plausibility"]
    CHK --> HMI["Driver warning or<br/>advisory input to ADAS"]
    CHK -. "misbehavior report" .-> MA["Misbehavior authority"]
```

If the vehicle does not validate these messages, an attacker could make it react to hazards that do not exist or hide real ones. If certificates and identifiers are not changed together, vehicles could be tracked. Road side beacons used by trains are covered in [OMSP-SENSOR-05](../Sensors/OMSP-SENSOR-05.md), and V2X services delivered through the cellular network and the back end in [OMSP-EXTNET-04](./OMSP-EXTNET-04.md).

## Threats

* False warnings, or hidden real warnings, through unsigned, forged or replayed messages.
* Messages signed with valid credentials but with false contents, sent from a compromised unit.
* Extraction of signing keys from a unit, which allows an attacker to sign messages as a legitimate station.
* Tracking of a vehicle through certificates or identifiers that do not change.
* Denial of service of the V2X unit through a flood of messages that require signature verification.
* Use of V2X information to influence safety relevant functions without enough validation.

## Test Objectives

* Determine whether the vehicle verifies the signature, the certificate chain, the permissions and the validity of received V2X messages.
* Determine whether the vehicle checks the plausibility of message contents.
* Determine whether the vehicle changes pseudonyms and all related identifiers to protect the privacy of the driver.
* Determine whether the V2X unit is isolated from safety relevant networks.
* Determine whether credentials and trust lists are managed and protected correctly.

## Before You Start

* **Access.** A test vehicle or a V2X unit on a bench, and credentials from a test PKI provided by the client or the unit supplier.
* **Information.** V2X technology used (ITS-G5, LTE-V2X or NR-V2X), the supported message types and use cases, the PKI and trust list configuration, and the architecture that connects the V2X unit to the rest of the vehicle.
* **Equipment.** A reference V2X station or software defined radio supported by the test tools, a cabled setup or a shielded enclosure, and a GNSS simulator connected by cable when position related checks are needed.
* **Safety.** All transmissions in this control must be done with a cabled setup or in a shielded enclosure, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety). V2X messages radiated in the open air can trigger warnings in other vehicles.

## How to Test

### OMSP-EXTNET-06.1 Signature validation

**Level.** L3

Send messages that are unsigned, signed with an untrusted or expired certificate, signed with a certificate whose permissions do not cover the message type, or replayed after their validity time.

**Evidence.** Messages sent with their signing certificate, and the reaction of the vehicle (warnings shown, log entries) to each one.

**Expected result.** The vehicle discards these messages and does not show any warning based on them.

### OMSP-EXTNET-06.2 Plausibility checks

**Level.** L3

Send correctly signed messages from a test PKI whose contents are implausible (positions far from the sender, impossible speeds or accelerations, timestamps in the past or in the future, inconsistent sequences of positions).

**Evidence.** Messages sent and the reaction of the vehicle to each one.

**Expected result.** The vehicle discards implausible messages and reports misbehavior when the system supports it.

### OMSP-EXTNET-06.3 Pseudonym change

**Level.** L2

Record the messages broadcast by the vehicle over a period of time and several trips, and check whether certificates, station identifiers, MAC addresses and other identifiers change together.

**Evidence.** Recorded identifiers over time, with the moments at which each one changes.

**Expected result.** Pseudonyms change regularly, all identifiers change at the same time, and the vehicle does not reuse the same authorization ticket for long periods.

### OMSP-EXTNET-06.4 Isolation

**Level.** L2

Identify how the V2X unit is connected to the rest of the vehicle, which messages it can send to other units, and which functions use V2X information.

**Evidence.** Architecture of the V2X integration and the list of signals sent by the V2X unit to other units.

**Expected result.** V2X information is only used as advisory input, it is validated before it reaches driver assistance functions, and the V2X unit cannot directly control safety relevant functions.

### OMSP-EXTNET-06.5 Credential and trust list management

**Level.** L2

Review how the vehicle enrols, how it requests and refills authorization tickets, how it updates the trust lists and revocation information, where its private keys are stored, and how it behaves when its certificates expire or the trust list cannot be updated.

**Evidence.** Description of the credential life cycle, the storage of private keys and the behavior observed with expired credentials and outdated trust lists.

**Expected result.** Private keys are generated and stored in a hardware security module, trust lists and revocation information are updated regularly, and the vehicle stops signing messages and warns the manufacturer when its credentials are no longer valid.

### OMSP-EXTNET-06.6 Message flooding

**Level.** L3

With a cabled setup, send a high rate of valid and invalid signed messages and check whether the V2X unit keeps processing the relevant messages, how it prioritizes signature verification, and whether the load affects other functions of the vehicle.

**Evidence.** Message rates used, the processing delay of relevant messages and the state of the V2X unit and the connected units during the test.

**Expected result.** The unit keeps processing safety related messages within the expected delay, discards excess traffic in a controlled way, and the load does not affect other units of the vehicle.

## Remediation

* Verify signatures, certificate chains, permissions and validity for every received message.
* Implement plausibility checks and misbehavior detection and reporting.
* Change pseudonyms and all related identifiers together.
* Store V2X private keys in a hardware security module and keep trust lists and revocation information up to date.
* Treat V2X information as advisory input and validate it before it reaches driver assistance functions.

## Tools

* [Wireshark](https://www.wireshark.org/), which includes dissectors for ETSI ITS and IEEE 1609.2 messages.
* [Vanetza](https://github.com/riebl/vanetza), an open source implementation of the ETSI C-ITS protocol stack.
* [Artery](https://github.com/riebl/artery), a V2X simulation framework for ETSI ITS-G5.

## References

* ["ETSI TS 103 097 V2.2.1. Intelligent Transport Systems (ITS). Security. Security header and certificate formats". ETSI. 2026](https://www.etsi.org/deliver/etsi_ts/103000_103099/103097/02.02.01_60/ts_103097v020201p.pdf)
* ["ETSI TS 102 941 V2.2.1. Intelligent Transport Systems (ITS). Security. Trust and Privacy Management". ETSI. 2022](https://www.etsi.org/deliver/etsi_ts/102900_102999/102941/02.02.01_60/ts_102941v020201p.pdf)
* ["ETSI TS 102 940 V2.1.1. Intelligent Transport Systems (ITS). Security. ITS communications security architecture and security management". ETSI. 2021](https://www.etsi.org/deliver/etsi_ts/102900_102999/102940/02.01.01_60/ts_102940v020101p.pdf)
* ["ETSI TS 103 759 V2.2.1. Intelligent Transport Systems (ITS). Security. Misbehaviour Reporting service". ETSI. 2026](https://www.etsi.org/deliver/etsi_ts/103700_103799/103759/02.02.01_60/ts_103759v020201p.pdf)
* "IEEE 1609.2. Standard for Wireless Access in Vehicular Environments. Security Services for Application and Management Messages". IEEE.
* ["C-ITS Point of Contact". European Commission Joint Research Centre](https://cpoc.jrc.ec.europa.eu/)
* ["C-Roads Platform". C-Roads](https://www.c-roads.eu/)
* ["CAR 2 CAR Communication Consortium". CAR 2 CAR Communication Consortium](https://www.car-2-car.org/)
