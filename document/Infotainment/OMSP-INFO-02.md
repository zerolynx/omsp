# [OMSP-INFO-02] Driving information

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical, Short range |
| Vehicle state | In motion |
| Typical impact | Safety, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

While driving, the vehicle's screens show the driver information about the trip and about the vehicle itself. The instrument cluster and the head up display show the current speed, the speed limit, warning lights (telltales) and messages from driver assistance systems, such as an imminent collision, a lane departure or a flat tire. In the EU, Intelligent Speed Assistance is mandatory in every new car since July 2024, so the speed limit shown to the driver, read from traffic signs by the front camera and from map data, also drives warnings. In trains, the Driver Machine Interface (DMI) of the European Train Control System shows the permitted speed, the target distance and the indications of the signalling system computed by the on board unit from balise and radio block center data. The driver takes decisions based on this information, so if it can be manipulated the driver can be deceived.

Each item follows a path from its source to the display. A sensor or an external service produces it, one or more control units process it, and the result travels over CAN, CAN FD or automotive Ethernet, through the central gateway, to the unit that renders the display. In recent vehicles a single cockpit domain controller often runs both the instrument cluster, which is safety relevant, and the infotainment system, which is connected to external networks, separated by a hypervisor on the same chip. The integrity of the displayed information therefore depends on the authenticity of the sources, the protection of the messages and the separation between the cluster and the infotainment software.

The figure shows the usual sources of driving information and the path to the displays.

```mermaid
flowchart LR
    CAM["Front camera<br/>traffic sign recognition"] --> ADAS["ADAS control unit"]
    RAD["Radar and other sensors"] --> ADAS
    WSS["Wheel speed and TPMS"] --> CHS["Chassis control units"]
    MAP["Navigation map data<br/>and online services"] --> IVI["Infotainment"]
    V2X["V2X warnings"] --> IVI
    ADAS --> GW["Central gateway"]
    CHS --> GW
    GW -- "CAN FD or Ethernet<br/>with SecOC" --> CL["Instrument cluster<br/>and head up display"]
    IVI -- "navigation data through<br/>hypervisor separation" --> CL
```

![OMSP](../../images/drivinginfo.jpg)

Driver's display of a Spanish high speed train (AVE Series 103). Image from a YouTube video.

## Threats

* Wrong speed, speed limit or signalling information shown to the driver.
* Hidden or delayed warnings, or false warnings that cause sudden reactions.
* Spoofed messages on the internal network that change the information shown.
* A compromised infotainment system that draws over or hides information of the instrument cluster.
* Stale values shown as valid when a source fails.

## Case Studies

* **Altered speed limit sign (2020).** McAfee Advanced Threat Research showed that a small piece of tape on a 35 mph speed limit sign made the camera system of a 2016 Tesla Model X and Model S read it as 85 mph, the value then shown to the driver, and that the cruise control started to accelerate towards the wrong limit. Test case [OMSP-INFO-02.2](#omsp-info-022-manipulation-of-external-inputs) checks whether the vehicle cross checks sign recognition with other sources, such as map data.
* **Split second phantoms (2020).** Researchers from Ben-Gurion University showed that road signs shown for a fraction of a second in an advertisement on a digital billboard, or a pedestrian projected on the road, made the driver assistance of a Tesla Model X brake or react and a Mobileye 630 issue false notifications. Test case [OMSP-INFO-02.2](#omsp-info-022-manipulation-of-external-inputs) covers inputs presented to the vehicle from its environment.
* **Fuzzing of instrument clusters (2019).** Researchers from KU Leuven fuzzed the CAN messages received by commercial instrument clusters on a bench, with sensors that detected physical responses, and found messages that turned on warning indicators and moved the speedometer and tachometer needles. Test cases [OMSP-INFO-02.3](#omsp-info-023-manipulation-of-internal-messages) and [OMSP-INFO-02.4](#omsp-info-024-degraded-and-unavailable-information) check whether these messages are authenticated and how the cluster handles invalid values.

## Test Objectives

* Identify the sources of the information shown to the driver.
* Determine whether manipulating a source (sensor, map data, network message) changes the information shown.
* Determine whether the system detects inconsistent or missing information and warns the driver.
* Determine whether the infotainment system can affect the information shown by the instrument cluster.
* Determine whether content from phones and applications shown on driver displays can be mistaken for vehicle information.

## Before You Start

* **Access.** A test vehicle on a closed track or a dynamometer, or a bench with the cluster, the gateway and the source units, and bus access for message tests.
* **Information.** The communication matrix or signal database for the displayed signals, the list of signals protected with SecOC, and the architecture of the cockpit domain controller.
* **Equipment.** A CAN or CAN FD interface, an automotive Ethernet media converter, and a camera to record the displays during the tests.
* **Safety.** These tests require the vehicle to be in motion or a simulated vehicle state, and must only be performed in a controlled environment, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

## How to Test

### OMSP-INFO-02.1 Information sources

**Level.** L2

For each item shown to the driver, identify its source (which sensor, which ECU, which external service) and the path it follows to the display.

**Evidence.** Table of displayed items with their source, the units and buses they cross, and whether each message is authenticated.

**Example.** A table with one row per displayed item.

```text
item                  source              path                               authenticated   exposed unit on path
vehicle speed         ABS ECU             chassis CAN, gateway, cockpit CAN  yes, SecOC      no
speed limit           front camera, map   ADAS Ethernet, head unit           no              yes, head unit
low tire pressure     TPMS receiver       body CAN, gateway                  no              no
```

The speed limit routed through the head unit without authentication is a finding.

**Expected result.** Safety relevant information comes from authenticated sources and is not routed through units exposed to external networks.

### OMSP-INFO-02.2 Manipulation of external inputs

**Level.** L3

In a controlled environment, manipulate the inputs that the vehicle perceives from its environment, such as traffic signs read by the cameras ([OMSP-SENSOR-03](../Sensors/OMSP-SENSOR-03.md)) or tire pressure data ([OMSP-SENSOR-01](../Sensors/OMSP-SENSOR-01.md)), and observe the information shown.

**Evidence.** Inputs presented to the vehicle and recordings of the displays.

**Expected result.** The vehicle cross checks inputs (for example, sign recognition against map data) and warns the driver when they are inconsistent.

### OMSP-INFO-02.3 Manipulation of internal messages

**Level.** L2

In a bench setup, check whether messages on the internal network that carry the information shown to the driver can be spoofed or replayed.

**Evidence.** Messages injected, the reaction of the display unit and the error counters or security events logged.

**Example.** A passing result on a bench. A replayed vehicle speed message is discarded by the cluster because its freshness value is old, a spoofed message with a wrong authenticator is discarded, the security event counter increases by one for each, and the speedometer keeps showing the value of the genuine message.

**Expected result.** Messages with safety relevant information are authenticated (for example, with AUTOSAR SecOC) and spoofed or replayed messages are rejected.

### OMSP-INFO-02.4 Degraded and unavailable information

**Level.** L2

On a bench, interrupt or corrupt the messages of each source and check what the displays show when a source is missing, invalid or inconsistent.

**Evidence.** Recordings of the displays for each failure, with the time until the driver is informed.

**Example.** A table with one row per failure (speed message missing, speed message with an invalid value, fuel level out of range) and columns for what the display showed and the time until the driver was informed. A speedometer that keeps the last value for 30 seconds after the speed message stops, without any indication, is a Fail.

**Expected result.** The display shows that the information is unavailable, or a warning, within the expected time, instead of keeping a stale value or showing a wrong one.

### OMSP-INFO-02.5 Separation of cluster and infotainment

**Level.** L3

Where the instrument cluster and the infotainment system share a cockpit domain controller or a display, review the separation between them (hypervisor configuration, shared memory and display layers) and check whether the infotainment software can draw over, hide or change telltales, warnings and speed information.

**Evidence.** Architecture of the cockpit domain controller, the hypervisor and display configuration, and the result of trying to overlay or hide cluster content from the infotainment side.

**Expected result.** The infotainment software cannot change or hide safety relevant content, the cluster monitors that telltales are actually displayed, and a failure of the infotainment system does not affect the cluster.

### OMSP-INFO-02.6 Projected and third party content on driver displays

**Level.** L2

Identify which content from phones (CarPlay, Android Auto), navigation applications, third party applications and notifications can appear on the instrument cluster and the head up display. Check whether this content is confined to designated areas, whether it can use symbols, colors or sounds that look like telltales or vehicle warnings, whether safety warnings always take priority over it, and whether it is limited while the vehicle is moving.

**Evidence.** List of content sources allowed on each driver display with their designated area, and the result of showing test content that imitates a warning, covers other areas or appears while driving.

**Example.** A test navigation application shows, in the turn by turn area of the head up display, a red symbol that looks like the brake system warning, and the vehicle displays it without restriction. This is a Fail, because the driver cannot tell the content of an application from a warning of the vehicle.

**Expected result.** Content from phones and applications is shown only in designated areas, cannot imitate telltales or warnings, is always overridden by safety warnings, and is limited while driving according to the driver distraction guidelines followed by the manufacturer.

## Remediation

* Cross check information from different sources.
* Authenticate messages that carry safety relevant information.
* Show the driver when information is unavailable or inconsistent instead of showing wrong values.
* Separate the instrument cluster from the infotainment system with a hypervisor or separate hardware, and monitor safety relevant content on the display.
* Confine content from phones and applications to designated areas of the driver displays, and prevent it from imitating telltales or warnings.

## Tools

* [can-utils](https://github.com/linux-can/can-utils), the Linux CAN utilities.
* [SavvyCAN](https://github.com/collin80/SavvyCAN), a tool to capture, analyze and replay CAN traffic.
* [Scapy automotive layers](https://scapy.readthedocs.io/en/latest/layers/automotive.html), which include CAN, ISO-TP and SOME/IP support.
* [Wireshark](https://www.wireshark.org/), to analyze automotive Ethernet traffic.

## References

* ["Phantom of the ADAS". Ben Nassi and others. ACM CCS. 2020](https://www.nassiben.com/phantoms)
* ["Experimental Security Research of Tesla Autopilot". Tencent Keen Security Lab. 2019](https://keenlab.tencent.com/en/whitepapers/Experimental_Security_Research_of_Tesla_Autopilot.pdf)
* "Specification of Secure Onboard Communication". AUTOSAR.
* "Regulation (EU) 2019/2144 on type-approval requirements for motor vehicles as regards their general safety". European Union.
* "ISO 26262:2018 Road vehicles. Functional safety". ISO.
* ["Hackers can trick a Tesla into accelerating by 50 miles per hour". MIT Technology Review. 2020](https://www.technologyreview.com/2020/02/19/868188/hackers-can-trick-a-tesla-into-accelerating-by-50-miles-per-hour/)
* ["Automated Fuzzing of Automotive Control Units". Timothy Werquin and others. International Workshop on Secure Internet of Things. 2019](https://arxiv.org/abs/2102.12345)
