# [OMSP-SENSOR-04] Security cameras

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing, Trains | Short range, Remote | Stationary, In motion |

## Summary

Security cameras have been used for many years on board trains to monitor passengers and protect staff. Cars now also include them to watch their surroundings while parked (sentry or guard modes) and to record the road while driving (dashcams), and some vehicles have interior cameras that monitor the driver.

An attacker can try to disable the cameras, prevent alerts from reaching the owner or the operator, or access the recordings, which contain personal data.

![OMSP](/images/jamming.png)

Example of a barrage jammer. Image from [MathWorks](https://es.mathworks.com/help/phased/ug/barrage-jammer.html).

## Test Objectives

* Identify the cameras, how they are connected and where recordings are stored.
* Determine whether cameras and alerts can be disabled without detection.
* Determine whether recordings are protected against unauthorized access.

## How to Test

### OMSP-SENSOR-04.1 Wireless cameras

For cameras connected by Wi-Fi or radio, check in a shielded enclosure whether jamming or deauthentication frames interrupt them and whether the loss is detected.

**Expected result.** Cameras that protect safety or security are wired. If they are wireless, the connection uses WPA3 with protected management frames, and loss of connection raises an alert.

### OMSP-SENSOR-04.2 Alerts

Trigger an alarm event while the cellular connection is unavailable, and check whether the alert is delivered later and whether the event is recorded locally.

**Expected result.** Alerts are queued and delivered when the connection is restored, and the loss of connection is reported.

### OMSP-SENSOR-04.3 Recordings

Check where recordings are stored (USB drive, internal storage, cloud), whether they are encrypted and who can access them.

**Expected result.** Recordings are encrypted, access is limited to authorized users, and retention follows the applicable data protection rules.

## Remediation

* Wire security cameras or protect wireless links with WPA3 and protected management frames.
* Queue alerts and report loss of connectivity.
* Encrypt recordings and restrict access to them.

## Tools

* [ESP8266 Deauther](https://github.com/SpacehuhnTech/esp8266_deauther), to test the resistance of 802.11 networks to deauthentication with an inexpensive ESP8266 board.
* [HackRF One](https://greatscottgadgets.com/hackrf/), receive and transmit (1 MHz to 6 GHz), half duplex.

## References

* ["Guidelines 01/2020 on processing personal data in the context of connected vehicles and mobility related applications". European Data Protection Board. 2021](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-012020-processing-personal-data-context_en)
