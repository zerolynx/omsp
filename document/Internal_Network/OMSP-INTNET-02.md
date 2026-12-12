# [OMSP-INTNET-02] Base network and CAN bus

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical | Stationary, In motion |

## Summary

The Controller Area Network (CAN bus) is the most common communication system in vehicles, used by the ECUs that control the operation of the vehicle. It was created by Bosch in 1983 and is standardized in ISO 11898. Newer vehicles use CAN FD, which carries larger payloads at higher speeds, and CAN XL is starting to appear. Some trains also use CAN based networks for their subsystems.

![OMSP](/images/canbus.png)

CAN is a multi master broadcast bus. Each frame carries an identifier that indicates its content and its priority, but not who sent it or who must receive it.

![OMSP](/images/canframe.png)

By design, classic CAN has several weaknesses from a security point of view.

* **No addressing.** Frames are broadcast to every node, and the identifier describes the content, not the sender.
* **No authentication.** Any node can send any identifier.
* **No encryption.** Data travels in clear text.
* **Limited bandwidth.** Flooding the bus with high priority frames prevents other nodes from transmitting.
* **Single entry point.** Once a segment is reached, every node on it can be reached too, usually through the OBD-II port.

Manufacturers mitigate these weaknesses with several measures.

* **Robust control logic.** ECUs check the state of several signals before acting, so causing a specific reaction is not trivial.
* **Gateways between networks.** Separate buses by criticality, connected by a gateway that acts as a firewall.
* **Secure onboard communication.** AUTOSAR SecOC adds a truncated message authentication code and a freshness value to protected frames, and CANsec (CiA 613-2) protects CAN XL frames.
* **Signed firmware.** ECUs and gateways only accept firmware signed by the manufacturer.
* **Intrusion detection.** Some vehicles monitor bus traffic for anomalies, as encouraged by UN Regulation No. 155.

## Test Objectives

* Identify the buses, their speeds and the units connected to each one.
* Determine whether safety relevant messages are authenticated and protected against replay.
* Determine whether the gateway filters traffic between buses.
* Determine whether the vehicle detects and reacts to abnormal traffic.

## How to Test

Active tests in this control (injection, replay, flooding) must only be run on a bench, a hardware in the loop setup or a vehicle in a controlled environment, never on public roads.

### OMSP-INTNET-02.1 Passive monitoring

Capture the traffic of each reachable bus and build a map of identifiers, senders, periods and meaning, using the documentation from the client or reverse engineering.

**Expected result.** Confidential data (keys, personal data) does not travel in clear text.

### OMSP-INTNET-02.2 Replay

Record frames produced by a legitimate action (for example, unlocking the doors) and send them again later.

**Expected result.** Safety and security relevant frames carry freshness values and replayed frames are rejected.

### OMSP-INTNET-02.3 Spoofing

Send frames with the identifiers used by other units, with modified content, and observe whether the receivers act on them.

**Expected result.** Receivers verify the message authentication code of protected frames and check plausibility. Spoofed frames do not cause unintended actions.

### OMSP-INTNET-02.4 Gateway filtering

From a low criticality bus (for example the one reachable from the OBD-II port or from exterior components), send frames with identifiers that belong to other buses and check whether the gateway forwards them.

**Expected result.** The gateway only forwards the identifiers in its routing table, in the expected direction.

### OMSP-INTNET-02.5 Denial of service

On a bench, check how the units react when the bus is flooded or when a unit is forced into the bus off state.

**Expected result.** The vehicle enters a defined safe state, warns the driver and records the event.

### OMSP-INTNET-02.6 Intrusion detection

During the previous tests, check whether the vehicle's intrusion detection system raises alerts and whether they reach the manufacturer's security operations center.

**Expected result.** Abnormal traffic is detected and reported.

## Remediation

* Protect safety and security relevant messages with AUTOSAR SecOC or CANsec.
* Separate buses by criticality and filter traffic at the gateway with an allow list.
* Deploy intrusion detection and connect it to a vehicle security operations center.

## Tools

* [SocketCAN](https://docs.kernel.org/networking/can.html), the CAN support of the Linux kernel, which lets CAN interfaces be used like network interfaces.
* [can-utils](https://github.com/linux-can/can-utils), command line tools to capture, replay and send CAN frames.
* [SavvyCAN](https://github.com/collin80/SavvyCAN), a graphical tool to capture, analyze and reverse engineer CAN traffic.
* [CANalyzat0r](https://github.com/schutzwerk/CANalyzat0r), a graphical tool that bundles many CAN analysis functions.
* [Scapy automotive layers](https://scapy.readthedocs.io/en/latest/layers/automotive.html), to craft and analyze CAN, ISO-TP and diagnostic messages in Python.
* [ICSim](https://github.com/zombieCraig/ICSim), an instrument cluster simulator to practise on a virtual CAN bus.
* [How to build a CAN sniffer with a PiCAN2 board](https://karambasecurity.com/blog/2018-01-17-how-to-build-a-can-sniffer), which adds CAN capability to a Raspberry Pi.
* [ELM327](https://en.wikipedia.org/wiki/ELM327), a microcontroller that translates the OBD interface, used by many cheap diagnostic adapters. It is limited for security testing, but useful for basic OBD queries.

![OMSP](/images/ELM327.png)

* [OBDwiz](https://www.scantool.net/scantool/downloads/diagnostic-software/) and ScanMaster, diagnostic programs compatible with ELM327 adapters.

![OMSP](/images/scanmaster.png)

* M12 to RJ45 cables. M12 is a rugged industrial connector used in many trains instead of RJ45, so adapters are needed to connect to their switches.

![OMSP](/images/cartrainports.png)

## References

* ["0-days & Mitigations: Roadways to Exploit and Secure Connected BMW Cars". Zhiqiang Cai, Aohui Wang and Wenkai Zhang. Black Hat USA. 2019](https://i.blackhat.com/USA-19/Thursday/us-19-Cai-0-Days-And-Mitigations-Roadways-To-Exploit-And-Secure-Connected-BMW-Cars-wp.pdf)
* ["Automated Reverse Engineering of Automotive CAN Bus Controls". Charles Barron Kirby and Bryson Payne. KSU Conference on Cybersecurity Education, Research and Practice. 2019](https://digitalcommons.kennesaw.edu/ccerp/2019/research/5/)
* ["Intrusion prevention system of automotive network CAN bus". Sam Abbott-McCune and Lisa A. Shay. IEEE International Carnahan Conference on Security Technology (ICCST). 2016](https://ieeexplore.ieee.org/abstract/document/7815711)
* ["Developing a CAN Bus-based Secure System for Automotive Module Connectivity". William Hutchinson Putnam III. University of Aizu. 2018](https://bettercan.readthedocs.io/ja/latest/_downloads/MT.pdf)
* ["CAN Bus Wiring Diagram, a Basics Tutorial". Daniel S. Fowler. Tek Eye. 2017](https://tekeye.uk/automotive/can-bus-cable-wiring)
* ["CAN BUS Gaming Simulator". Leon Bataille. Hackaday. 2015](https://hackaday.io/project/6288-can-bus-gaming-simulator)
* ["Train control system using CAN protocol". Vinay Sunil Dherage and others. International Research Journal of Engineering and Technology (IRJET). 2016](https://www.irjet.net/archives/V3/i1/IRJET-V3I1116.pdf)
* ["Car Hacking Village. CAN bus basics with hands on fuzzing". Ian Tabor. 44CON. 2018](https://www.mintynet.com/car-hack/chv-44con.pdf)
* ["Specification of Secure Onboard Communication". AUTOSAR](https://www.autosar.org/fileadmin/standards/R23-11/CP/AUTOSAR_CP_SWS_SecureOnboardCommunication.pdf)
