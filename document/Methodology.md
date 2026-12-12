# OMSP Testing Methodology

This document explains how to plan, run and report a security assessment with OMSP. Read it before using the control categories, because it defines the scope rules, the safety rules of engagement and the rating scheme that every control relies on.

## Who this guide is for

OMSP is written for security testers, red teams, product security teams at manufacturers and suppliers, fleet and car sharing operators, charging point operators and railway operators. It is also useful for auditors who need evidence that a vehicle, a component or a back end has been tested against a known set of controls.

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

1. **Scoping.** Agree with the client which targets are in scope (vehicle, component, mobile application, back end, charging infrastructure, development environment), the vehicle model and software versions, and which test cases are excluded. Record the rules of engagement in writing.
2. **Information gathering.** Collect manuals, wiring diagrams, network architecture, the TARA if one exists, the list of ECUs and their firmware versions, and public research about the platform. When the system is complex, ask the client to walk the testers through the vehicle before testing starts.
3. **Threat modelling.** Map the in scope assets to the Cyber Mobility Attack Chain (attack vector and vehicle state) and select the OMSP controls that apply. The [checklist](./Checklist.md) can be used as a starting point.
4. **Testing.** Run the selected test cases. Every test case has an identifier (for example `OMSP-INTNET-02.3`) that must be used in notes, evidence and findings.
5. **Analysis and rating.** Rate each finding with the scheme described below.
6. **Reporting and retest.** Deliver findings with evidence, impact, the affected test case and a recommendation. Retest once fixes are deployed and record the result against the same identifier.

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

Each impact category is rated as Severe, Major, Moderate or Negligible. A finding with a Severe safety impact must be reported to the client immediately, without waiting for the final report.

## Control format

Every control follows the same structure, so that results from different assessments can be compared.

```markdown
# [OMSP-CATEGORY-NN] Control name

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical, Short range, Remote | Stationary, In motion |

## Summary
What the asset is and why it matters.

## Test Objectives
* What the tester must be able to answer at the end of the control.

## How to Test
### OMSP-CATEGORY-NN.1 Test case name
What to check and how.

**Expected result.** The secure behaviour.

## Remediation
How the weakness should be fixed.

## Tools

## References
```

Contributors adding new controls should use this template and propose them through an issue with the [Add New Content](../.github/ISSUE_TEMPLATE/new_content.md) template.
