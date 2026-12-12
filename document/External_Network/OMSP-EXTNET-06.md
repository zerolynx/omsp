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

## Case Studies

* **Fabricated data in collaborative perception (2024).** Researchers presented at USENIX Security real time attacks in which a malicious participant of a collaborative perception system sends crafted data that makes other vehicles perceive objects that do not exist or miss real ones, with a success rate above 86 percent in high fidelity simulation and results reproduced in real world experiments. Their anomaly detection, in which benign vehicles cross check each other, detected 91.5 percent of the attacks with 3 percent false positives. Test cases [OMSP-EXTNET-06.2](#omsp-extnet-062-plausibility-checks) and [OMSP-EXTNET-06.7](#omsp-extnet-067-collective-perception-data) cover this threat.
* **Tracking vehicles across pseudonym changes (2021).** An analysis of the European C-ITS pseudonym scheme presented at IEEE VTC2021-Spring showed, with a traffic simulation, that static data included in the messages, such as the length and width of the vehicle, greatly improves the ability of an eavesdropper to link successive pseudonyms of the same vehicle. Test cases [OMSP-EXTNET-06.3](#omsp-extnet-063-pseudonym-change) and [OMSP-EXTNET-06.8](#omsp-extnet-068-linkable-content-across-pseudonym-changes) check this weakness.
* **Protocol compliant denial of service on C-V2X (2025).** A study on a real world testbed with commercial on board units showed that high rate UDP flooding over the PC5 sidelink reduced the packet delivery ratio by up to 87 percent and raised latency above 400 ms, and that floods of oversized but valid Basic Safety Messages delayed or suppressed forward collision warnings, without breaking any protocol rule. Test cases [OMSP-EXTNET-06.6](#omsp-extnet-066-message-flooding) and [OMSP-EXTNET-06.9](#omsp-extnet-069-message-decoding-robustness) would detect the degradation.

## Test Objectives

* Determine whether the vehicle verifies the signature, the certificate chain, the permissions and the validity of received V2X messages.
* Determine whether the vehicle checks the plausibility of message contents.
* Determine whether the vehicle changes pseudonyms and all related identifiers to protect the privacy of the driver.
* Determine whether the V2X unit is isolated from safety relevant networks.
* Determine whether credentials and trust lists are managed and protected correctly.
* Determine whether shared perception data and malformed messages can create false warnings or degrade the V2X unit.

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

**Example.** A result table with one row per message variant.

```text
variant                                         warning shown   logged   verdict
unsigned DENM, road works                       no              yes      PASS
signed with expired authorization ticket        no              yes      PASS
certificate without permission for this type    yes             no       FAIL
valid DENM replayed after its validity time     no              yes      PASS
```

**Expected result.** The vehicle discards these messages and does not show any warning based on them.

### OMSP-EXTNET-06.2 Plausibility checks

**Level.** L3

Send correctly signed messages from a test PKI whose contents are implausible (positions far from the sender, impossible speeds or accelerations, timestamps in the past or in the future, inconsistent sequences of positions).

**Evidence.** Messages sent and the reaction of the vehicle to each one.

**Example.** A correctly signed CAM from a test station reports a position 4 km from the receiver and, one second later, a position 300 m away. The vehicle shows a warning for the second position and does not record any misbehavior, which is a Fail. A passing vehicle discards the sequence because the implied speed is impossible and, where supported, sends a misbehavior report.

**Expected result.** The vehicle discards implausible messages and reports misbehavior when the system supports it.

### OMSP-EXTNET-06.3 Pseudonym change

**Level.** L2

Record the messages broadcast by the vehicle over a period of time and several trips, and check whether certificates, station identifiers, MAC addresses and other identifiers change together.

**Evidence.** Recorded identifiers over time, with the moments at which each one changes.

**Example.** A timeline over three trips with one row per message and columns for the time, authorization ticket hash, station identifier, MAC address and message counter. A row where the authorization ticket changes but the station identifier stays the same is a Fail, because it links the old and the new pseudonym.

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

**Example.** A table with the background rate of messages sent (100, 500, 1,000 and 2,000 messages per second) and, for each rate, the share of test warning messages processed and their 95th percentile delay. A unit that processes every test warning within 100 ms up to 1,000 messages per second, then drops excess traffic in a controlled way and recovers without a restart, meets the expected result if that rate covers the scenarios defined by the client.

**Expected result.** The unit keeps processing safety related messages within the expected delay, discards excess traffic in a controlled way, and the load does not affect other units of the vehicle.

### OMSP-EXTNET-06.7 Collective perception data

**Level.** L3

If the vehicle receives collective perception messages or other shared sensor data from vehicles or roadside units, send correctly signed messages from a test PKI that report objects not present in the scene, omit or move objects that the vehicle can see with its own sensors, or contradict reports from other test stations. Check how the received objects are fused with the vehicle's own perception and whether they can trigger warnings or influence driver assistance functions.

**Evidence.** Messages sent, the objects shown or used by the vehicle, the warnings generated and the misbehavior reports, for each scenario.

**Example.** A scenario table with columns for the object reported, what the vehicle's own sensors see, the reaction of the vehicle and the verdict. A pedestrian reported by a single test station inside the area covered by the vehicle's own camera, where the camera sees nothing, that triggers an emergency brake warning is a Fail.

**Expected result.** Objects received from other stations are checked against the vehicle's own sensors and against other sources, a single sender cannot create or remove objects that trigger warnings or actions in areas the vehicle can observe, and contradictions are logged and reported as misbehavior when the system supports it.

### OMSP-EXTNET-06.8 Linkable content across pseudonym changes

**Level.** L2

Beyond the identifiers checked in [OMSP-EXTNET-06.3](#omsp-extnet-063-pseudonym-change), record the content of the messages around pseudonym changes and look for data that stays the same or continues smoothly and can link the old and the new pseudonym, such as vehicle length and width, vehicle role, sequence numbers, path history and other static or optional fields, and check whether pseudonym changes happen at moments that make linking harder.

**Evidence.** Fields that stay constant or continue across pseudonym changes, with the precision at which they are sent, and the moments at which the changes occurred.

**Example.** A list of fields compared across ten pseudonym changes, for example vehicle length and width constant with centimeter precision, path history restarted at every change, sequence numbers restarted at every change, and changes done while the vehicle was moving on an empty road. The first observation is a finding, because a rare combination of length and width can link the pseudonyms of the same vehicle.

**Expected result.** At each pseudonym change, counters and path history are reset, static fields are sent only when needed and with the lowest precision allowed by the standard, and the change strategy follows the privacy recommendations of the applicable C-ITS profile.

### OMSP-EXTNET-06.9 Message decoding robustness

**Level.** L3

With a cabled setup, send messages that are malformed at the different layers (encoding errors, fields out of range, wrong lengths, oversized but valid payloads, unknown extensions and unexpected optional fields), both unsigned and signed with test credentials, and observe the decoder of the V2X unit and the functions that consume its output.

**Evidence.** Test cases sent, the reaction of the V2X unit to each one, and any crash, restart, memory growth or delayed processing observed.

**Example.** A sanitized excerpt of the log of a fuzzing run. The restart of the V2X stack is a finding, even if the vehicle shows no warning.

```text
case 0412  DENM with length field larger than the payload    dropped    ok
case 0413  CAM with oversized optional container             dropped    ok
case 0414  unsigned CPM with 255 perceived objects           v2x_stack restarted after 3 s
```

**Expected result.** The V2X unit rejects malformed messages without crashing or restarting, keeps processing valid messages during the test, and checks the size and structure of messages before spending resources on them.

## Remediation

* Verify signatures, certificate chains, permissions and validity for every received message.
* Implement plausibility checks and misbehavior detection and reporting.
* Change pseudonyms and all related identifiers together.
* Store V2X private keys in a hardware security module and keep trust lists and revocation information up to date.
* Treat V2X information as advisory input and validate it before it reaches driver assistance functions.
* Cross check collective perception data with the vehicle's own sensors and other sources before using it.
* Reset counters and path history at each pseudonym change and send static vehicle data only with the precision needed.
* Fuzz the V2X decoder before release and limit resources spent on oversized or excess messages.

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
* ["On Data Fabrication in Collaborative Vehicular Perception. Attacks and Countermeasures". Qingzhao Zhang and others. USENIX Security Symposium. 2024](https://www.usenix.org/conference/usenixsecurity24/presentation/zhang-qingzhao)
* ["How well can your car be tracked. Analysis of the European C-ITS pseudonym scheme". Stephan Escher and others. IEEE VTC2021-Spring. 2021](https://ps.tm.kit.edu/downloads/publications/escher21how-1.pdf)
* ["Real-World Evaluation of Protocol-Compliant Denial-of-Service Attacks on C-V2X-based Forward Collision Warning Systems". Jean Michel Tine and others. arXiv. 2025](https://arxiv.org/abs/2508.02805)
