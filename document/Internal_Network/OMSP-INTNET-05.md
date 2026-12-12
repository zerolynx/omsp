# [OMSP-INTNET-05] Network electronics

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Trains |
| Attack vector | Physical |
| Vehicle state | Stationary |
| Typical impact | Safety, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary

Like any computer network, vehicle networks need switching and routing devices to connect their elements (control units, sensors, actuators, displays). In trains these devices are very similar to those of an industrial IT network. The Train Communication Network defined in IEC 61375 uses an Ethernet Train Backbone (ETB) that links the consists of the train through Ethernet train backbone nodes (ETBN), and an Ethernet Consist Network (ECN) of managed industrial switches inside each consist, while older fleets use the Wire Train Bus (WTB) and the Multifunction Vehicle Bus (MVB). The same switches often carry the Train Control and Management System (TCMS), CCTV, passenger information and passenger Wi-Fi in separate VLANs, and a mobile communication gateway connects the train to the ground. These switches have management interfaces (web, SSH, SNMP, serial console) and use rugged M12 connectors instead of RJ45, so adapters are needed to connect to them.

![OMSP](../../images/cartrainports.png)

In cars, the network electronics are usually integrated in control units. Automotive Ethernet switch chips sit inside the central gateway, the zonal controllers and the central computers, and are configured by the microcontroller of the unit at start up, with static tables for ports, VLANs, MAC addresses and traffic classes, and sometimes per stream filtering and policing (IEEE 802.1Qci). CAN gateways and zonal controllers route signals between buses. They rarely have a web interface, but development builds can leave serial consoles, switch management over SPI or MDIO, port mirroring or a management processor with SSH or Telnet enabled.

The figure shows a simplified train network and the segments that must be separated.

```mermaid
flowchart TB
    subgraph C1["Consist 1"]
        TBN1["Train backbone node"] --- SW1["Consist switch, ECN"]
        SW1 --- TCMS1["TCMS and<br/>traction control"]
        SW1 --- CCTV1["CCTV and passenger<br/>information"]
        SW1 --- WIFI1["Passenger Wi-Fi<br/>access points"]
    end
    subgraph C2["Consist 2"]
        TBN2["Train backbone node"] --- SW2["Consist switch, ECN"]
        SW2 --- TCMS2["TCMS and brakes"]
    end
    TBN1 -- "Ethernet train backbone" --- TBN2
    SW1 --- MCG["Mobile communication<br/>gateway to the ground"]
```

A compromised switch or gateway gives an attacker a man in the middle position and can undo the segmentation of the whole vehicle, so these devices must be treated as critical assets even when they look like simple infrastructure.

## Threats

* Access to management interfaces with default or shared credentials, allowing changes to VLANs, port mirroring, filtering or firmware.
* Man in the middle position after compromising a switch or a gateway, bypassing segmentation.
* Connection of a rogue device to a free port or in place of a legitimate device.
* Denial of service through misconfiguration, network loops or flooding of the backbone, which can stop control functions.
* Movement from passenger networks (Wi-Fi, passenger information) to train control networks through shared switches.

## Test Objectives

* Identify the switches, routers and gateways of the vehicle, their firmware and their management interfaces.
* Determine whether management interfaces require authentication and use secure protocols.
* Determine whether unused ports are disabled and only legitimate devices can connect to the network.
* Determine whether segments of different criticality are separated and filtered.
* Determine whether the network resists loops and traffic storms.

## Before You Start

* **Access.** A train in the depot, or a vehicle or bench with the network equipment in scope, and the keys of the cabinets.
* **Information.** Network diagrams, the VLAN plan, switch configurations and the inventory of network devices with their firmware versions.
* **Equipment.** A laptop with Ethernet ports, M12 to RJ45 adapters, an automotive Ethernet media converter, and a USB to UART adapter for serial consoles.
* **Safety.** Do not change the configuration of equipment in service. Loops and traffic storms can stop TCMS or vehicle functions, so run those tests only on a bench or a train out of service, with the agreement of the operator.

## How to Test

### OMSP-INTNET-05.1 Management interfaces

**Level.** L2

Identify the management interfaces of each device (SSH, Telnet, HTTP, SNMP, serial console, switch management over SPI or MDIO in automotive units) and check their authentication, the protocols and versions used, and the networks from which they can be reached.

**Evidence.** List of management interfaces per device, with protocol, version, authentication method and reachable networks.

**Expected result.** Management requires unique strong credentials, uses encrypted protocols (SSH, HTTPS, SNMPv3), and is only reachable from a dedicated management network or not at all. Automotive units do not expose switch management in production.

### OMSP-INTNET-05.2 Unused ports

**Level.** L1

Check whether physically accessible ports that are not in use are disabled, both physically (blanking plugs, no connector) and in the configuration.

**Evidence.** Photographs of the ports and the link status observed when a test device is connected to each one.

**Expected result.** Unused ports are disabled in the configuration and, where possible, physically blocked.

### OMSP-INTNET-05.3 Device admission

**Level.** L2

Connect an unknown device to a free port, or in place of a disconnected device, and check whether it gets network access.

**Evidence.** Addresses, VLANs and services the test device could reach from each port.

**Expected result.** Only authorized devices are admitted, for example with static port configuration, IEEE 802.1X authentication or MACsec.

### OMSP-INTNET-05.4 Segmentation

**Level.** L2

Review the VLAN configuration and the filtering between segments of different criticality, and verify from each segment that traffic to the other segments is blocked unless it is documented.

**Evidence.** VLAN plan, filtering rules and the results of reachability tests between segments.

**Expected result.** Segments are separated as documented, and traffic between them is filtered with an allow list.

### OMSP-INTNET-05.5 Firmware and secure update

**Level.** L2

Identify the firmware version of each network device, compare it with known vulnerabilities, and check whether firmware and configuration updates are signed and verified before being installed.

**Evidence.** Firmware versions, the list of applicable vulnerabilities and the result of installing a modified or unsigned image on a test device.

**Expected result.** Firmware is up to date, unsigned or modified images are rejected, and configuration files cannot be replaced without authentication.

### OMSP-INTNET-05.6 Loop and storm protection

**Level.** L2

On a bench or a train out of service, check whether the switches limit broadcast, multicast and unknown unicast traffic, protect against loops in ring or redundant topologies, and keep control traffic flowing when another segment is flooded.

**Evidence.** Switch configuration and the latency and loss of control traffic measured during the test.

**Expected result.** Storm control, loop protection and traffic priorities keep control traffic within its timing requirements, and the event is logged.

## Remediation

* Disable management interfaces or restrict them to a management network, with unique credentials and encrypted protocols.
* Disable unused ports and authenticate devices with IEEE 802.1X or MACsec where the equipment supports it.
* Segment networks by criticality and filter traffic between segments with an allow list.
* Keep firmware updated and accept only signed firmware and authenticated configuration changes.
* Configure storm control, loop protection and traffic priorities so that control traffic is not affected by other segments.

## Tools

* [Nmap](https://nmap.org/), for host discovery and service enumeration.
* [Wireshark](https://www.wireshark.org/), to analyze VLAN tags, discovery protocols and management traffic.
* [ssh-audit](https://github.com/jtesta/ssh-audit), to check the configuration of SSH management interfaces.
* [Net-SNMP](http://www.net-snmp.org/), to check SNMP versions and community strings.

## References

* "CLC/TS 50701:2023 Railway applications. Cybersecurity". CENELEC.
* "IEC 61375-2-5 Electronic railway equipment. Train communication network (TCN). Part 2-5, Ethernet train backbone". IEC.
* "IEC 61375-3-4 Electronic railway equipment. Train communication network (TCN). Part 3-4, Ethernet consist network (ECN)". IEC.
* "IEC 62443-3-3 Industrial communication networks. Network and system security. Part 3-3, System security requirements and security levels". IEC.
* ["Railway Cybersecurity". ENISA. 2020](https://www.enisa.europa.eu/publications/railway-cybersecurity)
* ["Guide to Operational Technology (OT) Security". NIST SP 800-82 Rev. 3. NIST. 2023](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
* ["IEEE 802.1X-2020 Port-Based Network Access Control". IEEE](https://standards.ieee.org/ieee/802.1X/7345/)
* ["IEEE 802.1AE-2018 MAC Security (MACsec)". IEEE](https://standards.ieee.org/ieee/802.1AE/7154/)
