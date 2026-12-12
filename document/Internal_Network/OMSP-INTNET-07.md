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
* Injection, delay or replay of camera and other sensor streams carried over IP, which can make driver assistance functions react to events that did not happen.
* Silent disruption of a 10BASE-T1S multidrop segment by an added node, or battery drain by keeping the network awake while the vehicle is parked.

## Case Studies

* **Man in the middle on SOME/IP services (2021).** A formal and practical analysis presented at ARES found man in the middle attacks on SOME/IP in which an attacker poses as a server or as a client, for both request and response and publish and subscribe communication, and showed that they work even when link layer security is in place. The authors proposed extensions for the authentication and authorization of service offers and subscriptions. Test case [OMSP-INTNET-07.2](#omsp-intnet-072-service-discovery) checks who may offer and consume each service.
* **Spoofing of gPTP time synchronization (2023).** Researchers built two real gPTP testbeds and showed that a common implementation practice opens the door to spoofing attacks on the time synchronization of automotive Ethernet, with a high risk of destabilizing the functions that depend on it. Test case [OMSP-INTNET-07.4](#omsp-intnet-074-time-synchronization) checks which ports may act as time master and whether time jumps are detected.
* **Camera spoofing on the in-vehicle IP network (2024).** Researchers showed that an attacker on the IP network between a camera and the driver assistance logic can inject images of stop signs or red lights into the video stream so that the function stops the car, and evaluated protocol based and video based detectors against the attack. Test cases [OMSP-INTNET-07.1](#omsp-intnet-071-topology), [OMSP-INTNET-07.3](#omsp-intnet-073-device-admission) and [OMSP-INTNET-07.7](#omsp-intnet-077-integrity-of-sensor-and-media-streams) check whether such streams are protected and whether foreign frames are detected.

## Test Objectives

* Identify the Ethernet segments, VLANs, units and protocols of the vehicle.
* Determine whether services, especially SOME/IP services, authenticate and authorize their clients and servers.
* Determine whether a device connected to a link can join the network.
* Determine whether switches enforce filtering and rate limits.
* Determine whether time synchronization can be manipulated.
* Determine whether sensor streams, 10BASE-T1S segments and network wake up are protected against foreign nodes.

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

**Example.** An extract of the topology table. The second row is a finding, because a camera stream used by driver assistance travels without MACsec or any other protection.

```text
Link                  VLAN   Hosts            Protocols                     MACsec
Front zone to HPC     10     ZoneFront, HPC   SOME/IP, gPTP, IEEE 1722 CAN  GCM-AES-128
Front camera to HPC   none   Camera, HPC      Video stream                  None
HPC to telematics     40     HPC, TCU         TLS, DoIP                     None, filtered by firewall
```

**Expected result.** The topology matches the documentation, and links carrying safety relevant traffic are protected with MACsec.

### OMSP-INTNET-07.2 Service discovery

**Level.** L2

Identify the SOME/IP and other services offered on each segment, and check whether a test client can subscribe to events or call methods without authorization, and whether a test device can announce a service that is already offered by a legitimate unit.

**Evidence.** List of services with their identifiers and the result of the subscription, method call and service offer tests.

**Example.** A test device on the backbone offers the same service instance as the front zonal controller, and the central computer subscribes to it and starts using its events. The result is Fail, because neither the switch nor the receiver restricts which node may offer the service.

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

**Example.** On a bench, a zonal controller accepts synchronization messages from a port that is not configured as a master port, its clock jumps by 200 milliseconds and sensor fusion keeps running without any warning or event. The result is Fail.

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

### OMSP-INTNET-07.7 Integrity of sensor and media streams

**Level.** L2

Identify the camera, radar and audio and video streams carried over Ethernet (IEEE 1722, RTP or proprietary protocols) that feed driver assistance functions or the driver displays, and check whether their frames are authenticated per link or end to end, whether the receiver detects inserted, delayed or repeated frames, and whether the function degrades safely when the stream cannot be trusted.

**Evidence.** List of streams with protocol, protection and consumers, and the reaction of the receiver on a bench to delayed, repeated and foreign frames.

**Example.** A rear camera stream without MACsec or stream authentication, whose receiver displays frames from any source that uses the right stream identifier, fails for both the parking function and the driver display.

**Expected result.** Streams that feed safety relevant functions are protected with MACsec or stream authentication, the receiver checks their source and freshness, and anomalies lead to a defined degraded mode and a security event.

### OMSP-INTNET-07.8 10BASE-T1S segments

**Level.** L2

On 10BASE-T1S multidrop segments at the edge of the network, identify the nodes and their PLCA node identifiers. On a bench, check whether an added node can transmit, use the identifier of a legitimate node or disturb the transmit opportunities of the others, whether the zonal controller detects it, and whether the traffic of the edge nodes is authenticated with MACsec, where a profile for the segment exists, or with SecOC.

**Evidence.** List of nodes with PLCA identifiers and functions, the reaction of the segment and of the zonal controller to the added node, and the protection of the traffic.

**Example.** A table with the columns node, PLCA identifier, MAC address, functions and protection. A segment in which an added node with a duplicate identifier silences the exterior lighting node without any event in the zonal controller is a finding.

**Expected result.** The traffic of edge nodes is authenticated, unknown nodes and duplicate identifiers are detected and reported, and the zonal controller keeps the functions of the segment in a defined state when it misbehaves.

### OMSP-INTNET-07.9 Network management and wake up

**Level.** L2

Check how Ethernet links and segments are woken up and put to sleep (OPEN Alliance sleep and wake up specifications, wake up over the data line, AUTOSAR network management), and whether a device connected to a link can keep the network awake or wake it repeatedly while the vehicle is parked, and whether this is detected.

**Evidence.** Wake up sources, the time to reach sleep with and without a device sending wake up requests, and the quiescent current of the vehicle.

**Example.** With a test device sending a wake up request every few minutes, the backbone never reaches sleep and the quiescent current stays far above its specification, while no event is recorded. The result is Fail, because the battery can be drained without any trace.

**Expected result.** Only authorized nodes can wake the network, repeated or unexpected wake ups are limited and recorded, and the vehicle reaches its sleep state within the specified time.

## Remediation

* Use MACsec on links that carry safety relevant traffic, with per vehicle keys and a link that fails closed.
* Configure the switches statically, with VLAN membership per port, MAC address binding, per stream filtering and policing, and no unused ports.
* Restrict SOME/IP service discovery with switch rules and authenticate and authorize sensitive services with SecOC, TLS or IPsec.
* Accept time synchronization only from the designated master ports, monitor time jumps, and do not rely only on time for freshness.
* Disable development services on the Ethernet network in production.
* Protect camera and other sensor streams with MACsec or stream authentication, and let the receiver detect foreign, delayed or repeated frames.
* Authenticate the traffic of 10BASE-T1S edge nodes, monitor PLCA identifiers and unknown nodes, and limit and record unexpected wake up requests.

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
* ["Automotive MACsec Specification". OPEN Alliance. 2025](https://opensig.org/wp-content/uploads/2025/05/Automotive-MACsec-Specification-v1.0.pdf)
* ["10BASE-T1S Sleep/Wake-Up Specification". OPEN Alliance. 2026](https://opensig.org/wp-content/uploads/2024/01/10BASE-T1S-Sleep-Wake-up-Specification_v1-1_final-1.pdf)
* ["Analyzing and Securing SOME/IP Automotive Services with Formal and Practical Methods". Daniel Zelle, Timm Lauser, Dustin Kern and Christoph Krauß. International Conference on Availability, Reliability and Security (ARES). 2021](https://doi.org/10.1145/3465481.3465748)
* ["Assessing the Impact of Attacks on an Automotive Ethernet Time Synchronization Testbed". Mahdi Fotouhi, Alessio Buscemi, Abdelwahab Boualouache, Florian Jomrich, Christian Koebel and Thomas Engel. IEEE Vehicular Networking Conference (VNC). 2023](https://orbilu.uni.lu/handle/10993/54722)
* ["STOP! Camera Spoofing via the in-Vehicle IP Network". Dror Peri and Avishai Wool. arXiv. 2024](https://arxiv.org/abs/2410.05417)
* ["Security Analysis and Improvement of Vehicle Ethernet SOME/IP Protocol". Jinze Du, Rui Tang and Tao Feng. Sensors. 2022](https://www.mdpi.com/1424-8220/22/18/6792)
* "ISO 21111-1:2020 Road vehicles. In-vehicle Ethernet. Part 1, General information and definitions". ISO.
