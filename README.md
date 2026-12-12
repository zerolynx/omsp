# OMSP - Open Mobility Security Project
[![Creative Commons License](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/ "CC BY-SA 4.0")
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](https://github.com/zerolynx/omsp/issues)


![OMSP](./images/omsp.png)

## Abstract

OMSP (Open Mobility Security Project) is an open source project that defines a standard framework of technical controls to review the security of all kinds of vehicles. It was born as an internal project used by Zerolynx to assess the security of systems integrated in different vehicles, such as cars and trains. Inspired by the popular [OWASP WSTG](https://github.com/OWASP/wstg) project, we decided to release OMSP as an open project, so that the community can get involved, contribute its knowledge and experience, and help to improve the cybersecurity of our vehicles.

OMSP is not a high level generic guide, nor is it limited to the specific systems that have already been covered by other projects. OMSP aims to cover every technical test that can be performed on the systems and subsystems of a vehicle and its environment. In other words, OMSP aims to cover the entire threat landscape that could affect our vehicles.

OMSP is organized in control categories. Each category groups several controls, and each control contains test cases with their own identifier and expected result, so that assessments are repeatable and their results can be compared. OMSP is focused on cars, car sharing platforms, trains and charging infrastructure, connected or not, and we would like to extend it to other vehicles such as motorcycles, electric scooters or even aircraft.

The current version is 1.1. You can [read the document here on GitHub](./document/), starting with the [testing methodology](./document/Methodology.md), or use the [checklist](./document/Checklist.md) during an assessment.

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

![CMAC](./images/cmac.png)

The Cyber Mobility Attack Chain is complemented with categories that do not affect the vehicle directly but are relevant to its security, such as the environments where on board software is developed and tested, and the electric charging infrastructure.

## What is new in version 1.1

* A [testing methodology](./document/Methodology.md) with scoping, safety rules of engagement, attack vectors, vehicle states and a rating scheme aligned with ISO/SAE 21434.
* A common template for every control, with test objectives, numbered test cases with their expected result, and remediation.
* Twelve new controls for over the air updates, telematics back ends, V2X, diagnostic protocols, automotive Ethernet, digital keys and ultra wideband, debug interfaces and firmware protection, charging back ends, fleet management platforms, personal data, features on demand and the software supply chain.
* A [checklist](./document/Checklist.md) with every test case.
* Updated references to UN Regulations No. 155 and 156, ISO 15118-20, OCPP 2.0.1, the OWASP MASTG and other current standards, and fixed broken links.

See the [changelog](./CHANGELOG.md) for details.

# Contributing

1. [Fork it](https://github.com/zerolynx/omsp/fork)
2. Download your fork to your PC (`git clone https://github.com/your_username/omsp && cd omsp`)
3. Create your feature branch (`git checkout -b my-new-feature`)
4. Make changes and add them (`git add .`)
5. Commit your changes (`git commit -m 'Add some feature'`)
6. Push to the branch (`git push origin my-new-feature`)
7. Create a new pull request

New controls must follow the template described in the [methodology](./document/Methodology.md#control-format).

# Project Team

## Project Leaders

- [Juan Antonio Calles](https://x.com/jantonioCalles)
- [Luis Vázquez](https://x.com/macgruap)
- [Francisco Palma](https://x.com/1c3t0rm)
- [Martín Puga](https://www.linkedin.com/in/mpegea)

## Contributors, Editors and Translators

- [Mercedes Muñoz](https://x.com/mikiminoru)
- [Jesús Alcalde](https://x.com/jalcaldea)
- [Jorge Escabias](https://x.com/MrSquid25)
- [Yevheniy Kushch](https://x.com/YevKushch)
- [David Jiménez](https://x.com/djimenezco)
- [José Hermoso](https://x.com/_f1lth_)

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
