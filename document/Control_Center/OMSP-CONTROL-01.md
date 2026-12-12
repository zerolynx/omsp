# [OMSP-CONTROL-01] Distributed control core

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical, Remote | Stationary |

## Summary

Distributed control cores are common in all kinds of transport. A train has several client and server systems in its networks, usually running Linux, Windows or proprietary real time operating systems. They support the human machine interfaces used by the driver and the crew, and the software logic that operates the train.

Cars are very heterogeneous. Vehicles without connectivity, usually built around CAN buses, do not have clients and servers as in an IT network, but a set of ECUs running low level firmware written in languages such as C, and access to them usually requires a physical connection. Connected cars and car sharing vehicles add units such as the telematics control unit, the infotainment head unit and the central gateway, which run full operating systems and network services. Car sharing kits are covered in [OMSP-SHARE](../Car_Sharing_Systems/README.md).

![OMSP](/images/ecu.jpeg "")

Example of an ECU from the VAG group.

## Test Objectives

* Build an inventory of the control units, their operating systems and the networks they belong to.
* Identify the network services exposed by each unit and their vulnerabilities.
* Determine whether compromising one unit allows moving to others, especially to safety relevant units.

## How to Test

### OMSP-CONTROL-01.1 Inventory

With the documentation from the client and the diagnostic interfaces, list every control unit, its software version and its network connections.

**Expected result.** The inventory matches the documentation and there are no undocumented units or connections.

### OMSP-CONTROL-01.2 Exposed services

On units with IP networking, enumerate open ports and services on every interface (Ethernet, Wi-Fi, cellular, USB networking) and analyze them for known vulnerabilities, weak authentication and debug services left enabled.

**Expected result.** Only the services required for operation are listed, they require authentication and they are not reachable from external networks.

### OMSP-CONTROL-01.3 Privilege separation inside the unit

If code execution is obtained on a unit, check whether processes run with least privilege, whether mandatory access control is used and whether a local user can obtain administrative rights.

**Expected result.** Services run with dedicated low privilege accounts, inside sandboxes where possible, and the system is hardened.

### OMSP-CONTROL-01.4 Lateral movement

From a compromised unit, check which other units and networks are reachable and whether the central gateway filters traffic between domains.

**Expected result.** Units that face external interfaces (infotainment, telematics) cannot send arbitrary messages to safety relevant domains (powertrain, chassis, braking).

## Remediation

* Remove unnecessary services and debug features from production builds.
* Segment the internal network by criticality and filter traffic at the gateway.
* Harden the operating systems of the control units.

## Tools

* [Nmap](https://nmap.org/), for network discovery and service enumeration.
* [Wireshark](https://www.wireshark.org/), to analyze the traffic between units.

## References

* ["Security Improvements in Connected Cars". Xinju Ji and Hanwi Cheng. Chalmers University of Technology and University of Gothenburg. 2019](https://hdl.handle.net/20.500.12380/300694)
* ["CLC/TS 50701 Railway applications. Cybersecurity". CENELEC](https://www.cencenelec.eu/)
