# [OMSP-INTNET-01] Physical access to network

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical |
| Vehicle state | Stationary |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

The logical security of a network ultimately depends on the physical security of the places where its cables and devices are installed. In a car, the internal networks (CAN, CAN FD, LIN, FlexRay and automotive Ethernet) run through wiring harnesses that reach almost every corner of the body. Some entry points are inside the cabin, such as the OBD-II connector, which emissions regulations require to be within reach of the driver's seat, or the connectors behind trim panels and under the seats. Others are outside, such as the wiring of the headlights, side mirrors, door handles, parking sensors, the radar and camera modules in the bumpers, and the charging inlet. Each of them is a place where a device can be connected to, or spliced into, a network.

The risk is not theoretical. In 2023 researchers documented thefts of a Toyota RAV4 in which criminals pulled back the front bumper, connected a "CAN injection" device disguised as a Bluetooth speaker to the headlight wiring, and sent messages that imitated the smart key receiver to unlock and start the car without opening it. The attack worked because classic CAN does not authenticate the sender of a message, and because the headlight controller shared a bus with units that took part in unlocking and immobilization. Modern zonal architectures change the picture. Exterior components connect to a zonal controller that can filter messages, but the automotive Ethernet backbone also gets closer to the bodywork.

The figure shows typical physical entry points of a car and the path that their traffic should follow.

```mermaid
flowchart LR
    subgraph EXT["Outside the vehicle"]
        HL["Headlight and<br/>front bumper wiring"]
        MIR["Mirror and<br/>door handle wiring"]
        INLET["Charging inlet"]
    end
    subgraph CAB["Inside the cabin"]
        OBD["OBD connector"]
        TRIM["Connectors behind<br/>trim panels"]
    end
    HL --> ZF["Front zonal controller<br/>or local CAN segment"]
    MIR --> DOOR["Door or body controller"]
    INLET --> CHG["Charging controller"]
    OBD --> GW["Central gateway"]
    TRIM --> BODY["Body CAN"]
    ZF -- "filtered" --> GW
    DOOR -- "filtered" --> GW
    CHG -- "filtered" --> GW
    BODY -- "filtered" --> GW
    GW --> SAFE["Powertrain, chassis<br/>and ADAS domains"]
```

In trains, the network equipment of the Train Control and Management System (TCMS), the train backbone, CCTV, passenger information and passenger Wi-Fi sits in cabinets along the cars, in ceilings, under seats and in the driving cabs, and network links pass between cars through jumper cables and automatic couplers. Network equipment should be installed in locked racks or cabinets out of the reach of passengers, and connectors in passenger areas should not give access to operational networks.

## Threats

* Theft of the vehicle by injecting messages through exterior wiring, without opening the doors or triggering the alarm.
* Installation of a hidden device behind a trim panel or in the OBD connector that keeps access to the internal network, locally or remotely.
* Manipulation of safety relevant functions by injecting messages on a segment that carries driving, braking or steering signals.
* Eavesdropping on traffic to learn messages for later attacks or to obtain data that travels in clear text.
* In trains, access to operational networks from passenger areas, unlocked cabinets or inter car connectors.
* Remote access to the internal network through an aftermarket device plugged into the diagnostic connector, such as an insurance or fleet dongle with a weak wireless interface.

## Case Studies

* **CAN injection theft through the headlight wiring (2023).** A researcher's Toyota RAV4 was stolen after thieves pulled back the front bumper and connected a device to the headlight connector, which shared a bus with the smart key receiver. The device imitated the smart key receiver to release the immobilizer and unlock the doors, and the theft was later reconstructed from the fault codes that the car had recorded and that its telematics service showed in the owner's app. Test cases [OMSP-INTNET-01.1](#omsp-intnet-011-access-points-inventory), [OMSP-INTNET-01.2](#omsp-intnet-012-reachable-networks) and [OMSP-INTNET-01.7](#omsp-intnet-017-network-behavior-while-the-vehicle-is-locked) show that an exterior point reaches the messages that unlock and start the vehicle, and [OMSP-INTNET-01.3](#omsp-intnet-013-tamper-detection) shows whether the tampering raises a security event.
* **Wireless OBD-II dongles as a remote attack surface (2020).** Researchers analyzed the 77 wireless OBD-II dongles sold on Amazon in the United States in February 2019 and found that every one of them exposed at least two types of vulnerability. On a real car they built attacks ranging from privacy leakage and property theft to safety threats, all through a device that the owner had plugged in. Test cases [OMSP-INTNET-01.4](#omsp-intnet-014-diagnostic-connector-exposure) and [OMSP-INTNET-01.6](#omsp-intnet-016-aftermarket-devices-on-the-diagnostic-connector) check what a device in the diagnostic connector can reach and how it is protected.

## Test Objectives

* Identify every point where the internal network can be physically reached, from inside and outside the vehicle.
* Determine which networks, units and messages are reachable from each point, and whether exterior points are isolated from safety relevant domains.
* Determine whether connecting, disconnecting or replacing a device is detected, logged and reported.
* Determine whether network equipment and connectors in trains are physically protected.
* Determine whether aftermarket devices in the diagnostic connector, or exterior segments while the vehicle is locked, open a path to the units that unlock and start the vehicle.

## Before You Start

* **Access.** A test vehicle or bench that can be partially disassembled (trim panels, bumpers, headlight units), and in trains, access to cabinets, ceilings and driving cabs agreed with the operator.
* **Information.** Wiring diagrams, network topology, connector list, the routing policy of the gateway and zonal controllers, and the location of network cabinets in trains.
* **Equipment.** CAN, CAN FD and LIN interfaces that support a listen only mode, an automotive Ethernet media converter, breakout harnesses or probes approved by the client, a multimeter and an oscilloscope.
* **Safety.** Connect to harnesses with the ignition off, use listen only mode first, and do not damage the insulation of wires without written agreement. Active injection belongs to [OMSP-INTNET-02](./OMSP-INTNET-02.md) and must only be run on a bench or in a controlled environment.

## How to Test

### OMSP-INTNET-01.1 Access points inventory

**Level.** L2

With the wiring diagrams and a physical inspection, list every connector and cable through which a network can be reached, such as diagnostic ports, connectors behind panels and under seats, the wiring of exterior lights, mirrors, door handles, sensors and charging inlets, and in trains, network sockets, cabinets and inter car jumpers. Note for each point the tools and time needed to reach it from outside and from inside the vehicle.

**Evidence.** Table of access points with location, network type, reachability (outside, cabin, behind panels) and photographs.

**Example.** A table with one row per access point and the columns location, connector or wire, network type, units on the segment, reachability, tools and time needed, and photograph reference. A row showing that the front headlight connector can be reached from outside in a few minutes without special tools, on the same segment as the smart key receiver, is recorded as a finding.

**Expected result.** The inventory matches the documentation, and no point that can be reached from outside the vehicle gives access to networks with safety or security relevant traffic.

### OMSP-INTNET-01.2 Reachable networks

**Level.** L2

At each access point, connect a passive monitoring device in listen only mode and identify the network, its bit rate and the units and messages visible from it. Compare the messages seen at exterior points with the list of messages that take part in unlocking, immobilization, driving and braking.

**Evidence.** Captures per access point, with the identifiers or services observed and the units that send them.

**Example.** A summary of the captures in which the first row is a failing result, because an exterior point carries unauthenticated messages that take part in unlocking the vehicle.

```text
Access point           Network      Units seen                       Messages of interest
Front headlight, left  Body CAN     Lighting, smart key receiver     Key validation, door unlock, no MAC
Rear lamp, right       Local LIN    Rear lamp only                   None
OBD connector          Diagnostic   Central gateway only             Diagnostic responses only
```

**Expected result.** Exterior points only reach local segments with the traffic of their own components. The gateway or zonal controller does not forward messages from these segments to critical domains, and messages that unlock, start or move the vehicle are authenticated.

### OMSP-INTNET-01.3 Tamper detection

**Level.** L2

Check whether disconnecting a unit, connecting an additional device, replacing a unit with another one or opening a cabinet is detected, logged and reported to the manufacturer or operator.

**Evidence.** Fault codes, security events, intrusion detection alerts and cabinet alarms generated during the test.

**Example.** Disconnecting the left headlight unit and connecting a listen only device in its place produces lost communication fault codes in several units, but no security event is recorded and nothing reaches the security operations center. The detection part of the test fails, even if the fault codes would help a later investigation.

**Expected result.** The vehicle detects the absence of expected units and the presence of unexpected traffic or devices, records a security event and reports it to the security operations center. In trains, cabinets have intrusion detection.

### OMSP-INTNET-01.4 Diagnostic connector exposure

**Level.** L1

Connect a listen only interface to the OBD connector with the ignition off and on, and check whether periodic application traffic of the vehicle is visible on its pins, or only the responses to diagnostic requests. Check also which pins are populated and which networks they belong to.

**Evidence.** Pin map of the connector and captures of the traffic observed on each network with the ignition off and on.

**Example.** With the ignition on, periodic frames from the powertrain and body units appear on pins 6 and 14 of the connector without any request from the tester. The result is Fail, because the connector is wired directly to an internal bus instead of sitting behind the gateway.

**Expected result.** The OBD connector is isolated from the internal buses by the central gateway, no periodic application traffic is visible on it, and only diagnostic traffic allowed by the gateway policy is forwarded, as tested in [OMSP-INTNET-06](./OMSP-INTNET-06.md).

### OMSP-INTNET-01.5 Physical protection of equipment and connectors

**Level.** L1

In trains and in vehicles with accessible network equipment, check whether cabinets and racks are locked with keys that are not common to the whole fleet or the industry, whether seals or alarms show that they were opened, and whether network sockets in passenger areas, ceilings and gangways are active.

**Evidence.** Photographs of cabinets, locks and sockets, and the result of connecting a test device to each socket found.

**Expected result.** Equipment is locked with restricted keys and monitored, and connectors in passenger areas are disabled or isolated from operational networks.

### OMSP-INTNET-01.6 Aftermarket devices on the diagnostic connector

**Level.** L2

Where the vehicle or the fleet uses devices that stay plugged into the OBD connector, such as insurance or fleet telematics dongles and data loggers, identify their wireless interfaces (Bluetooth, Wi-Fi, cellular), how they authenticate users and back ends, how their firmware is updated, and which frames and diagnostic requests they can send to the vehicle. Check also whether the gateway restricts what the connector accepts while the vehicle is moving. Car sharing kits are tested in [OMSP-SHARE](../Car_Sharing_Systems/README.md).

**Evidence.** Inventory of devices with their interfaces, the authentication and update mechanisms observed, and the list of frames and services each device can send through the connector.

**Example.** A fleet dongle that accepts Bluetooth connections with a fixed PIN printed on its label, and forwards any frame received from its mobile application to the bus, fails, because anyone near the vehicle can reach the internal network through it.

**Expected result.** Devices authenticate every user and back end, accept only signed firmware and can only send the requests that their function needs. The gateway treats them like any other tester, applies the diagnostic policy of [OMSP-INTNET-06](./OMSP-INTNET-06.md) and refuses actuations while the vehicle is moving.

### OMSP-INTNET-01.7 Network behavior while the vehicle is locked

**Level.** L2

With the vehicle locked, the alarm armed and the keys out of range, connect a listen only interface to each exterior access point and check which units are awake, whether activity on an exterior segment wakes other buses, and whether the units that unlock the doors, release the immobilizer or start the vehicle can be reached from that point. On a bench or in a controlled environment, check also whether the alarm and the intrusion detection system react to an unknown node or to unexpected frames on that segment while the vehicle is locked.

**Evidence.** Units and buses awake in the locked state, the wake up sources observed, and the reaction of the alarm and of the intrusion detection system.

**Example.** A table with one row per vehicle state and access point. The first row is a finding, because a unit that releases the immobilizer is reachable from the bumper while the alarm stays silent.

```text
State           Access point         Buses awake   Key related units reachable    Alarm or security event
Locked, armed   Front headlight      Body CAN      Smart key receiver, gateway    None
Locked, armed   Rear parking sensor  Local CAN     None                           Not applicable
```

**Expected result.** Exterior segments do not wake critical buses and do not reach the units that unlock or start the vehicle. Requests to unlock or to release the immobilizer without a valid key are rejected, raise the alarm and are recorded as security events.

## Remediation

* Do not route networks with safety or security relevant traffic to exterior components. Terminate exterior wiring at a local or zonal controller that only accepts the messages it expects.
* Authenticate messages that unlock, start, immobilize or move the vehicle with AUTOSAR SecOC, CANsec or MACsec, so that physical access to a cable is not enough to control the vehicle.
* Place the OBD connector behind a central gateway that only forwards authorized diagnostic traffic.
* Monitor the presence of units and unexpected traffic with an intrusion detection system and report events to a vehicle security operations center.
* In trains, lock cabinets with restricted keys, add intrusion contacts, and disable or isolate network sockets in passenger areas.
* Treat aftermarket devices in the diagnostic connector as untrusted testers, filter them at the gateway and require fleet operators to assess their security before deployment.
* Keep critical buses asleep while the vehicle is locked, and treat unlock or start requests that arrive without a valid key as security events that trigger the alarm.

## Tools

* [can-utils](https://github.com/linux-can/can-utils), Linux tools to capture and analyze CAN and CAN FD traffic.
* [SavvyCAN](https://github.com/collin80/SavvyCAN), a graphical tool to capture and compare CAN traffic from several access points.
* [CANable](https://canable.io/), an open source USB to CAN adapter that works with SocketCAN.
* [Wireshark](https://www.wireshark.org/), to analyze captures from CAN and Ethernet access points.

## References

* ["CAN Injection: keyless car theft". Ken Tindell, Canis Automotive Labs. 2023](https://kentindell.github.io/2023/04/03/can-injection/)
* ["Plug-N-Pwned: Comprehensive Vulnerability Analysis of OBD-II Dongles as A New Over-the-Air Attack Surface in Automotive IoT". Haohuang Wen, Qi Alfred Chen and Zhiqiang Lin. USENIX Security Symposium. 2020](https://www.usenix.org/conference/usenixsecurity20/presentation/wen)
* ["Experimental Security Analysis of a Modern Automobile". Karl Koscher and others. IEEE Symposium on Security and Privacy. 2010](https://www.autosec.org/pubs/cars-oakland2010.pdf)
* ["Comprehensive Experimental Analyses of Automotive Attack Surfaces". Stephen Checkoway and others. USENIX Security Symposium. 2011](https://www.usenix.org/conference/usenix-security-11/comprehensive-experimental-analyses-automotive-attack-surfaces)
* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
* ["Railway Cybersecurity". ENISA. 2020](https://www.enisa.europa.eu/publications/railway-cybersecurity)
* "CLC/TS 50701:2023 Railway applications. Cybersecurity". CENELEC.
