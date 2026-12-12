# [OMSP-INTNET-02] Base network and CAN bus

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary

The Controller Area Network (CAN) is the most common communication system inside vehicles, used by the control units (ECUs) that operate the engine or motors, brakes, steering, body and comfort functions. It was developed by Bosch in the 1980s and is standardized in ISO 11898. CAN is a two wire differential bus in which every node can transmit (multi master) and every node receives every frame (broadcast). When several nodes transmit at the same time, the frame with the lowest identifier wins the arbitration without being destroyed, so the identifier describes both the content and the priority of the message, but not who sent it or who must receive it. Classic CAN, now called CAN CC, carries up to 8 bytes at up to 1 Mbit/s. CAN FD raises the payload to 64 bytes and switches to a faster data phase (typically 2 to 5 Mbit/s), and CAN XL, included in ISO 11898-1:2024, carries up to 2048 bytes at more than 10 Mbit/s and can transport Ethernet frames. Vehicles also use LIN for low cost sensors and actuators and, in some chassis systems, FlexRay. Trains use CAN based networks such as CANopen in subsystems like doors, HVAC and brakes.

![OMSP](../../images/canbus.png)

The frame of classic CAN contains the identifier, the control field with the data length, the data, a CRC and the acknowledgement slot.

![OMSP](../../images/canframe.png)

By design, CAN has several weaknesses from a security point of view.

* **Broadcast without addressing.** Every node receives every frame, and the identifier describes the content, not the sender.
* **No authentication.** Any node can send any identifier, so a compromised or added node can impersonate any other unit.
* **No confidentiality.** Data travels in clear text.
* **Abusable arbitration and error handling.** A node that continuously sends high priority frames prevents others from transmitting, and deliberately caused errors can push a victim node into the bus off state, in which it stops transmitting.
* **Shared segments.** Once a segment is reached (through the OBD connector, exterior wiring or a compromised unit), every node on it can be reached.

Manufacturers mitigate these weaknesses with several layers of protection.

* **Segmentation and gateways.** Buses are separated by criticality and connected through a central gateway or zonal controllers that forward only the identifiers in their routing tables, in the expected direction.
* **Secure onboard communication.** AUTOSAR SecOC adds a truncated message authentication code (MAC), usually an AES-128 CMAC of 24 to 64 bits, and the least significant bits of a freshness value (a counter or a time stamp) to protected messages. The keys are distributed by a key manager and kept in the hardware security module (HSM) of each ECU. On CAN XL, CANsec (CiA 613-2) protects frames at the data link layer, similar to MACsec on Ethernet.
* **Plausibility checks.** ECUs check received signals against other signals (for example, a gear change request against the vehicle speed and the brake pedal) before acting. AUTOSAR end to end (E2E) protection adds counters and CRCs to detect random faults, but it is not a security measure, because anyone can compute them.
* **Intrusion detection.** Intrusion detection sensors in ECUs and gateways (AUTOSAR IdsM) report anomalies to a vehicle security operations center, in line with the monitoring and response obligations of UN Regulation No. 155.

The figure shows how a receiver uses SecOC to reject forged and replayed frames.

```mermaid
sequenceDiagram
    participant S as Sending ECU
    participant B as CAN FD bus
    participant R as Receiving ECU
    participant A as Attacker node
    S->>S: Compute MAC over data ID, payload and freshness value
    S->>B: Payload, truncated freshness value and truncated MAC
    B->>R: Frame delivered to every node
    R->>R: Rebuild the full freshness value and verify the MAC
    R-->>R: Signal accepted only if the MAC is valid and the frame is fresh
    A->>B: Replayed or forged frame with the same identifier
    B->>R: Frame delivered
    R-->>R: Verification fails, frame discarded and security event reported
```

## Threats

* Injection of frames that imitate other units to unlock, start, steer, brake or accelerate the vehicle, or to show false information to the driver.
* Replay of recorded frames to repeat an action such as unlocking the doors.
* Denial of service by flooding the bus or forcing a unit into the bus off state, which can disable functions while driving.
* Eavesdropping on data that travels in clear text, such as immobilizer exchanges or personal data.
* Reaching a safety relevant bus from a less critical one through a misconfigured gateway.

## Test Objectives

* Identify the buses, their type (CAN CC, CAN FD, CAN XL, LIN, FlexRay), their bit rates and the units connected to each one.
* Determine whether safety and security relevant messages are authenticated and protected against replay.
* Determine whether the gateway and zonal controllers filter traffic between buses.
* Determine whether the vehicle tolerates abnormal traffic, detects it and reports it.

## Before You Start

* **Access.** A bench with the relevant ECUs, a hardware in the loop setup, or a test vehicle in a controlled environment, and the access points identified in [OMSP-INTNET-01](./OMSP-INTNET-01.md).
* **Information.** The communication matrix (DBC, ARXML or FIBEX files) if the client can share it, the list of messages protected with SecOC and their freshness strategy, the gateway routing tables, and the intrusion detection rules.
* **Equipment.** CAN and CAN FD interfaces supported by SocketCAN with a listen only mode, a CAN XL interface if the vehicle uses it, a LIN interface, and an oscilloscope or logic analyzer for the physical layer.
* **Safety.** Active tests in this control (injection, replay, flooding, bus off) must only be run on a bench, a hardware in the loop setup or a vehicle in a controlled environment, never on public roads. Agree which messages can be sent, keep a way to power cycle the units, and never send messages that can trigger airbags or other pyrotechnic devices.

## How to Test

### OMSP-INTNET-02.1 Passive monitoring

**Level.** L2

Capture the traffic of each reachable bus and build a map of identifiers, senders, periods and meaning, using the communication matrix of the client or reverse engineering. Mark which messages carry a MAC and a freshness value.

**Evidence.** Captures per bus and a table of identifiers with sender, period, meaning and protection.

**Expected result.** Confidential data (keys, immobilizer secrets, personal data) does not travel in clear text, and the messages that control safety and security relevant functions are protected.

### OMSP-INTNET-02.2 Replay

**Level.** L2

Record the frames produced by a legitimate action (for example, unlocking the doors or changing the drive mode) and send them again later, after the action has finished and after a power cycle of the units.

**Evidence.** The recorded frames, the replayed frames with time stamps, and the reaction of the vehicle.

**Expected result.** Safety and security relevant frames carry freshness values, and replayed frames are rejected, including after a reset of the sender or the receiver.

### OMSP-INTNET-02.3 Spoofing

**Level.** L2

Send frames with the identifiers used by other units, with modified content, while the legitimate sender is present and while it is disconnected, and observe whether the receivers act on them.

**Evidence.** The spoofed frames, the reaction of each receiver and any fault codes or security events generated.

**Expected result.** Receivers verify the MAC of protected frames and the plausibility of the signals. Spoofed frames do not cause unintended actions.

### OMSP-INTNET-02.4 Gateway filtering

**Level.** L2

From a low criticality bus (for example the one reachable from the OBD connector or from exterior components), send frames with identifiers that belong to other buses and check whether the gateway or the zonal controllers forward them.

**Evidence.** Forwarding matrix of identifiers per source and destination bus.

**Expected result.** The gateway only forwards the identifiers in its routing table, in the expected direction, and drops everything else.

### OMSP-INTNET-02.5 Denial of service

**Level.** L2

On a bench, check how the units react when the bus is flooded with high priority frames and when a unit is forced into the bus off state, and whether the vehicle function recovers when the disturbance ends.

**Evidence.** Bus load, error counters and the reaction of each unit and of the driver displays.

**Expected result.** The vehicle enters a defined safe state, warns the driver, records the event and recovers when normal traffic returns.

### OMSP-INTNET-02.6 Intrusion detection

**Level.** L2

During the previous tests, check whether the intrusion detection system of the vehicle raises alerts, which information they contain, and whether they reach the security operations center of the manufacturer or operator.

**Evidence.** Security events recorded in the vehicle and the alerts received by the security operations center.

**Expected result.** Abnormal traffic is detected, recorded with enough context to analyze it, and reported.

### OMSP-INTNET-02.7 Secure onboard communication design

**Level.** L3

Review with the client the design of SecOC or CANsec. Check the length of the MAC and of the transmitted freshness value, how freshness is synchronized after resets and counter overflows, whether keys are unique per vehicle and stored in the HSM, how keys are renewed after a unit is replaced, and what the receiver does when verification fails, including any start up period or fallback mode in which unauthenticated frames are accepted.

**Evidence.** SecOC configuration per protected message, the key management design and the behavior observed when verification fails.

**Expected result.** MAC and freshness lengths follow the risk assessment, keys are unique per vehicle and never leave the HSM in clear text, freshness survives resets without accepting old frames, and there is no bypass or fallback that accepts unauthenticated frames in normal operation.

## Remediation

* Protect safety and security relevant messages with AUTOSAR SecOC on CAN and CAN FD, and with CANsec on CAN XL, using keys unique per vehicle that are stored in an HSM.
* Separate buses by criticality and filter traffic at the gateway and zonal controllers with an allow list per direction.
* Check the plausibility of received signals and define a safe reaction to missing, invalid or unauthenticated messages.
* Consider CAN controllers or transceivers that refuse frames with identifiers owned by another node and limit the transmission rate, which reduces the impact of a compromised node.
* Deploy intrusion detection (for example AUTOSAR IdsM) and connect it to a vehicle security operations center.

## Tools

* [SocketCAN](https://docs.kernel.org/networking/can.html), the CAN support of the Linux kernel, which lets CAN interfaces be used like network interfaces.
* [can-utils](https://github.com/linux-can/can-utils), command line tools to capture, replay and send CAN frames.
* [cantools](https://github.com/cantools/cantools), a Python library and command line tool to decode CAN traffic with DBC and ARXML files.
* [SavvyCAN](https://github.com/collin80/SavvyCAN), a graphical tool to capture, analyze and reverse engineer CAN traffic.
* [CANalyzat0r](https://github.com/schutzwerk/CANalyzat0r), a graphical tool that bundles many CAN analysis functions.
* [Scapy automotive layers](https://scapy.readthedocs.io/en/latest/layers/automotive.html), to craft and analyze CAN, ISO-TP and diagnostic messages in Python.
* [ICSim](https://github.com/zombieCraig/ICSim), an instrument cluster simulator to practise on a virtual CAN bus.
* [ELM327](https://en.wikipedia.org/wiki/ELM327), a microcontroller that translates the OBD interface, used by many cheap diagnostic adapters. It is limited for security testing, but useful for basic OBD queries.

![OMSP](../../images/ELM327.png)

## References

* "ISO 11898-1:2024 Road vehicles. Controller area network (CAN). Part 1, Data link layer and physical coding sublayer". ISO.
* ["CAN XL". CAN in Automation (CiA)](https://www.can-cia.org/can-knowledge/can-xl)
* ["CiA 613 series. CAN XL add-on services". CAN in Automation (CiA)](https://www.can-cia.org/can-knowledge/cia-613-series-can-xl-add-on-services)
* ["Specification of Secure Onboard Communication". AUTOSAR. 2025](https://www.autosar.org/fileadmin/standards/R25-11/CP/AUTOSAR_CP_SWS_SecureOnboardCommunication.pdf)
* ["Specification of Intrusion Detection System Manager". AUTOSAR. 2025](https://www.autosar.org/fileadmin/standards/R25-11/CP/AUTOSAR_CP_SWS_IntrusionDetectionSystemManager.pdf)
* ["Adventures in Automotive Networks and Control Units". Charlie Miller and Chris Valasek. DEF CON 21. 2013](https://illmatics.com/car_hacking.pdf)
* ["Error Handling of In-vehicle Networks Makes Them Vulnerable". Kyong-Tak Cho and Kang G. Shin. ACM Conference on Computer and Communications Security (CCS). 2016](https://rtcl.eecs.umich.edu/rtclweb/assets/publications/2016/ktcho_busoff_CCS_16.pdf)
* ["0-days & Mitigations: Roadways to Exploit and Secure Connected BMW Cars". Zhiqiang Cai, Aohui Wang and Wenkai Zhang. Black Hat USA. 2019](https://i.blackhat.com/USA-19/Thursday/us-19-Cai-0-Days-And-Mitigations-Roadways-To-Exploit-And-Secure-Connected-BMW-Cars-wp.pdf)
* ["Automated Reverse Engineering of Automotive CAN Bus Controls". Charles Barron Kirby and Bryson Payne. KSU Conference on Cybersecurity Education, Research and Practice. 2019](https://digitalcommons.kennesaw.edu/ccerp/2019/research/5/)
* ["Intrusion prevention system of automotive network CAN bus". Sam Abbott-McCune and Lisa A. Shay. IEEE International Carnahan Conference on Security Technology (ICCST). 2016](https://ieeexplore.ieee.org/abstract/document/7815711)
* ["Developing a CAN Bus-based Secure System for Automotive Module Connectivity". William Hutchinson Putnam III. University of Aizu. 2018](https://bettercan.readthedocs.io/ja/latest/_downloads/MT.pdf)
* ["CAN Bus Wiring Diagram, a Basics Tutorial". Daniel S. Fowler. Tek Eye. 2017](https://tekeye.uk/automotive/can-bus-cable-wiring)
* ["CAN BUS Gaming Simulator". Leon Bataille. Hackaday. 2015](https://hackaday.io/project/6288-can-bus-gaming-simulator)
* ["Train control system using CAN protocol". Vinay Sunil Dherage and others. International Research Journal of Engineering and Technology (IRJET). 2016](https://www.irjet.net/archives/V3/i1/IRJET-V3I1116.pdf)
* ["Car Hacking Village. CAN bus basics with hands on fuzzing". Ian Tabor. 44CON. 2018](https://www.mintynet.com/car-hack/chv-44con.pdf)
