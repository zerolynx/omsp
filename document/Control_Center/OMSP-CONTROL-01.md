# [OMSP-CONTROL-01] Distributed control core

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical, Remote |
| Vehicle state | Stationary |
| Typical impact | Safety, Operational, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.6, 4.3.7 |

## Summary

In a distributed architecture, the functions of the vehicle are spread across many specialized control units (ECUs), often several dozen and more than a hundred in premium models, grouped by domain (powertrain, chassis, body, driver assistance, infotainment) and connected through CAN, CAN FD, LIN, FlexRay and automotive Ethernet to a central gateway. Most of these units are built around a microcontroller that runs AUTOSAR Classic or bare metal firmware with a real time operating system, written in languages such as C. They have no users, shells or network services, and they are reached through the buses and the diagnostic protocols covered in [OMSP-INTNET](../Internal_Network/README.md). A few units run full operating systems with IP networking, user accounts and processes, such as the infotainment head unit (Linux, Android Automotive OS or QNX), the telematics control unit, sometimes the gateway, and the driver assistance controllers. Car sharing kits are covered in [OMSP-SHARE](../Car_Sharing_Systems/README.md).

![OMSP](../../images/ecu.jpeg "")

Example of an ECU from the VAG group.

Trains follow the same pattern at a larger scale. The Train Control and Management System (TCMS) runs on vehicle control units, door and brake controllers, traction controllers and auxiliary systems, on Linux, Windows or real time operating systems, together with the driver's displays, the on board signalling computer (for example the European Vital Computer of ETCS), event recorders and maintenance computers, all connected through the train communication network.

The units with full operating systems are usually the ones with external interfaces (cellular, Wi-Fi, Bluetooth, USB), and they are the first step of most published remote attacks. In the 2015 research on the Jeep Cherokee, the researchers reached a service of the head unit over the cellular network, then reprogrammed the CAN controller of the same unit to send arbitrary messages to the vehicle buses. The figure shows this lateral movement chain and the test cases that verify each step.

```mermaid
flowchart LR
    EXT["External interface<br/>cellular, Wi-Fi, Bluetooth, USB"] --> SVC["Exposed service on the head unit<br/>or telematics unit<br/>CONTROL-01.2"]
    SVC --> PRIV["Privilege escalation<br/>inside the unit<br/>CONTROL-01.3"]
    PRIV --> NETC["Network or CAN controller<br/>of the same unit"]
    NETC --> GW["Central gateway<br/>CONTROL-01.4"]
    GW --> SAFE["Safety relevant ECUs<br/>powertrain, chassis, braking"]
```

## Threats

* Remote code execution on a unit with external interfaces through an exposed or vulnerable service.
* Escalation to administrative privileges, which gives control of the network interfaces of the unit and often of a CAN controller.
* Reprogramming of a coprocessor or network controller of the same unit to send arbitrary messages to the vehicle buses.
* Lateral movement to safety relevant domains through a gateway that does not filter traffic.
* Access to personal data, keys and credentials stored in the unit.

## Test Objectives

* Build an inventory of the control units, their operating systems, software versions and the networks they belong to.
* Identify the network services exposed by each unit and their vulnerabilities.
* Determine whether a compromised process can obtain administrative rights inside the unit.
* Determine whether compromising one unit allows moving to others, especially to safety relevant units.

## Before You Start

* **Access.** A test vehicle or a bench with the units in scope. Where agreed with the client, a shell or debug access on the units with full operating systems, so that tests 01.3 and 01.4 can start from an assumed compromise instead of depending on finding an exploit.
* **Information.** Architecture documentation, the list of units with their suppliers and software versions, the software bill of materials, and the gateway routing policy.
* **Equipment.** Automotive Ethernet media converters, CAN interfaces, USB Ethernet adapters, and Wi-Fi and Bluetooth adapters.
* **Safety.** Lateral movement tests can send messages to safety relevant domains. Run them on a bench, a hardware in the loop setup or a stationary and secured vehicle, and never send messages that can move the vehicle without agreement.

## How to Test

### OMSP-CONTROL-01.1 Inventory

**Level.** L2

With the documentation of the client and the diagnostic interfaces, list every control unit, its hardware and software version, its operating system and its network connections.

**Evidence.** Table of units with part numbers, software versions, operating systems and networks.

**Expected result.** The inventory matches the documentation and there are no undocumented units, connections or software versions.

### OMSP-CONTROL-01.2 Exposed services

**Level.** L2

On units with IP networking, enumerate open ports and services on every interface (automotive Ethernet, Wi-Fi, cellular, USB networking, Bluetooth networking, internal interfaces between processors), and analyze them for known vulnerabilities, weak authentication and debug services left enabled, such as remote shells, debuggers, Android debugging or development message buses.

**Evidence.** List of services per interface, with port, version, authentication and the vulnerabilities identified.

**Expected result.** Only the services required for operation are listening, they require authentication, they are not reachable from external networks, and no debug service is enabled in production.

### OMSP-CONTROL-01.3 Privilege separation inside the unit

**Level.** L3

With code execution on a unit, obtained through a vulnerability or provided by the client, check whether processes run with least privilege, whether mandatory access control (SELinux, AppArmor, QNX security policies) is enforced, whether the file system and kernel are hardened, and whether a local user can obtain administrative rights or reprogram another processor of the unit.

**Evidence.** Process list with users and privileges, the access control policy, kernel and file system configuration, and the privilege escalation paths found.

**Expected result.** Services run with dedicated low privilege accounts inside sandboxes, mandatory access control is enforced, and a compromised service cannot obtain administrative rights or reprogram other processors.

### OMSP-CONTROL-01.4 Lateral movement

**Level.** L2

From a compromised unit, check which other units and networks are reachable and whether the central gateway filters traffic between domains, including diagnostic requests and messages addressed to safety relevant units.

**Evidence.** Reachability matrix from the compromised unit and the messages forwarded or blocked by the gateway.

**Expected result.** Units that face external interfaces (infotainment, telematics) cannot send arbitrary messages to safety relevant domains (powertrain, chassis, braking), and the attempts are detected.

### OMSP-CONTROL-01.5 Known vulnerabilities in software components

**Level.** L2

From the software bill of materials or from the firmware images, identify the third party components of each unit with a full operating system (kernel, libraries, Bluetooth and Wi-Fi stacks, cellular modem firmware, browsers) and compare their versions with known vulnerabilities and with the update policy of the manufacturer.

**Evidence.** List of components with versions, the applicable vulnerabilities and their status.

**Expected result.** Components are supported and up to date, known exploitable vulnerabilities are fixed or mitigated, and the manufacturer monitors new vulnerabilities as required by UN Regulation No. 155.

### OMSP-CONTROL-01.6 Exploit mitigations

**Level.** L3

Check whether the binaries and the kernel of the units with full operating systems are built with exploit mitigations (non executable memory, address space layout randomization, stack protection, relocation read only, control flow integrity where available), and whether microcontroller firmware uses the memory protection unit to separate tasks.

**Evidence.** Mitigation report per binary and the kernel configuration.

**Expected result.** Exploit mitigations are enabled for every network facing binary and for the kernel, and microcontroller firmware separates critical tasks.

## Remediation

* Remove unnecessary services and debug features from production builds, and bind internal services to internal interfaces.
* Run services with least privilege, enforce mandatory access control and harden the operating systems of the control units.
* Segment the internal network by criticality and filter traffic at the gateway with an allow list.
* Maintain a software bill of materials per unit, monitor vulnerabilities and deliver fixes over the air.
* Build software with exploit mitigations enabled.

## Tools

* [Nmap](https://nmap.org/), for network discovery and service enumeration.
* [Wireshark](https://www.wireshark.org/), to analyze the traffic between units.
* [checksec](https://github.com/slimm609/checksec), to check the exploit mitigations of binaries and kernels.
* [PEASS-ng](https://github.com/peass-ng/PEASS-ng), scripts that list local privilege escalation paths on Linux based units.
* [Syft](https://github.com/anchore/syft), to generate a software bill of materials from a firmware file system.
* [CVE Binary Tool](https://github.com/ossf/cve-bin-tool), to find known vulnerabilities in binaries and software bills of materials.

## References

* ["Security Improvements in Connected Cars". Xinju Ji and Hanwi Cheng. Chalmers University of Technology and University of Gothenburg. 2019](https://hdl.handle.net/20.500.12380/300694)
* "CLC/TS 50701:2023 Railway applications. Cybersecurity". CENELEC.
* ["Comprehensive Experimental Analyses of Automotive Attack Surfaces". Stephen Checkoway and others. USENIX Security Symposium. 2011](https://www.usenix.org/conference/usenix-security-11/comprehensive-experimental-analyses-automotive-attack-surfaces)
* ["Remote Exploitation of an Unaltered Passenger Vehicle". Charlie Miller and Chris Valasek. 2015](https://illmatics.com/Remote%20Car%20Hacking.pdf)
* ["Experimental Security Assessment of BMW Cars: A Summary Report". Tencent Keen Security Lab. 2018](https://keenlab.tencent.com/en/whitepapers/Experimental_Security_Assessment_of_BMW_Cars_by_KeenLab.pdf)
* ["Tencent Security Keen Lab: Experimental Security Assessment of Mercedes-Benz Cars". Tencent Keen Security Lab. 2021](https://keenlab.tencent.com/en/2021/05/12/Tencent-Security-Keen-Lab-Experimental-Security-Assessment-on-Mercedes-Benz-Cars/)
* ["A closer look at the Mercedes-Benz infotainment system security". Kaspersky Securelist. 2025](https://securelist.com/mercedes-benz-head-unit-security-research/115218/)
* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
