# OMSP 3 Testing Methodology

This document explains how to plan, run and report a security assessment with OMSP. Read it before using the control categories, because it defines the identifiers, the assessment levels, the scope rules, the safety rules of engagement and the rating scheme that every control relies on.

## Who this guide is for

OMSP is written for security testers, red teams, product security teams at manufacturers and suppliers, fleet and car sharing operators, charging point operators and railway operators. It is also useful for auditors who need evidence that a vehicle, a component or a back end has been tested against a known set of controls.

## Versions and identifiers

OMSP uses version numbers in the same way as other open testing guides. The current version is **OMSP 3.1**. Minor versions (3.1, 3.2) fix and extend the guide without changing existing identifiers, so the versioned identifiers of every 3.x version use the major version, for example `OMSP-v3-INTNET-06.2`. A new major version can renumber or retire controls.

Every category, control and test case has an identifier.

| Element | Format | Example |
|---|---|---|
| Category | `OMSP-CATEGORY` | `OMSP-INTNET` |
| Control | `OMSP-CATEGORY-NN` | `OMSP-INTNET-06` |
| Test case | `OMSP-CATEGORY-NN.N` | `OMSP-INTNET-06.2` |
| Versioned test case | `OMSP-vN-CATEGORY-NN.N` | `OMSP-v3-INTNET-06.2` |

Use the versioned form in reports, tickets and certification evidence, so that a finding always points to the text that was used during the assessment even after the guide evolves. Identifiers of retired test cases are never reused.

## Regulatory context

Vehicle cybersecurity is no longer optional in many markets. OMSP does not replace any regulation or standard, but its results can be used as test evidence for them.

| Framework | What it requires | How OMSP helps |
|---|---|---|
| UN Regulation No. 155 (Cyber Security Management System) | Manufacturers must manage cyber risk over the vehicle lifecycle and test the vehicle type. Mandatory for every new vehicle registered in the EU since July 2024. | OMSP controls give a repeatable set of tests for the threats listed in Annex 5 of the regulation. |
| UN Regulation No. 156 (Software Update Management System) | Software updates, including over the air updates, must be secure and traceable. | [OMSP-EXTNET-05](./External_Network/OMSP-EXTNET-05.md) and [OMSP-TESTENV-03](./Testing_Environments/OMSP-TESTENV-03.md). |
| ISO/SAE 21434:2021 | Cybersecurity engineering, threat analysis and risk assessment (TARA), verification and validation testing. | OMSP test cases can be selected from the TARA and used as cybersecurity validation tests. |
| ISO 24089:2023 | Software update engineering. | [OMSP-EXTNET-05](./External_Network/OMSP-EXTNET-05.md). |
| ISO 15118-20 and OCPP 2.0.1 | Vehicle to charger and charger to back end communication, including Plug and Charge certificates. | [OMSP-CHARGE](./Chargers/). |
| CLC/TS 50701 and IEC 62443 | Cybersecurity for railway applications. | Controls marked as applicable to trains. |
| GDPR and EDPB Guidelines 01/2020 on connected vehicles | Personal data processed by connected vehicles and mobility applications. | [OMSP-INFO-06](./Infotainment/OMSP-INFO-06.md). |

## Assessment phases

```mermaid
flowchart LR
    A["1. Scoping"] --> B["2. Information gathering"]
    B --> C["3. Threat modelling"]
    C --> D["4. Testing"]
    D --> E["5. Analysis and rating"]
    E --> F["6. Reporting"]
    F --> G["Retest"]
    G -. "new findings" .-> E
```

1. **Scoping.** Agree with the client which targets are in scope (vehicle, component, mobile application, back end, charging infrastructure, development environment), the vehicle model and software versions, and which test cases are excluded. Record the rules of engagement in writing.
2. **Information gathering.** Collect manuals, wiring diagrams, network architecture, the TARA if one exists, the list of ECUs and their firmware versions, and public research about the platform. When the system is complex, ask the client to walk the testers through the vehicle before testing starts.
3. **Threat modelling.** Map the in scope assets to the Cyber Mobility Attack Chain (attack vector and vehicle state) and select the OMSP controls that apply. The [checklist](./Checklist.md) can be used as a starting point.
4. **Testing.** Run the selected test cases. Every test case has an identifier (for example `OMSP-v3-INTNET-02.3`) that must be used in notes, evidence and findings, and declares the assessment level it belongs to.
5. **Analysis and rating.** Rate each finding with the scheme described below.
6. **Reporting and retest.** Deliver findings with evidence, impact, the affected test case and a recommendation. Retest once fixes are deployed and record the result against the same identifier.

## Assessment levels

Not every assessment has the same depth. OMSP 3 assigns each test case to one of three levels, so that the scope can be agreed in advance and assessments of the same level can be compared.

| Level | Name | Typical access | When to use it |
|---|---|---|---|
| L1 | Essential | Black box. The vehicle, the applications and the interfaces available to a normal user, without disassembly. | Minimum for any vehicle, component or service. Quick checks of fleets and procurement. |
| L2 | Standard | Grey box. Documentation, a test vehicle or bench, diagnostic access, test accounts and firmware images. | Product security testing and evidence for UN R155 type approval and ISO/SAE 21434 validation. |
| L3 | Advanced | White box. Component teardown, hardware interfaces, radio laboratory, source code and design reviews. | High risk components such as gateways, telematics units, keys, chargers and safety related controllers. |

An assessment at a given level includes every test case of that level and of the levels below it. A control can mix levels, because some of its checks are simple and others need a laboratory.

## UN R155 threat mapping

UN Regulation No. 155 lists in Annex 5, Part A, the threats that manufacturers must consider. Every OMSP control states which of the high level threat categories of that annex it helps to verify, so that the results can be traced to the risk assessment.

| Annex 5 | High level threat category | Main OMSP categories |
|---|---|---|
| 4.3.1 | Back end servers related to vehicles in the field | EXTNET, SHARE, CHARGE, BUSLOGIC |
| 4.3.2 | Vehicle communication channels | INTNET, EXTNET, OPCLOSE, SENSOR, CHARGE |
| 4.3.3 | Update procedures | EXTNET, TESTENV |
| 4.3.4 | Unintended human actions facilitating an attack | INFO, SHARE, BUSLOGIC |
| 4.3.5 | External connectivity and connections | EXTNET, INFO, INTNET, CHARGE |
| 4.3.6 | Vehicle data and code | CONTROL, INFO, TESTENV |
| 4.3.7 | Vulnerabilities that could be exploited if not sufficiently protected or hardened | All categories |

## Rules of engagement and safety

Testing vehicles can put people at physical risk. The following rules apply to every OMSP assessment and take precedence over any test case.

* **Written authorization.** Only test vehicles, components, applications and infrastructure that the client owns or is authorized to have tested. Public charging points, road side units, railway infrastructure and third party back ends are out of scope unless their owner has given written permission.
* **Vehicle in motion.** Tests that can affect a moving vehicle (sensor manipulation, bus injection, denial of service) must only be run on a closed test track, a dynamometer, a hardware in the loop bench or a train test track, with a safety driver and an emergency stop procedure. Never run them on public roads or on lines in commercial service.
* **Radio transmissions.** Transmitting on regulated frequencies (cellular, GNSS, key fob bands, V2X, railway radio) is illegal in most countries without a licence. Use a shielded enclosure or a Faraday cage, conducted (cabled) setups, or a licensed test facility. Jamming must never be performed in the open air.
* **Data protection.** Vehicles store personal data of owners and previous users (contacts, locations, messages). Minimize what is collected, store evidence encrypted and delete it when the engagement ends.
* **Irreversible actions.** Firmware writes, key programming, ECU coding and odometer related functions can make a component unusable or create legal problems. Agree in advance which of these are allowed and keep backups of every component you modify.
* **Coordinated disclosure.** Vulnerabilities in third party components found during an assessment must be reported to the client and, with the client's agreement, to the affected supplier through its vulnerability disclosure process.

## Attack vectors and vehicle states

Every control declares the targets it applies to, the attack vectors involved and the vehicle state in which it should be tested. These values come from the [Cyber Mobility Attack Chain](../README.md#cyber-mobility-attack-chain).

| Attack vector | Meaning |
|---|---|
| Physical | The tester needs physical access to the vehicle, the component or the charging point. |
| Short range | Radio or optical access from close to the vehicle (Bluetooth, NFC, UWB, Wi-Fi, key fob, sensors). |
| Remote | Access through the Internet or a cellular network, without being near the vehicle. |
| Supply chain | Access through the development, build, update or manufacturing process. |

| Vehicle state | Meaning |
|---|---|
| Stationary | Vehicle parked, locked or unlocked, ignition off or on. |
| In motion | Vehicle driving or train running. Only in controlled environments. |
| Charging | Electric vehicle connected to a charging point. |
| Not applicable | The target is not the vehicle itself (back end, development environment). |

## Rating findings

OMSP recommends rating findings in two dimensions and keeping both in the report.

1. **Technical severity** with CVSS v4.0, which is widely understood by product security teams.
2. **Vehicle impact** with the four impact categories of ISO/SAE 21434, because a CVSS score does not reflect safety.

| Impact category | Examples |
|---|---|
| Safety | Unexpected braking, steering or acceleration, disabled safety function, emergency braking of a train. |
| Financial | Free charging, theft of the vehicle, fraudulent use of a car sharing service. |
| Operational | Vehicle cannot start, charging service unavailable, fleet cannot be managed. |
| Privacy | Location history, contacts, messages or identity of drivers exposed. |

Each impact category is rated as Severe, Major, Moderate or Negligible. A finding with a Severe safety impact must be reported to the client immediately, without waiting for the final report. Every control lists the impact categories that its findings usually affect, as a starting point for the rating.

## Reporting a finding

Each finding in the report should contain at least the following fields.

| Field | Content |
|---|---|
| Identifier | The versioned test case, for example `OMSP-v3-INTNET-06.2`. |
| Title | A short description of the weakness. |
| Target | Vehicle model, component, software version or service. |
| Level | Assessment level of the test case (L1, L2 or L3). |
| Description | What was found and under which conditions. |
| Evidence | The evidence listed in the test case, with timestamps. |
| Rating | CVSS v4.0 vector and score, and the ISO/SAE 21434 impact per category. |
| Recommendation | The fix, based on the remediation section of the control. |
| Retest | Date and result of the retest. |

The following example shows a finding written with this template.

| Field | Content |
|---|---|
| Identifier | `OMSP-v3-INTNET-06.2` |
| Title | Static seed in the SecurityAccess service of the body control unit |
| Target | Body control unit, software version 4.2.1, in a test vehicle provided by the client |
| Level | L2 |
| Description | The unit returns the same seed after every power cycle and does not apply any delay after wrong keys. A key observed once in a workshop session therefore unlocks the extended services of every later session. |
| Evidence | Seeds collected in 20 consecutive power cycles and the responses to 50 consecutive wrong keys, with timestamps. |
| Rating | CVSS v4.0 base score and vector agreed with the client. ISO/SAE 21434 impact Major (Financial), Moderate (Operational). |
| Recommendation | Generate unpredictable seeds of at least 16 bytes, apply a delay and a lockout after failed attempts, and move to the UDS Authentication service with certificates. |
| Retest | Pending. |

## Control format

Every control follows the same structure, so that results from different assessments can be compared.

````markdown
# [OMSP-CATEGORY-NN] Control name

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains, Charging infrastructure, Development environment |
| Attack vector | Physical, Short range, Remote, Supply chain |
| Vehicle state | Stationary, In motion, Charging, Not applicable |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary
How the technology works, how it is usually deployed and why it matters.
A diagram is added when it helps to understand the architecture or the protocol.

## Threats
* What an attacker could achieve if the control fails.

## Case Studies
* **Public incident or research (year).** What happened, at a high level, and which test cases would have detected it.

## Test Objectives
* What the tester must be able to answer at the end of the control.

## Before You Start
* Access, information, equipment and safety precautions needed.

## How to Test
### OMSP-CATEGORY-NN.1 Test case name
**Level.** L1, L2 or L3

What to check.

**Evidence.** What to record.

**Example.** An illustrative observation, evidence format or result (optional).

**Expected result.** The secure behaviour.

## Remediation

## Tools

## References
````

Diagrams are written in [Mermaid](https://mermaid.js.org/), which GitHub renders directly, so that they can be reviewed and changed like the rest of the text.

Contributors adding new controls should use this template and propose them through an issue with the [Add New Content](../.github/ISSUE_TEMPLATE/new_content.md) template.
