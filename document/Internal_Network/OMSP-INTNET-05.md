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

![Network ports of a car and a train](../../images/cartrainports.jpg)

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
* Forged commands on links between the vehicles of a train, such as radio links that carry brake commands, when they are only protected by checksums.
* Changes to network devices that go unnoticed because their events are not logged or collected.

## Case Studies

* **Gateway firmware signature bypass (2023).** At Pwn2Own Vancouver 2023, researchers attacked the gateway of a Tesla Model 3 with a time of check to time of use flaw. The advisory explains that improper error handling during the firmware update process let an attacker who already controlled the infotainment system run code on the gateway, and that the flaw was fixed in firmware 2023.12. Test case [OMSP-INTNET-05.5](#omsp-intnet-055-firmware-and-secure-update) checks that a gateway only installs verified images, including when the update process fails halfway.
* **Web management flaws in railway Ethernet routers (2023).** Moxa published an advisory for its ToughNet TN-5900 routers, designed for rolling stock backbone networks, and its TN-4900 series, with several web server vulnerabilities caused by insufficient input validation, including weak protection of the authentication against brute force. Exploitation could lead to denial of service, code execution and privilege escalation, and fixed firmware versions were released. Test cases [OMSP-INTNET-05.1](#omsp-intnet-051-management-interfaces) and [OMSP-INTNET-05.5](#omsp-intnet-055-firmware-and-secure-update) would detect the exposed interface and the outdated firmware.
* **Unauthenticated end of train radio link (2025).** CISA warned that the remote linking protocol between the head of train and end of train devices, deployed in the United States by several manufacturers, only relies on a BCH checksum, so packets can be created with a software defined radio and brake commands sent to the end of train device. The impact ranges from a sudden stop of the train to brake failure, and the Association of American Railroads is pursuing replacement equipment and protocols. Test case [OMSP-INTNET-05.7](#omsp-intnet-057-links-between-the-vehicles-of-a-train) checks that links between the vehicles of a train authenticate their peers and commands.

## Test Objectives

* Identify the switches, routers and gateways of the vehicle, their firmware and their management interfaces.
* Determine whether management interfaces require authentication and use secure protocols.
* Determine whether unused ports are disabled and only legitimate devices can connect to the network.
* Determine whether segments of different criticality are separated and filtered.
* Determine whether the network resists loops and traffic storms.
* Determine whether links between the vehicles of a train are authenticated, and whether network devices log security relevant events.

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

**Example.** A consist switch that offers HTTP management on every VLAN, including the passenger information VLAN, with the default account of the vendor enabled and no limit on failed logins, fails. The same switch offering only HTTPS and SSH on the management VLAN, with accounts unique to the fleet and a lockout after failed attempts, passes.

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

**Example.** A laptop connected to a free port of a consist switch receives an address in the train control VLAN by DHCP and can open a connection to the vehicle control unit. The result is Fail.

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

**Example.** A table with the columns device, installed firmware, latest firmware, applicable vulnerabilities, signed images and result with a modified image. A gateway that rejects an unsigned image but ends up running a modified one when an error interrupts the update is a finding.

**Expected result.** Firmware is up to date, unsigned or modified images are rejected, also when the update process fails or is interrupted, and configuration files cannot be replaced without authentication.

### OMSP-INTNET-05.6 Loop and storm protection

**Level.** L2

On a bench or a train out of service, check whether the switches limit broadcast, multicast and unknown unicast traffic, protect against loops in ring or redundant topologies, and keep control traffic flowing when another segment is flooded.

**Evidence.** Switch configuration and the latency and loss of control traffic measured during the test.

**Expected result.** Storm control, loop protection and traffic priorities keep control traffic within its timing requirements, and the event is logged.

### OMSP-INTNET-05.7 Links between the vehicles of a train

**Level.** L2

Identify the communication links between the vehicles or consists of the train and with the devices at its ends, such as the Ethernet train backbone and its inauguration, wireless links between consists and radio links between the head and the end of the train. Check whether the nodes authenticate each other and the commands they exchange, and, on a bench or a train out of service, whether an unknown node can take part in the inauguration or send commands.

**Evidence.** List of links with protocol, authentication and integrity protection and the commands they carry, and the result of the unknown node test.

**Example.** A table with the columns link, protocol, protection, commands carried and result. A radio link between the head and the end of the train that carries brake commands and is only protected by a checksum is recorded as a finding, even if the checksum was designed for transmission errors and not for security.

**Expected result.** Links that carry control or brake commands authenticate their peers and messages with cryptographic keys, unknown nodes cannot join the inauguration or send commands, and anomalies are reported to the driver and logged.

### OMSP-INTNET-05.8 Event logging of network devices

**Level.** L2

Check whether switches, routers and gateways log logins, configuration changes, firmware updates, link changes, new MAC addresses, and storm and loop events, whether their clocks are synchronized, and whether the logs are sent to a central collector of the vehicle or the operator and protected against modification.

**Evidence.** Log configuration of each device and the entries generated by the tests of this control.

**Example.** A sanitized extract of the log of a consist switch during the tests. The test passes when every event of the test appears with the right time and also reaches the central collector.

```text
2026-05-20T08:14:03Z ecn-sw-car2 auth login_failed user=admin src=10.20.0.15 via=https
2026-05-20T08:16:40Z ecn-sw-car2 port link_up port=7 vlan=30 new_mac=02:00:5e:10:00:01
2026-05-20T08:17:12Z ecn-sw-car2 storm broadcast_limit_exceeded port=7 action=drop
```

**Expected result.** Security relevant events of every network device are logged with synchronized time, sent to a central collector and protected against modification, in line with the audit requirements of IEC 62443-3-3.

## Remediation

* Disable management interfaces or restrict them to a management network, with unique credentials and encrypted protocols.
* Disable unused ports and authenticate devices with IEEE 802.1X or MACsec where the equipment supports it.
* Segment networks by criticality and filter traffic between segments with an allow list.
* Keep firmware updated and accept only signed firmware and authenticated configuration changes.
* Configure storm control, loop protection and traffic priorities so that control traffic is not affected by other segments.
* Verify firmware images before and after every step of the update process, so that an interrupted or failed update never leaves an unverified image active.
* Authenticate the nodes and the messages of links between the vehicles of a train, and replace checksums with cryptographic protection on links that carry commands.
* Log security relevant events of network devices with synchronized time and send them to a central collector.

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
* ["Pwn2Own Vancouver 2023. Day One Results". Zero Day Initiative. 2023](https://www.zerodayinitiative.com/blog/2023/3/22/pwn2own-vancouver-2023-day-one-results)
* ["Tesla Model 3 Gateway Firmware Signature Validation Bypass Vulnerability. ZDI-23-972, CVE-2023-32156". Zero Day Initiative. 2023](https://www.zerodayinitiative.com/advisories/ZDI-23-972/)
* ["TN-5900 and TN-4900 Series Web Server Multiple Vulnerabilities. MPSA-230402". Moxa. 2023](https://www.moxa.com/en/support/product-support/security-advisory/mpsa-230402-tn-5900-and-tn-4900-series-web-server-multiple-vulnerabilities)
* ["End-of-Train and Head-of-Train Remote Linking Protocol. ICSA-25-191-10". CISA. 2025](https://www.cisa.gov/news-events/ics-advisories/icsa-25-191-10)
* ["IEEE 802.1X-2020 Port-Based Network Access Control". IEEE](https://standards.ieee.org/ieee/802.1X/7345/)
* ["IEEE 802.1AE-2018 MAC Security (MACsec)". IEEE](https://standards.ieee.org/ieee/802.1AE/7154/)
