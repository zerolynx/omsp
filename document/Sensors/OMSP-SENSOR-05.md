# [OMSP-SENSOR-05] External beacons

| Attribute | Value |
|---|---|
| Applies to | Trains |
| Attack vector | Short range, Physical |
| Vehicle state | In motion |
| Typical impact | Safety, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary

In railways, trackside beacons have been used for decades to tell trains about the state of the line. In Europe, the European Train Control System (ETCS), part of the European Rail Traffic Management System (ERTMS), uses Eurobalises placed between the rails. A Eurobalise has no power supply. When a train passes over it, the antenna of the on board balise transmission module powers the balise with a 27.095 MHz signal, and the balise answers with a telegram at 4.234 MHz that contains information such as its position reference, gradients, speed restrictions and the distance to the next balise group (linking). Fixed balises always send the same telegram, while controlled balises receive it from a lineside electronic unit (LEU) connected to the signals or the interlocking.

Balises are installed in groups of one to eight, so that the on board unit can determine the identity and the direction of each group. With the linking information, the on board unit knows where it expects the next group and applies the reaction defined by the specification when a group is missing, unexpected or inconsistent. Together with the movement authorities, which in ETCS Level 2 come by radio from the radio block centre over GSM-R (and in the future FRMCS), this information is used to compute braking curves and supervise the speed of the train. The telegram coding protects against transmission errors, but balise telegrams are not cryptographically authenticated, so safety relies on linking, on consistency checks and on the physical protection of the track. Radio messages, in contrast, are protected by the EuroRadio safety layer with a cryptographic message authentication code and keys distributed by a key management centre. Many lines also use older national systems such as PZB, KVB, ASFA or TPWS, whose inductive or magnetic beacons carry no data protection at all.

If a train accepts information from a beacon without verifying it, an attacker could impersonate or modify a beacon, or tamper with a lineside electronic unit, to change the expected behavior of the train, and malformed data could be an entry point into the on board unit. Roads are also starting to use beacons. Road side units broadcast information about hazards, roadworks and traffic lights through V2X communications, which are covered in [OMSP-EXTNET-06](../External_Network/OMSP-EXTNET-06.md).

The figure shows how an ETCS on board unit uses balise and radio information.

```mermaid
sequenceDiagram
    participant B as Balise group
    participant O as ETCS on board unit
    participant R as Radio block centre
    O->>B: Tele powering at 27.095 MHz while passing over
    B-->>O: Telegram at 4.234 MHz with position, gradients, speed restrictions and linking
    O->>O: Check telegram coding, group consistency and linking
    R->>O: Movement authority over GSM-R protected by EuroRadio
    O->>O: Compute braking curves and supervise the speed
    O->>O: Apply the defined reaction if a group is missing or unexpected
```

## Threats

* A fake or modified balise that gives the train a wrong position or wrong speed restrictions.
* Tampering with a lineside electronic unit so that controlled balises send wrong telegrams.
* Malformed telegrams that crash or compromise the on board unit.
* Forged or replayed radio messages if the EuroRadio protection or the key management is weak.
* Unnecessary emergency braking that disrupts operation.

## Test Objectives

* Identify the beacons the train reads and the data they provide.
* Determine whether the on board unit verifies the integrity and plausibility of the data received.
* Determine whether malformed data can affect the on board unit.
* Determine whether radio messages and lineside electronic units are adequately protected.

## Before You Start

* **Access.** An on board unit on a test bench with balise and radio simulation, or a test track, and the authorization of the infrastructure manager and the railway undertaking.
* **Information.** ETCS baseline and level, the national systems installed, the engineering rules for balise groups and linking, and the key management arrangements.
* **Equipment.** Balise and radio simulators of the test bench, and tools to record and decode telegrams and radio messages.
* **Safety.** Railway tests must only be performed on test tracks or test benches, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety). Never place test balises or transmit on railway frequencies near lines in service.

## How to Test

### OMSP-SENSOR-05.1 Data integrity

**Level.** L3

On a test bench, check whether the on board unit verifies the integrity of beacon telegrams and whether it detects telegrams that do not match the expected sequence of beacons (linking).

**Evidence.** Scenarios executed, telegrams presented and the reactions of the on board unit recorded in its logs.

**Expected result.** The on board unit detects unexpected or missing beacons and reacts with the safe reaction defined by the system specification.

### OMSP-SENSOR-05.2 Plausibility

**Level.** L2

Check whether the on board unit compares the information received with the information it already has (route, position, speed restrictions, movement authority).

**Evidence.** Scenarios with information that contradicts previous data, and the reaction of the on board unit.

**Expected result.** Implausible information is rejected and reported.

### OMSP-SENSOR-05.3 Malformed data

**Level.** L3

On a test bench, send malformed telegrams and check the robustness of the on board unit.

**Evidence.** Types of malformed telegrams used, behavior of the on board unit and its logs.

**Expected result.** Malformed data is rejected without affecting the operation of the unit.

### OMSP-SENSOR-05.4 Radio messages and key management

**Level.** L3

Check that messages from the radio block centre are protected by the EuroRadio safety layer, that the keys are unique per on board unit and radio block centre pair, how they are distributed and renewed, and how the on board unit reacts when balise and radio information disagree.

**Evidence.** Key management procedure, key validity periods, and the reaction of the on board unit to modified or replayed radio messages and to contradictory information on the bench.

**Expected result.** Radio messages with a wrong authentication code are rejected, keys are managed through a key management centre and renewed according to the policy, and contradictions between balise and radio information lead to the safe reaction defined by the specification.

### OMSP-SENSOR-05.5 Lineside electronic units

**Level.** L3

When the infrastructure is in scope, check the physical protection of the lineside electronic units, how their configuration is loaded and verified, and how the interface with signals or the interlocking is protected.

**Evidence.** Description of the cabinets, the configuration process and the interfaces, and the result of the review on a test installation.

**Expected result.** Cabinets are locked and monitored, configurations are verified before use, and the unit only drives balises from authenticated inputs of the signalling system.

## Remediation

* Use beacon linking and plausibility checks, and engineer balise groups according to the specifications.
* Validate all data received from beacons before processing it.
* Protect radio messages with the EuroRadio safety layer and manage keys through a key management centre with regular renewal.
* Protect lineside electronic units physically and logically, following CLC/TS 50701 and IEC 62443.

## Tools

* [AFL++](https://github.com/AFLplusplus/AFLplusplus), a coverage guided fuzzer to test telegram decoders in a software in the loop setup.

## References

* ["The European Rail Traffic Management System (ERTMS)". European Union Agency for Railways](https://www.era.europa.eu/domains/infrastructure/european-rail-traffic-management-system-ertms_en)
* ["Control Command and Signalling TSI". European Union Agency for Railways](https://www.era.europa.eu/domains/technical-specifications-interoperability/control-command-and-signalling-tsi_en)
* ["Railway Cybersecurity". ENISA. 2020](https://www.enisa.europa.eu/publications/railway-cybersecurity)
* ["CYRail Recommendations on cybersecurity of rail signalling and communication systems". CYRail Consortium. 2018 (archived)](http://web.archive.org/web/20240614150331/https://cyrail.eu/IMG/pdf/final_recommendations_cyrail.pdf)
* "An Attack Against Message Authentication in the ERTMS Train to Trackside Communication Protocols". Tom Chothia, Mihai Ordean, Joeri de Ruiter and Richard J. Thomas. ACM AsiaCCS. 2017.
* "UNISIG SUBSET-026. System Requirements Specification". ERA.
* "UNISIG SUBSET-036. FFFIS for Eurobalise". ERA.
* "CLC/TS 50701:2023. Railway applications. Cybersecurity". CENELEC.
