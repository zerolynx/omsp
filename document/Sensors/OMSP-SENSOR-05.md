# [OMSP-SENSOR-05] External beacons

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Trains | Short range | In motion |

## Summary

In railways, trackside beacons have been used for decades to tell trains about the state of the line. In Europe, the European Train Control System (ETCS), part of the European Rail Traffic Management System (ERTMS), uses Eurobalises placed between the rails. When a train passes over a balise, the balise sends a telegram with information such as the position, the gradient and speed restrictions, and the on board unit uses it, together with the movement authorities received from the radio block center, to supervise the speed of the train. Many lines also use older national systems with their own beacons.

Roads are also starting to use beacons. Road side units broadcast information about hazards, roadworks and traffic lights through V2X communications, which are covered in [OMSP-EXTNET-06](../External_Network/OMSP-EXTNET-06.md).

If a vehicle accepts information from a beacon without verifying it, an attacker could impersonate a beacon to change the expected behavior of the vehicle, and malformed data could be an entry point to inject malicious code into the on board unit.

## Test Objectives

* Identify the beacons the vehicle reads and the data they provide.
* Determine whether the on board unit verifies the integrity and plausibility of the data received.
* Determine whether malformed data can affect the on board unit.

## How to Test

Railway tests must only be performed on test tracks or test benches, with the authorization of the infrastructure manager and the railway undertaking, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

### OMSP-SENSOR-05.1 Data integrity

On a test bench, check whether the on board unit verifies the integrity of beacon telegrams and whether it detects telegrams that do not match the expected sequence of beacons (linking).

**Expected result.** The on board unit detects unexpected or missing beacons and reacts with the safe reaction defined by the system specification.

### OMSP-SENSOR-05.2 Plausibility

Check whether the on board unit compares the information received with the information it already has (route, position, speed restrictions).

**Expected result.** Implausible information is rejected and reported.

### OMSP-SENSOR-05.3 Malformed data

On a test bench, send malformed telegrams and check the robustness of the on board unit.

**Expected result.** Malformed data is rejected without affecting the operation of the unit.

## Remediation

* Use beacon linking and plausibility checks.
* Validate all data received from beacons before processing it.

## Tools

## References

* ["The European Rail Traffic Management System (ERTMS)". European Union Agency for Railways](https://www.era.europa.eu/domains/infrastructure/european-rail-traffic-management-system-ertms_en)
* ["CYRail Recommendations on cybersecurity of rail signalling and communication systems". CYRail Consortium. 2018 (archived)](http://web.archive.org/web/20240614150331/https://cyrail.eu/IMG/pdf/final_recommendations_cyrail.pdf)
