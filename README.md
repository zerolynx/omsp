# OMSP 3. Open Mobility Security Project
[![OMSP version](https://img.shields.io/badge/OMSP-3.1-1e71b8.svg?style=flat)](./CHANGELOG.md)
[![Creative Commons License](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/ "CC BY-SA 4.0")
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](https://github.com/zerolynx/omsp/issues)


<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/omsp-dark.png">
  <img alt="OMSP logo" src="./images/omsp.png">
</picture>

## Abstract

OMSP (Open Mobility Security Project) is an open source project that defines a standard framework of technical controls to review the security of all kinds of vehicles. It was born as an internal project used by Zerolynx to assess the security of systems integrated in different vehicles, such as cars and trains. Inspired by the popular [OWASP WSTG](https://github.com/OWASP/wstg) project, we decided to release OMSP as an open project, so that the community can get involved, contribute its knowledge and experience, and help to improve the cybersecurity of our vehicles.

OMSP is not a high level generic guide, nor is it limited to the specific systems that have already been covered by other projects. OMSP aims to cover every technical test that can be performed on the systems and subsystems of a vehicle and its environment. In other words, OMSP aims to cover the entire threat landscape that could affect our vehicles.

OMSP is organized in control categories. Each category groups several controls, and each control contains test cases with their own identifier, assessment level, evidence to collect and expected result, so that assessments are repeatable and their results can be compared. OMSP is focused on cars, car sharing platforms, trains and charging infrastructure, connected or not, and we would like to extend it to other vehicles such as motorcycles, electric scooters or even aircraft.

The current version is **OMSP 3.1**. You can [read the document here on GitHub](./document/), starting with the [testing methodology](./document/Methodology.md), or use the [checklist](./document/Checklist.md) during an assessment.

![OMSP 3 attack surface map](./images/omsp-map.svg)

## Why OMSP

Vehicle cybersecurity is now a regulatory requirement. Since July 2024, every new vehicle registered in the European Union must comply with UN Regulation No. 155 (cyber security management system) and UN Regulation No. 156 (software update management system), and the same regulations are applied in many other countries. Manufacturers and suppliers follow ISO/SAE 21434 to engineer cybersecurity into their products, and railway operators apply IEC 62443 and CLC/TS 50701.

These documents say what must be achieved, but not how to test it. OMSP provides the technical test cases that security teams can use as verification and validation evidence, and the [methodology](./document/Methodology.md) explains how OMSP results relate to these frameworks.

## Targets

* **Non connected cars.** Cars used to be mechanical machines with, at most, some basic electronics. From the 1990s their architecture evolved towards on board computers that control many sensors and actuators, connected through wired networks and some wireless sensors that use different standards.

* **Connected cars.** Vehicles now connect to the Internet to download real time traffic information, to offer entertainment services such as video streaming or web browsing, to receive software updates over the air, and to be controlled remotely from a mobile application. The attack surface grows accordingly, because the vehicle is no longer an isolated machine that can only be attacked physically, but one more device reachable through the Internet. At the same time, driver assistance and automated driving add new sensors, actuators and control units based on artificial intelligence.

* **Car sharing.** Car sharing vehicles work differently from other connected cars. They carry systems that let users operate the vehicle from their phone and let operators control the vehicle and change its configuration remotely. These systems are based on IoT devices that use cellular connectivity, NFC, Bluetooth or Wi-Fi.

* **Trains.** Trains run on fixed tracks. Their traction and braking are controlled by a driver, but automatic train protection systems can intervene. To work properly, the train constantly communicates with the traffic control center and with the track, through radio and trackside beacons. Like connected cars, trains have moved from isolated machines to connected systems with similar risks.

* **Charging infrastructure.** Charging points, their back ends and the roaming platforms that connect them exchange data with vehicles and control the energy they draw from the grid.

## Cyber Mobility Attack Chain

Vehicles can be attacked through different interfaces and in different states. The following figure describes the states from which attacks can be performed, depending on the condition of the vehicle and the position of the attacker, such as with the vehicle stationary or moving, from inside or outside, remotely or nearby, through its driving and connection interfaces, its entertainment system and its remote control systems.

Based on this chain, OMSP defines control categories, divided into technical controls that bring together the tests that can be run on each of these vehicles. Every control states the targets, attack vectors and vehicle states it applies to.

![Cyber Mobility Attack Chain](./images/cmac.png)

The Cyber Mobility Attack Chain is complemented with categories that do not affect the vehicle directly but are relevant to its security, such as the environments where on board software is developed and tested, and the electric charging infrastructure.

## Versions and identifiers

OMSP numbers its versions in the same way as other open testing guides. Minor versions keep every identifier, and major versions can renumber or retire controls. When you cite a test case in a report, use the versioned identifier, for example `OMSP-v3-INTNET-06.2`, so that the finding always points to the text you tested against. The [methodology](./document/Methodology.md#versions-and-identifiers) explains the format.

| Version | Date | Highlights |
|---|---|---|
| OMSP 3.1 | December 2026 | Case studies from public incidents and research, examples in the test cases and new test cases from advanced research. |
| OMSP 3.0 | December 2026 | Assessment levels, UN R155 threat mapping, evidence for every test case, diagrams and a full technical review. |
| OMSP 2.0 | December 2026 | Testing methodology, checklist, twelve new controls and a common template. Published as v1.1. |
| OMSP 1.0 | March 2020 | First public release, published as v1.001. |

## What is new in OMSP 3

* **Case studies (3.1).** Every control describes real, public incidents and research, and links each one to the test cases that would have detected it.
* **Examples (3.1).** Test cases include examples of results and evidence, and the methodology includes a complete example finding.
* **New controls (3.1).** Vehicle security monitoring and incident response ([OMSP-CONTROL-04](./document/Control_Center/OMSP-CONTROL-04.md)) and in-vehicle AI and voice assistants ([OMSP-INFO-07](./document/Infotainment/OMSP-INFO-07.md)).
* **Assessment levels.** Every test case belongs to level L1 (Essential), L2 (Standard) or L3 (Advanced), so that the depth of an assessment can be agreed and compared.
* **UN R155 threat mapping.** Every control states which threat categories of Annex 5 of UN Regulation No. 155 it helps to verify, and which impact categories of ISO/SAE 21434 it usually affects.
* **Evidence.** Every test case says what evidence the tester must collect, besides the expected result.
* **Better explanations.** Every control explains how the technology works, the main threats and what the tester needs before starting.
* **Diagrams.** Architecture and protocol diagrams in every category and in many controls, written in Mermaid so that they can be reviewed like the rest of the text.
* **Technical review.** Every control has been reviewed against the current state of the art, with new test cases and verified references.
* **Versioned identifiers** for reports and certification evidence, and a reporting template in the [methodology](./document/Methodology.md#reporting-a-finding).

![Test cases by category and level](./images/omsp-coverage.svg)

See the [changelog](./CHANGELOG.md) for details.

# Contributing

1. [Fork it](https://github.com/zerolynx/omsp/fork)
2. Download your fork to your PC (`git clone https://github.com/your_username/omsp && cd omsp`)
3. Create your feature branch (`git checkout -b my-new-feature`)
4. Make changes and add them (`git add .`)
5. Commit your changes (`git commit -m 'Add some feature'`)
6. Push to the branch (`git push origin my-new-feature`)
7. Create a new pull request

New controls must follow the template described in the [methodology](./document/Methodology.md#control-format). References must point to primary and verifiable sources, such as standards, regulators, official documentation, academic papers and conference talks.

# Project Team

## Project Leader

- [Juan Antonio Calles](https://x.com/jantonioCalles)

# Global References

* ["ENISA good practices for security of smart cars". European Union Agency for Cybersecurity (ENISA). 2019. ISBN 978-92-9204-317-9](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
* ["UN Regulation No. 155. Cyber security and cyber security management system". UNECE. 2021](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-155-cyber-security-and-cyber-security)
* ["UN Regulation No. 156. Software update and software update management system". UNECE. 2021](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-156-software-update-and-software-update)
* ["ISO/SAE 21434:2021 Road vehicles. Cybersecurity engineering". ISO](https://www.iso.org/standard/70918.html)
* ["Automotive Cybersecurity Best Practices". Automotive ISAC](https://automotiveisac.com/)
* ["CYRail Recommendations on cybersecurity of rail signalling and communication systems". CYRail Consortium. 2018. ISBN 978-2-7461-2747-0 (archived)](http://web.archive.org/web/20240614150331/https://cyrail.eu/IMG/pdf/final_recommendations_cyrail.pdf)
* ["Car Hacker's Handbook. A Guide for the Penetration Tester". Craig Smith. 2016. ISBN 1-59327-703-2](https://opengarages.org/handbook/ebook/)
* ["Hacking Connected Cars: Tactics, Techniques, and Procedures". Alissa Knight. 2020. ISBN 978-1-119-49173-6](https://www.wiley.com/en-es/shop/general-introductory-computer-science/hacking-connected-cars-tactics-techniques-and-procedures-p-9781119491736)
* ["Building your Car Hacking Labs & Car Hacking Community from Scratch". Jay Turla. Slideshare. 2019](https://www.slideshare.net/slideshow/building-your-car-hacking-labs-car-hacking-community-from-scratch/195823766)
* ["OWASP Mobile Application Security". OWASP](https://mas.owasp.org/)
* ["OWASP Web Security Testing Guide". OWASP](https://owasp.org/www-project-web-security-testing-guide/)
* ["Cybersecurity challenges in the uptake of artificial intelligence in autonomous driving". ENISA and JRC. 2021](https://www.enisa.europa.eu/publications/enisa-jrc-cybersecurity-challenges-in-the-uptake-of-artificial-intelligence-in-autonomous-driving)
* ["Uptane. Securing software updates for automobiles". Uptane](https://uptane.org/)
