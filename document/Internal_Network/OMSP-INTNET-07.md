# [OMSP-INTNET-07] Automotive Ethernet

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars |
| Attack vector | Physical |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary

Newer vehicles use automotive Ethernet as the backbone between zonal controllers, domain controllers and central computers, and to connect cameras, radars, displays and the telematics unit. Automotive Ethernet uses single twisted pair physical layers that save weight and cost, such as 10BASE-T1S (IEEE 802.3cg), a multidrop bus that can replace CAN at the edge of the network, 100BASE-T1 (IEEE 802.3bw), 1000BASE-T1 (IEEE 802.3bp) and multi gigabit links (IEEE 802.3ch). Each link has a master and a slave PHY, and standard network adapters cannot connect to the cables directly, so testers need a media converter. Above the physical layer it carries VLAN tagged IP traffic, the service oriented middleware SOME/IP with its service discovery protocol (SOME/IP-SD), in some ADAS platforms DDS, diagnostics over IP (DoIP, see [OMSP-INTNET-06](./OMSP-INTNET-06.md)), audio and video streams (IEEE 1722), CAN frames tunneled between zones (IEEE 1722 control formats), and time synchronization with gPTP (IEEE 802.1AS), on which sensor fusion and some freshness values depend. Time sensitive networking features shape and police the traffic so that safety relevant streams meet their deadlines.

Because it is IP based, many attacks known from IT networks apply. SOME/IP has no built in authentication. Any node on a segment can announce that it offers a service or subscribe to events, so an attacker who reaches the segment can impersonate a server or a client unless the switches restrict who may offer or consume each service. Links can be protected with MACsec (IEEE 802.1AE), which authenticates and optionally encrypts every frame between two neighboring devices and agrees keys with the MACsec Key Agreement protocol (MKA, IEEE 802.1X). End to end protection uses SecOC over SOME/IP, TLS or IPsec. Switches integrated in control units filter traffic by port, VLAN, MAC address and stream.

The figure shows a zonal architecture with an automotive Ethernet backbone.

```mermaid
flowchart LR
    CAM["Front camera<br/>and radar"] -- "1000BASE-T1" --> ZF["Front zonal controller"]
    ZF -- "Backbone<br/>MACsec" --> HPC["Central computer<br/>ADAS and vehicle functions"]
    ZR["Rear zonal controller"] -- "Backbone<br/>MACsec" --> HPC
    HPC --> IVI["Infotainment"]
    HPC --> TCU["Telematics unit"]
    ZF -- "10BASE-T1S or CAN FD" --> ACT["Lights, doors<br/>and front actuators"]
    ZR -- "10BASE-T1S or CAN FD" --> ACT2["Rear actuators"]
    HPC -. "gPTP time and<br/>SOME/IP service discovery" .- ZR
```

## Threats

* Impersonation of a service provider or client through SOME/IP service discovery, which feeds false data to safety relevant functions or calls methods without authorization.
* Insertion of a device in a link to read or modify traffic when links are not protected with MACsec.
* Manipulation of time synchronization, which disturbs sensor fusion and time based freshness values.
* Flooding of the backbone or of a sensor link to delay safety relevant traffic.
* Access to diagnostic or development services exposed on the Ethernet network.

## Test Objectives

* Identify the Ethernet segments, VLANs, units and protocols of the vehicle.
* Determine whether services, especially SOME/IP services, authenticate and authorize their clients and servers.
* Determine whether a device connected to a link can join the network.
* Determine whether switches enforce filtering and rate limits.
* Determine whether time synchronization can be manipulated.

## Before You Start

* **Access.** A bench with the central computer and zonal controllers, or a test vehicle, with access to the link connectors through a breakout harness.
* **Information.** The network topology, the VLAN plan, the switch configuration, the service definitions (ARXML or FIBEX files), the MACsec deployment and the gPTP configuration.
* **Equipment.** Media converters for each physical layer in use (10BASE-T1S, 100BASE-T1, 1000BASE-T1, multi gigabit) with a configurable master or slave role, a network tap for passive inline capture, and a Linux host with VLAN support.
* **Safety.** Inserting a device in a link interrupts it, and the vehicle may set faults or degrade driver assistance functions. Run active tests on a bench or a stationary vehicle, and run time manipulation and flooding tests only on a bench or a hardware in the loop setup.

## How to Test

### OMSP-INTNET-07.1 Topology

**Level.** L2

Using a media converter or a network tap, capture traffic on each accessible link and identify hosts, VLANs, protocols and streams.

**Evidence.** Captures per link and a table of hosts, VLANs and protocols observed.

**Expected result.** The topology matches the documentation, and links carrying safety relevant traffic are protected with MACsec.

### OMSP-INTNET-07.2 Service discovery

**Level.** L2

Identify the SOME/IP and other services offered on each segment, and check whether a test client can subscribe to events or call methods without authorization, and whether a test device can announce a service that is already offered by a legitimate unit.

**Evidence.** List of services with their identifiers and the result of the subscription, method call and service offer tests.

**Expected result.** Access to services is restricted by the switch configuration and, for sensitive services, by authentication. Offers from unauthorized devices are ignored.

### OMSP-INTNET-07.3 Device admission

**Level.** L2

Insert a device in a link and check whether it can communicate with other units, with and without the MAC address and VLAN of the legitimate device.

**Evidence.** Traffic sent and received by the inserted device and the reaction of the units.

**Expected result.** MACsec or the switch port configuration prevents unknown devices from communicating, and the event is detected.

### OMSP-INTNET-07.4 Time synchronization

**Level.** L2

On a bench, check whether a device can announce itself as the time master or send synchronization messages that change the time of other units, and whether time jumps are detected.

**Evidence.** gPTP messages sent and the time offsets observed in the receivers.

**Expected result.** Only the designated time master is accepted on each port, gPTP traffic is protected, and time jumps are detected and handled safely.

### OMSP-INTNET-07.5 Switch filtering and rate limiting

**Level.** L2

From an accessible port, send frames with other VLANs, unknown MAC addresses and high rates, and check whether the switch drops them and whether safety relevant streams keep their timing.

**Evidence.** Switch counters or captures on other ports, and latency of safety relevant streams during the test.

**Expected result.** The switch drops frames that do not match the port configuration, polices the traffic per stream, and safety relevant streams keep their deadlines.

### OMSP-INTNET-07.6 MACsec configuration

**Level.** L3

Review with the client the MACsec deployment. Check the cipher suites, whether frames are encrypted or only authenticated, how the connectivity association keys are provisioned and stored, whether keys are unique per vehicle, the replay protection window, and what the link does when the key agreement fails.

**Evidence.** MACsec and MKA configuration per link and the behavior observed when the key agreement is made to fail on a bench.

**Expected result.** Links use GCM-AES with keys unique per vehicle stored in an HSM, replay protection is enabled, and a link without a valid key agreement does not carry traffic in clear text.

## Remediation

* Use MACsec on links that carry safety relevant traffic, with per vehicle keys and a link that fails closed.
* Configure the switches statically, with VLAN membership per port, MAC address binding, per stream filtering and policing, and no unused ports.
* Restrict SOME/IP service discovery with switch rules and authenticate and authorize sensitive services with SecOC, TLS or IPsec.
* Accept time synchronization only from the designated master ports, monitor time jumps, and do not rely only on time for freshness.
* Disable development services on the Ethernet network in production.

## Tools

* [Wireshark](https://www.wireshark.org/), which includes SOME/IP, DoIP, gPTP and IEEE 1722 dissectors.
* [Scapy automotive layers](https://scapy.readthedocs.io/en/latest/layers/automotive.html), which include SOME/IP and DoIP support.
* [vsomeip](https://github.com/COVESA/vsomeip), an open source SOME/IP implementation to build test clients and servers.
* [linuxptp](https://linuxptp.nwtime.org/), an implementation of PTP and gPTP for Linux to observe time synchronization.

## References

* ["SOME/IP Protocol Specification". AUTOSAR. 2025](https://www.autosar.org/fileadmin/standards/R25-11/FO/AUTOSAR_FO_PRS_SOMEIPProtocol.pdf)
* ["SOME/IP Service Discovery Protocol Specification". AUTOSAR. 2025](https://www.autosar.org/fileadmin/standards/R25-11/FO/AUTOSAR_FO_PRS_SOMEIPServiceDiscoveryProtocol.pdf)
* ["IEEE 802.1AE-2018 MAC Security (MACsec)". IEEE](https://standards.ieee.org/ieee/802.1AE/7154/)
* ["IEEE 802.1X-2020 Port-Based Network Access Control". IEEE](https://standards.ieee.org/ieee/802.1X/7345/)
* ["IEEE 802.1AS-2020 Timing and Synchronization for Time-Sensitive Applications". IEEE](https://standards.ieee.org/ieee/802.1AS/7121/)
* ["OPEN Alliance". OPEN Alliance SIG](https://opensig.org/)
* ["Security Analysis and Improvement of Vehicle Ethernet SOME/IP Protocol". Jinze Du, Rui Tang and Tao Feng. Sensors. 2022](https://www.mdpi.com/1424-8220/22/18/6792)
* "ISO 21111-1:2020 Road vehicles. In-vehicle Ethernet. Part 1, General information and definitions". ISO.
