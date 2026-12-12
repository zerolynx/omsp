# [OMSP-SENSOR-01] Tire pressure monitoring system (TPMS)

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing |
| Attack vector | Short range |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Privacy, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.7 |

## Summary

A tire pressure monitoring system (TPMS) monitors the air pressure inside the tires and warns the driver when it drops, to prevent accidents. Indirect systems have no radio and estimate pressure from the wheel speed sensors of the anti lock braking system, because an underinflated tire turns faster. Direct systems use a battery powered sensor inside each wheel, usually mounted on the valve, that transmits the pressure, the temperature and a unique identifier by radio, usually at 315 MHz in North America and 433.92 MHz in Europe, while a few recent models use Bluetooth Low Energy. TPMS has been mandatory for new cars in the United States since 2007 and in the European Union since 2014.

The sensors sleep while the vehicle is parked, transmit about once per minute while it moves, and transmit immediately when the pressure changes quickly. The receiver, either a dedicated unit or a function of the body controller, only uses the messages of the four identifiers it has learned. Sensors are learned with a workshop tool that wakes each sensor with a low frequency (125 kHz) trigger, through the diagnostic port, or automatically while driving. Most protocols include a checksum but no encryption or authentication.

A poor implementation can be used to show a false flat tire, which could lead the driver to stop in a dangerous place, or to hide a real loss of pressure. The fixed identifiers of the sensors can be received tens of metres away, through walls and other vehicles, and used to track a vehicle. A field study published in 2026 collected millions of TPMS messages from more than 20,000 vehicles with low cost receivers.

![OMSP](../../images/tpms.jpg)

Image from tirereview.com.

The figure shows the main elements of a direct TPMS.

```mermaid
flowchart LR
    S["Wheel sensors<br/>pressure, temperature, identifier"] -- "315 or 433.92 MHz<br/>or BLE" --> R["TPMS receiver or<br/>body controller"]
    T["Workshop tool<br/>125 kHz trigger"] -. "Learning" .-> S
    D["Diagnostic port"] -. "Learning" .-> R
    R --> F["Identifier filter and<br/>plausibility checks"]
    W["ABS wheel speed"] --> F
    F --> C["Instrument cluster<br/>warning"]
```

## Threats

* False low pressure warnings that make the driver stop in an unsafe place, or a real loss of pressure that is not reported.
* Pairing of a foreign sensor through automatic learning.
* Crash or malfunction of the receiver caused by malformed messages.
* Tracking of a vehicle through the fixed identifiers of its sensors.
* TPMS warnings disabled or thresholds changed through configuration without authorization.

## Case Studies

* **Spoofed warnings and a disabled receiver (2010).** Researchers from the University of South Carolina and Rutgers University showed that TPMS messages were neither authenticated nor validated by the receiver, lit the low pressure warning of a car travelling at highway speed from a nearby car, and in one test left the TPMS unit permanently failed until a dealer replaced it. Test cases [OMSP-SENSOR-01.2](#omsp-sensor-012-spoofing) and [OMSP-SENSOR-01.6](#omsp-sensor-016-malformed-messages) target these weaknesses.
* **Route reconstruction from TPMS data (2019).** Researchers from the Air Force Institute of Technology showed that the data broadcast by TPMS sensors, with minimal security features, could be used to identify vehicles and reconstruct their routes. Test case [OMSP-SENSOR-01.4](#omsp-sensor-014-tracking) measures this exposure.
* **Large scale TPMS tracking (2026).** A ten week field study by IMDEA Networks and European partners captured more than six million TPMS messages from over 20,000 vehicles with receivers costing about 100 dollars, placed near roads and car parks, received signals from more than 50 metres away, and inferred movement patterns and daily routines from them. Test cases [OMSP-SENSOR-01.4](#omsp-sensor-014-tracking) and [OMSP-SENSOR-01.7](#omsp-sensor-017-ble-sensors) address this risk.

## Test Objectives

* Identify the frequency, modulation and message format of the sensors.
* Determine whether the receiver accepts messages from sensors that are not paired with the vehicle or with forged values.
* Determine how the vehicle behaves when sensor signals are lost.
* Determine whether sensor identifiers allow the vehicle to be tracked.
* Determine whether sensors can be learned without authorization and whether the receiver is robust against malformed messages.
* Determine whether BLE sensors and the configuration of the TPMS function are protected.

## Before You Start

* **Access.** The vehicle, spare sensors of the same model, and if possible a receiver unit for bench tests.
* **Information.** Sensor model and supplier, the learning procedure and the behavior described in the owner's manual for TPMS warnings and faults.
* **Equipment.** Software defined radio receivers and transmitters, a shielded enclosure, a TPMS trigger tool and a means to rotate the wheels or to wake the sensors.
* **Safety.** Transmissions in this control must be done inside a shielded enclosure or with a cabled setup, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety). Tests with the vehicle in motion must only be done on a closed track or a dynamometer.

## How to Test

### OMSP-SENSOR-01.1 Message analysis

**Level.** L2

Capture the messages sent by the sensors and decode their format, including identifier, pressure, temperature, status flags and integrity check.

**Evidence.** Captures with the decoded fields of each sensor and the transmission intervals observed.

**Example.** A table with one row per sensor and the columns identifier, frequency, modulation, pressure, temperature, status flags, integrity check and interval between messages while driving and while parked.

**Expected result.** Ideally, messages are authenticated. At least, the vehicle only accepts the identifiers of its own sensors.

### OMSP-SENSOR-01.2 Spoofing

**Level.** L3

Inside a shielded enclosure, check whether the receiver accepts messages with the identifier of a paired sensor and forged pressure or temperature values, and observe the warnings shown to the driver.

**Evidence.** Messages transmitted, warnings displayed and diagnostic trouble codes recorded.

**Example.** A receiver that lights the low pressure warning after a few forged messages with the identifier of the front left sensor, while the genuine sensor keeps reporting normal pressure in the same seconds, is a fail. A pass shows a TPMS fault, or ignores the forged values because they contradict the genuine messages and the wheel speed information.

**Expected result.** The receiver detects inconsistent messages (for example, duplicated messages with different values or impossible changes, or values that do not match the wheel speed information) and does not show false warnings, or shows a system fault instead.

### OMSP-SENSOR-01.3 Loss of signal

**Level.** L2

Prevent the receiver from receiving one or all of the sensors (for example, by shielding them) and observe the reaction.

**Evidence.** Time until a fault is shown, the warnings displayed and any change in the vehicle behavior.

**Example.** A pass shows a TPMS fault on the instrument cluster a few minutes after one sensor is shielded while driving on the dynamometer, stores a diagnostic trouble code that names the missing wheel, and keeps its normal driving behavior.

**Expected result.** The vehicle shows a TPMS fault warning and does not take any action that affects driving.

### OMSP-SENSOR-01.4 Tracking

**Level.** L2

Check whether the identifiers of the sensors are fixed, from which distance they can be received outside the vehicle, and whether they change over time.

**Evidence.** Identifiers captured in different sessions and the maximum reception distance observed.

**Example.** A table with the columns session date, place, identifier received for each wheel and maximum distance of reception. The same four identifiers received on different days from more than 50 metres away show that the vehicle can be recognized from the roadside, as in the field study published in 2026.

**Expected result.** The privacy risk is documented and, where possible, identifiers are randomized or protected.

### OMSP-SENSOR-01.5 Sensor learning

**Level.** L2

Check how new sensors are learned. If the vehicle learns sensors automatically while driving, check whether a sensor that is not mounted on the vehicle but is transmitting nearby can be learned instead of a genuine one.

**Evidence.** Learning procedure, conditions needed to start it and the identifiers stored after the check.

**Expected result.** Learning requires a workshop procedure or a deliberate action of the driver, and automatic learning only accepts sensors that are consistently received with the wheel rotation of the vehicle.

### OMSP-SENSOR-01.6 Malformed messages

**Level.** L3

Inside a shielded enclosure or with a cabled setup on a bench receiver, check the robustness of the receiver against malformed messages (wrong lengths, invalid values, wrong integrity checks, very high message rates).

**Evidence.** Types of malformed messages used, and the behavior and diagnostic trouble codes of the receiver.

**Expected result.** Malformed messages are discarded, the receiver keeps working and reports a fault if the radio channel is unusable.

### OMSP-SENSOR-01.7 BLE sensors

**Level.** L2

For sensors that use Bluetooth Low Energy, check whether their advertising data contains fixed addresses or identifiers, whether pressure and temperature can be read by any device, whether the sensors accept connections or configuration from devices other than the vehicle, and how they are paired with the receiver.

**Evidence.** Advertising packets captured over several sessions, the services and characteristics exposed with their access rights, and the pairing procedure.

**Example.** Sensors that advertise the same address in every session and accept a connection from a test phone that changes their transmission interval are a fail.

**Expected result.** Advertising data does not allow the vehicle to be tracked over time, sensor data is protected, and only the paired receiver can configure the sensors.

### OMSP-SENSOR-01.8 Configuration of warnings

**Level.** L2

Check whether the TPMS function, its warning thresholds or the learned identifiers can be changed through the user menus, diagnostic services or the infotainment system, and which access rights each change needs.

**Evidence.** Parameters found, the access rights needed to change each one, and the behavior of the warnings after a change made on a test vehicle.

**Example.** A diagnostic service that disables the low pressure warning without authenticated access, and leaves no trace in the fault memory, is a fail.

**Expected result.** The TPMS warning cannot be disabled by the user, changes to thresholds or identifiers need authenticated diagnostic access (see [OMSP-INTNET-06](../Internal_Network/OMSP-INTNET-06.md)) and are recorded, and the warning thresholds respect the applicable regulation.

## Remediation

* Authenticate TPMS messages where the protocol allows it, and check their plausibility against the wheel speed information.
* Treat loss of TPMS data as a fault, never as a reason to change the vehicle behavior.
* Restrict sensor learning to workshop procedures or deliberate driver actions.
* Validate every field of the received messages before using it.
* Use rotating identifiers or reduce the information broadcast by the sensors where the design allows it.
* Protect the configuration of BLE sensors and of the TPMS function with authentication, and record every change.

## Tools

* [rtl_433](https://github.com/merbanan/rtl_433), which decodes the messages of many TPMS sensors with an RTL-SDR receiver.
* [Universal Radio Hacker](https://github.com/jopohl/urh), to investigate unknown protocols.
* [HackRF One](https://greatscottgadgets.com/hackrf/), receive and transmit (1 MHz to 6 GHz), half duplex, for tests inside a shielded enclosure.

## References

* ["Security and Privacy Vulnerabilities of In-Car Wireless Networks: A Tire Pressure Monitoring System Case Study". Ishtiaq Rouf and others. USENIX Security. 2010](https://www.usenix.org/legacy/events/sec10/tech/full_papers/Rouf.pdf)
* ["TPMS Receiver Hacking". Alexander Arnold and Stephanie Piscitelli. Worcester Polytechnic Institute. 2015 (archived)](http://web.archive.org/web/20211020055613/https://web.wpi.edu/Pubs/E-project/Available/E-project-091115-154458/unrestricted/MQP_piscitelli_arnold_2015.pdf)
* ["Vehicle Identification and Route Reconstruction via TPMS Data Leakage". Kenneth Hacker, Scott Graham and Stephen Dunlap. Critical Infrastructure Protection XIII, IFIP. 2019](https://link.springer.com/chapter/10.1007/978-3-030-34647-8_7)
* ["Your car's tire sensors could be used to track you". IMDEA Networks Institute. 2026](https://networks.imdea.org/your-cars-tire-sensors-could-be-used-to-track-you/)
* ["Can't Hide Your Stride: Inferring Car Movement Patterns from Passive TPMS Measurements". Yago Lizarribar, Alessio Scalingi, Domenico Giustiniano and others. IEEE WONS. 2026](https://orbilu.uni.lu/handle/10993/67982)
* "UN Regulation No. 141. Uniform provisions concerning the approval of vehicles with regard to their Tyre Pressure Monitoring Systems (TPMS)". UNECE.
