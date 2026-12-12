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
* Emergency stops caused by unauthenticated commands of legacy train radio systems.
* Wrong telegrams written to balises through programming tools that are not controlled.

## Case Studies

* **EuroRadio message authentication (2017).** Researchers from the University of Birmingham showed that the EuroRadio MAC, a 64 bit MAC based on DES, can produce collisions and that, combined with weaknesses in the application protocol, a collision would let an attacker forge train control messages. They judged the risk as not immediate for current traffic volumes and proposed alternative MAC algorithms. Test case [OMSP-SENSOR-05.4](#omsp-sensor-054-radio-messages-and-key-management) checks the protection of radio messages and the key management.
* **Balise data integrity (2019).** A study published in ACM Transactions on Cyber-Physical Systems noted that balises such as Eurobalises were not designed with security in mind, used high fidelity simulation to study data integrity attacks on balise transmission, and proposed a lightweight cryptographic protection of the location information together with a speed controller that limits the impact of attacks. Test cases [OMSP-SENSOR-05.1](#omsp-sensor-051-data-integrity) and [OMSP-SENSOR-05.2](#omsp-sensor-052-plausibility) check the equivalent safeguards in the on board unit.
* **Radio stop commands in Poland (2023).** More than 20 trains in Poland were stopped in August 2023 by broadcasts of the radio stop command of the analogue VHF train radio, which has no encryption or authentication, so that the command could be sent with about 30 dollars of equipment. The national plan was to move almost entirely to GSM based radio, which has encryption and authentication. Test case [OMSP-SENSOR-05.6](#omsp-sensor-056-legacy-train-radio-commands) checks legacy commands of this kind.
* **Systematic ERTMS risk analysis (2026).** A risk analysis of ERTMS published on arXiv concluded that legacy technologies such as Eurobalises and GSM-R introduce vulnerabilities that persist in minimal deployments, in deployments with optional safety measures and in future systems such as FRMCS, and identified the full transition to ETCS Level 2 as the most significant improvement. Test cases [OMSP-SENSOR-05.1](#omsp-sensor-051-data-integrity) and [OMSP-SENSOR-05.4](#omsp-sensor-054-radio-messages-and-key-management) cover these interfaces.

## Test Objectives

* Identify the beacons the train reads and the data they provide.
* Determine whether the on board unit verifies the integrity and plausibility of the data received.
* Determine whether malformed data can affect the on board unit.
* Determine whether radio messages and lineside electronic units are adequately protected.
* Determine whether legacy radio commands and balise programming tools are protected or monitored.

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

**Example.** A table with one row per bench scenario (balise group missing, group in the wrong order, unlinked group, group with a duplicated identity), the telegrams presented, the reaction required by the specification and the reaction recorded in the log of the on board unit. A scenario in which the unit silently accepts an unlinked group and changes the speed profile is a fail.

**Expected result.** The on board unit detects unexpected or missing beacons and reacts with the safe reaction defined by the system specification.

### OMSP-SENSOR-05.2 Plausibility

**Level.** L2

Check whether the on board unit compares the information received with the information it already has (route, position, speed restrictions, movement authority).

**Evidence.** Scenarios with information that contradicts previous data, and the reaction of the on board unit.

**Example.** A pass rejects, on the bench, a balise telegram that announces a speed restriction that contradicts the movement authority received by radio, applies the most restrictive information and records the event. Accepting the less restrictive value is a fail.

**Expected result.** Implausible information is rejected and reported.

### OMSP-SENSOR-05.3 Malformed data

**Level.** L3

On a test bench, send malformed telegrams and check the robustness of the on board unit.

**Evidence.** Types of malformed telegrams used, behavior of the on board unit and its logs.

**Example.** A table with the columns type of malformed telegram (wrong length, invalid variable values, inconsistent packet headers, wrong coding), number of cases, reaction of the unit and entries in its log. A restart of the on board unit, or a loss of supervision without the defined reaction, is a fail.

**Expected result.** Malformed data is rejected without affecting the operation of the unit.

### OMSP-SENSOR-05.4 Radio messages and key management

**Level.** L3

Check that messages from the radio block centre are protected by the EuroRadio safety layer, that the keys are unique per on board unit and radio block centre pair, how they are distributed and renewed, and how the on board unit reacts when balise and radio information disagree.

**Evidence.** Key management procedure, key validity periods, and the reaction of the on board unit to modified or replayed radio messages and to contradictory information on the bench.

**Example.** Key management evidence with the columns key identifier, on board unit, radio block centre, start of validity, end of validity and renewal method, together with a bench log showing that modified and replayed radio messages were rejected and the session was released.

**Expected result.** Radio messages with a wrong authentication code are rejected, keys are managed through a key management centre and renewed according to the policy, and contradictions between balise and radio information lead to the safe reaction defined by the specification.

### OMSP-SENSOR-05.5 Lineside electronic units

**Level.** L3

When the infrastructure is in scope, check the physical protection of the lineside electronic units, how their configuration is loaded and verified, and how the interface with signals or the interlocking is protected.

**Evidence.** Description of the cabinets, the configuration process and the interfaces, and the result of the review on a test installation.

**Expected result.** Cabinets are locked and monitored, configurations are verified before use, and the unit only drives balises from authenticated inputs of the signalling system.

### OMSP-SENSOR-05.6 Legacy train radio commands

**Level.** L2

Where trains still use analogue train radio or other legacy systems, identify the commands that can affect train movement (for example a general emergency stop), and check whether they are authenticated, how the train and the driver react to them, whether the operator can detect and locate abusive transmissions, and whether there is a migration plan.

**Evidence.** List of legacy commands and their effect, the documented reaction of the train, the monitoring arrangements of the operator and the migration plan, reviewed with the operator and, where agreed, observed on a test train in a depot with a cabled or shielded setup.

**Example.** An analogue radio stop command that applies the emergency brake on any train that receives it, with no authentication, no record of its source and no monitoring by the operator, is a finding even if migration to a digital radio is planned.

**Expected result.** Commands that affect train movement are authenticated, or their abuse is detected, recorded and located quickly, operational procedures limit the disruption, and legacy systems have a dated migration plan.

### OMSP-SENSOR-05.7 Balise programming and maintenance tools

**Level.** L3

When the infrastructure is in scope, check how balise telegrams and lineside electronic unit configurations are produced and loaded, who can use the programming tools, whether programming a balise requires authorization, and whether the installed telegrams are verified against the engineering data after installation and periodically.

**Evidence.** Description of the engineering and programming process, the access controls of the programming tools, and the records of the verification of installed telegrams.

**Example.** A programming tool that can write any telegram to a balise without user authentication, with no record of which telegram was written and no later check against the engineering data, is a fail.

**Expected result.** Programming tools are restricted to authorized staff and record every operation, telegrams are generated from controlled engineering data, and installed telegrams are verified after installation and during maintenance inspections.

## Remediation

* Use beacon linking and plausibility checks, and engineer balise groups according to the specifications.
* Validate all data received from beacons before processing it.
* Protect radio messages with the EuroRadio safety layer and manage keys through a key management centre with regular renewal.
* Protect lineside electronic units physically and logically, following CLC/TS 50701 and IEC 62443.
* Authenticate legacy radio commands that affect train movement or monitor their abuse, and plan the migration of legacy systems.
* Restrict balise programming tools and verify installed telegrams against the engineering data.

## Tools

* [AFL++](https://github.com/AFLplusplus/AFLplusplus), a coverage guided fuzzer to test telegram decoders in a software in the loop setup.

## References

* ["The European Rail Traffic Management System (ERTMS)". European Union Agency for Railways](https://www.era.europa.eu/domains/infrastructure/european-rail-traffic-management-system-ertms_en)
* ["Control Command and Signalling TSI". European Union Agency for Railways](https://www.era.europa.eu/domains/technical-specifications-interoperability/control-command-and-signalling-tsi_en)
* ["Railway Cybersecurity". ENISA. 2020](https://www.enisa.europa.eu/publications/railway-cybersecurity)
* ["CYRail Recommendations on cybersecurity of rail signalling and communication systems". CYRail Consortium. 2018 (archived)](http://web.archive.org/web/20240614150331/https://cyrail.eu/IMG/pdf/final_recommendations_cyrail.pdf)
* ["An Attack Against Message Authentication in the ERTMS Train to Trackside Communication Protocols". Tom Chothia, Mihai Ordean, Joeri de Ruiter and Richard J. Thomas. ACM AsiaCCS. 2017](https://doi.org/10.1145/3052973.3053027)
* ["Data Integrity Threats and Countermeasures in Railway Spot Transmission Systems". Hoon Wei Lim, William G. Temple, Bao Anh N. Tran, Binbin Chen, Zbigniew Kalbarczyk and Jianying Zhou. ACM Transactions on Cyber-Physical Systems. 2019](https://doi.org/10.1145/3300179)
* ["The Cheap Radio Hack That Disrupted Poland's Railway System". Andy Greenberg. WIRED. 2023](https://www.wired.com/story/poland-train-radio-stop-attack/)
* ["Systematic Cybersecurity Risk Analysis of European Rail Traffic Management System". Kacper Darowski, Sebastian N. Peters and Lukas Lautenschlager. arXiv. 2026](https://arxiv.org/abs/2606.11839)
* "UNISIG SUBSET-026. System Requirements Specification". ERA.
* "UNISIG SUBSET-036. FFFIS for Eurobalise". ERA.
* "CLC/TS 50701:2023. Railway applications. Cybersecurity". CENELEC.
