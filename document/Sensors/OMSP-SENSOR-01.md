# [OMSP-SENSOR-01] Tire pressure monitoring system (TPMS)

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing | Short range | Stationary, In motion |

## Summary

A tire pressure monitoring system (TPMS) monitors the air pressure inside the tires and warns the driver when it drops, to prevent accidents. Direct TPMS uses a sensor inside each wheel that transmits the pressure, the temperature and a unique identifier by radio (usually at 315 or 433 MHz), and it is mandatory for new cars in the EU and the United States.

Most TPMS protocols are not encrypted or authenticated. A poor implementation can be used to show a false flat tire, which could lead the driver to stop in a dangerous place, and the fixed identifiers of the sensors can be used to track a vehicle.

![OMSP](/images/tpms.jpg)

Image from tirereview.com.

## Test Objectives

* Identify the frequency, modulation and message format of the sensors.
* Determine whether the receiver accepts messages from sensors that are not paired with the vehicle or with forged values.
* Determine how the vehicle behaves when sensor signals are lost.
* Determine whether sensor identifiers allow the vehicle to be tracked.

## How to Test

Transmissions in this control must be done inside a shielded enclosure or with a cabled setup, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

### OMSP-SENSOR-01.1 Message analysis

Capture the messages sent by the sensors and decode their format.

**Expected result.** Ideally, messages are authenticated. At least, the vehicle only accepts the identifiers of its own sensors.

### OMSP-SENSOR-01.2 Spoofing

Send messages with the identifier of a paired sensor and forged pressure or temperature values, and observe the warnings shown to the driver.

**Expected result.** The receiver detects inconsistent messages (for example, duplicated messages with different values or impossible changes) and does not show false warnings, or shows a system fault instead.

### OMSP-SENSOR-01.3 Loss of signal

Prevent the receiver from receiving one or all of the sensors (for example, by shielding them) and observe the reaction.

**Expected result.** The vehicle shows a TPMS fault warning and does not take any action that affects driving.

### OMSP-SENSOR-01.4 Tracking

Check whether the identifiers of the sensors are fixed and can be read from outside the vehicle.

**Expected result.** The privacy risk is documented and, where possible, identifiers are protected.

## Remediation

* Authenticate TPMS messages and check their plausibility.
* Treat loss of TPMS data as a fault, never as a reason to change the vehicle behavior.

## Tools

* [rtl_433](https://github.com/merbanan/rtl_433), which decodes the messages of many TPMS sensors with an RTL-SDR receiver.
* [Universal Radio Hacker](https://github.com/jopohl/urh), to investigate unknown protocols.

## References

* ["Security and Privacy Vulnerabilities of In-Car Wireless Networks: A Tire Pressure Monitoring System Case Study". Ishtiaq Rouf and others. USENIX Security. 2010](https://www.usenix.org/legacy/events/sec10/tech/full_papers/Rouf.pdf)
* ["TPMS Receiver Hacking". Alexander Arnold and Stephanie Piscitelli. Worcester Polytechnic Institute. 2015 (archived)](http://web.archive.org/web/20211020055613/https://web.wpi.edu/Pubs/E-project/Available/E-project-091115-154458/unrestricted/MQP_piscitelli_arnold_2015.pdf)
