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

## Test Objectives

* Identify the frequency, modulation and message format of the sensors.
* Determine whether the receiver accepts messages from sensors that are not paired with the vehicle or with forged values.
* Determine how the vehicle behaves when sensor signals are lost.
* Determine whether sensor identifiers allow the vehicle to be tracked.
* Determine whether sensors can be learned without authorization and whether the receiver is robust against malformed messages.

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

**Expected result.** Ideally, messages are authenticated. At least, the vehicle only accepts the identifiers of its own sensors.

### OMSP-SENSOR-01.2 Spoofing

**Level.** L3

Inside a shielded enclosure, check whether the receiver accepts messages with the identifier of a paired sensor and forged pressure or temperature values, and observe the warnings shown to the driver.

**Evidence.** Messages transmitted, warnings displayed and diagnostic trouble codes recorded.

**Expected result.** The receiver detects inconsistent messages (for example, duplicated messages with different values or impossible changes, or values that do not match the wheel speed information) and does not show false warnings, or shows a system fault instead.

### OMSP-SENSOR-01.3 Loss of signal

**Level.** L2

Prevent the receiver from receiving one or all of the sensors (for example, by shielding them) and observe the reaction.

**Evidence.** Time until a fault is shown, the warnings displayed and any change in the vehicle behavior.

**Expected result.** The vehicle shows a TPMS fault warning and does not take any action that affects driving.

### OMSP-SENSOR-01.4 Tracking

**Level.** L2

Check whether the identifiers of the sensors are fixed, from which distance they can be received outside the vehicle, and whether they change over time.

**Evidence.** Identifiers captured in different sessions and the maximum reception distance observed.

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

## Remediation

* Authenticate TPMS messages where the protocol allows it, and check their plausibility against the wheel speed information.
* Treat loss of TPMS data as a fault, never as a reason to change the vehicle behavior.
* Restrict sensor learning to workshop procedures or deliberate driver actions.
* Validate every field of the received messages before using it.
* Use rotating identifiers or reduce the information broadcast by the sensors where the design allows it.

## Tools

* [rtl_433](https://github.com/merbanan/rtl_433), which decodes the messages of many TPMS sensors with an RTL-SDR receiver.
* [Universal Radio Hacker](https://github.com/jopohl/urh), to investigate unknown protocols.
* [HackRF One](https://greatscottgadgets.com/hackrf/), receive and transmit (1 MHz to 6 GHz), half duplex, for tests inside a shielded enclosure.

## References

* ["Security and Privacy Vulnerabilities of In-Car Wireless Networks: A Tire Pressure Monitoring System Case Study". Ishtiaq Rouf and others. USENIX Security. 2010](https://www.usenix.org/legacy/events/sec10/tech/full_papers/Rouf.pdf)
* ["TPMS Receiver Hacking". Alexander Arnold and Stephanie Piscitelli. Worcester Polytechnic Institute. 2015 (archived)](http://web.archive.org/web/20211020055613/https://web.wpi.edu/Pubs/E-project/Available/E-project-091115-154458/unrestricted/MQP_piscitelli_arnold_2015.pdf)
* ["Your car's tire sensors could be used to track you". IMDEA Networks Institute. 2026](https://networks.imdea.org/your-cars-tire-sensors-could-be-used-to-track-you/)
* "UN Regulation No. 141. Uniform provisions concerning the approval of vehicles with regard to their Tyre Pressure Monitoring Systems (TPMS)". UNECE.
