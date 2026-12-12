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
    PRIV --> NETC["Vehicle interface processor<br/>or CAN controller of the same unit<br/>CONTROL-01.7"]
    NETC --> GW["Central gateway<br/>CONTROL-01.4"]
    GW --> SAFE["Safety relevant ECUs<br/>powertrain, chassis, braking"]
```

## Threats

* Remote code execution on a unit with external interfaces through an exposed or vulnerable service.
* Escalation to administrative privileges, which gives control of the network interfaces of the unit and often of a CAN controller.
* Reprogramming of a coprocessor or network controller of the same unit to send arbitrary messages to the vehicle buses.
* Lateral movement to safety relevant domains through a gateway that does not filter traffic.
* Access to personal data, keys and credentials stored in the unit.
* Code execution through USB devices, media files or update packages that the head unit parses automatically.

## Case Studies

* **USB reachable flaws in a premium head unit (2025).** Kaspersky analyzed the first generation of the Mercedes-Benz MBUX head unit and reported thirteen CVEs, among them memory corruption in file decoding reachable through a USB service available to any user, a command injection, and a local privilege escalation through an outdated Polkit component. The attacks required physical access to the vehicle or the unit. Test cases [OMSP-CONTROL-01.2](#omsp-control-012-exposed-services), [OMSP-CONTROL-01.3](#omsp-control-013-privilege-separation-inside-the-unit), [OMSP-CONTROL-01.5](#omsp-control-015-known-vulnerabilities-in-software-components) and [OMSP-CONTROL-01.8](#omsp-control-018-usb-and-local-media-interfaces) would detect the exposed parsers and the outdated component.
* **Unsigned firmware on the CAN microcontroller of a head unit (2024).** The Zero Day Initiative disclosed vulnerabilities in the Mazda Connect unit of several models, including the Mazda 3 of model years 2014 to 2021, in which a crafted USB device could run commands as root through the software update handler. The separate microcontroller that connects the unit to the CAN and LIN buses accepted unsigned code, so the compromise could reach the vehicle buses, and the flaws were still unpatched when they were published. Test cases [OMSP-CONTROL-01.7](#omsp-control-017-vehicle-interface-processor) and [OMSP-CONTROL-01.8](#omsp-control-018-usb-and-local-media-interfaces) target both weaknesses.
* **From Bluetooth to the vehicle buses (2025).** In the attack chain against a 2020 Nissan Leaf presented at Black Hat Asia, the researchers found head unit binaries without stack canaries and no signature verification of kernel modules, then exploited a stack overflow in the vehicle interface microcontroller to send arbitrary CAN messages, and identified improper traffic filtering between the infotainment bus and other buses. Test cases [OMSP-CONTROL-01.4](#omsp-control-014-lateral-movement), [OMSP-CONTROL-01.6](#omsp-control-016-exploit-mitigations) and [OMSP-CONTROL-01.7](#omsp-control-017-vehicle-interface-processor) cover each step.

## Test Objectives

* Build an inventory of the control units, their operating systems, software versions and the networks they belong to.
* Identify the network services exposed by each unit and their vulnerabilities.
* Determine whether a compromised process can obtain administrative rights inside the unit.
* Determine whether compromising one unit allows moving to others, especially to safety relevant units.
* Determine whether the processor that connects a unit to the vehicle buses is a real security boundary, and whether USB and local media are handled safely.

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

**Example.** A table with the columns unit, supplier, part number, hardware version, software version, operating system and networks. A telematics unit that reports a software version missing from the documentation, or a unit that answers on the body bus but is not in the architecture, is recorded as a finding.

**Expected result.** The inventory matches the documentation and there are no undocumented units, connections or software versions.

### OMSP-CONTROL-01.2 Exposed services

**Level.** L2

On units with IP networking, enumerate open ports and services on every interface (automotive Ethernet, Wi-Fi, cellular, USB networking, Bluetooth networking, internal interfaces between processors), and analyze them for known vulnerabilities, weak authentication and debug services left enabled, such as remote shells, debuggers, Android debugging or development message buses.

**Evidence.** List of services per interface, with port, version, authentication and the vulnerabilities identified.

**Example.** An extract of the service list. The last two rows are findings, because they are debug services that should not exist in a production build.

```text
Unit         Interface           Port       Service                 Authentication   Assessment
Head unit    Wi-Fi hotspot       53 udp     DNS                     None             Expected
Head unit    USB Ethernet        22 tcp     SSH                     Password         Finding
Telematics   Internal Ethernet   5555 tcp   Android debug bridge    None             Finding
```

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

**Example.** A matrix with the compromised unit in each row, the target domains in the columns, and in each cell the identifiers and diagnostic requests that were forwarded. A row in which the infotainment unit reaches the chassis bus with diagnostic requests outside the gateway policy fails, even if periodic chassis messages are correctly blocked.

**Expected result.** Units that face external interfaces (infotainment, telematics) cannot send arbitrary messages to safety relevant domains (powertrain, chassis, braking), and the attempts are detected.

### OMSP-CONTROL-01.5 Known vulnerabilities in software components

**Level.** L2

From the software bill of materials or from the firmware images, identify the third party components of each unit with a full operating system (kernel, libraries, Bluetooth and Wi-Fi stacks, cellular modem firmware, browsers) and compare their versions with known vulnerabilities and with the update policy of the manufacturer.

**Evidence.** List of components with versions, the applicable vulnerabilities and their status.

**Example.** A head unit that ships a policy toolkit version affected by a local privilege escalation that was published and fixed years before the software release is a finding, even if no remote path to it is known, because it turns any code execution into administrative rights.

**Expected result.** Components are supported and up to date, known exploitable vulnerabilities are fixed or mitigated, and the manufacturer monitors new vulnerabilities as required by UN Regulation No. 155.

### OMSP-CONTROL-01.6 Exploit mitigations

**Level.** L3

Check whether the binaries and the kernel of the units with full operating systems are built with exploit mitigations (non executable memory, address space layout randomization, stack protection, relocation read only, control flow integrity where available), and whether microcontroller firmware uses the memory protection unit to separate tasks.

**Evidence.** Mitigation report per binary and the kernel configuration.

**Expected result.** Exploit mitigations are enabled for every network facing binary and for the kernel, and microcontroller firmware separates critical tasks.

### OMSP-CONTROL-01.7 Vehicle interface processor

**Level.** L3

Many head units and telematics units combine an application processor with a full operating system and a separate microcontroller that connects the unit to the CAN and LIN buses. Check how both processors communicate, which commands the application processor can send, whether the microcontroller transmits only an allow list of identifiers on the vehicle buses, whether it verifies the signature of its own firmware updates, and whether it handles malformed messages from the application processor safely.

**Evidence.** Description of the channel between the processors, the list of commands and transmit identifiers allowed, the way updates of the microcontroller are verified, and the results of malformed message tests on a bench.

**Example.** An interface microcontroller that accepts a firmware image from the application processor after checking only a CRC fails, because administrative rights on the application processor then become unrestricted access to the vehicle buses.

**Expected result.** The interface microcontroller only runs firmware signed by the manufacturer and verified by itself, transmits only the identifiers that its function needs, validates every message from the application processor, and is treated as a security boundary in the architecture.

### OMSP-CONTROL-01.8 USB and local media interfaces

**Level.** L2

Check which USB device classes the units accept (mass storage, media players, network adapters, human interface devices, phone projection), which files and metadata they parse automatically (media, playlists, voice tags, databases, update packages), whether update packages from USB are verified before their content is parsed, and whether the parsers run in a sandbox with low privileges.

**Evidence.** List of accepted device classes, the file types processed automatically with the process and privileges that handle them, and the reaction of the unit to malformed files and unsigned update packages on a bench.

**Example.** A table with the columns device class, accepted, handling process, privileges and notes. A USB network adapter that brings up an interface with a login service, or a file name that reaches a shell command in the update handler, is a finding.

**Expected result.** Only the device classes that the vehicle needs are accepted, update packages are verified before any content is parsed, parsers run in a sandbox with minimal privileges, and USB networking is disabled in production.

## Remediation

* Remove unnecessary services and debug features from production builds, and bind internal services to internal interfaces.
* Run services with least privilege, enforce mandatory access control and harden the operating systems of the control units.
* Segment the internal network by criticality and filter traffic at the gateway with an allow list.
* Maintain a software bill of materials per unit, monitor vulnerabilities and deliver fixes over the air.
* Build software with exploit mitigations enabled.
* Make the vehicle interface microcontroller verify the signature of its own firmware and transmit only an allow list of identifiers, so that a compromise of the application processor does not give free access to the buses.
* Limit the USB device classes accepted, verify update packages before parsing them, and run media and file parsers in a sandbox.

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
* ["Multiple Vulnerabilities in the Mazda In-Vehicle Infotainment (IVI) System". Dmitry Janushkevich, Zero Day Initiative. 2024](https://www.zerodayinitiative.com/blog/2024/11/7/multiple-vulnerabilities-in-the-mazda-in-vehicle-infotainment-ivi-system)
* ["Remote Exploitation of Nissan Leaf: Controlling Critical Body Elements from the Internet". Mikhail Evdokimov and Radu Motspan, PCAutomotive. Black Hat Asia. 2025](https://i.blackhat.com/Asia-25/Asia-25-Evdokimov-Remote-Exploitation-of-Nissan-Leaf.pdf)
* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
