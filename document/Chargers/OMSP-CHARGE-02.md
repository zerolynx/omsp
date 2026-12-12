# [OMSP-CHARGE-02] Charger points

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Charging infrastructure | Physical, Short range, Remote | Charging, Not applicable |

## Summary

A charging point is an embedded computer connected to the electrical grid, to the vehicle and to the operator's back end, usually through a cellular modem or Ethernet. It often offers local interfaces for installers, such as a web page, a Bluetooth application, a USB port or a debug port on the board, and it is installed in public places where anybody can touch it.

![OMSP](/images/charger.png)

## Test Objectives

* Determine whether the charging point is protected against physical tampering.
* Determine whether its local and remote management interfaces require authentication.
* Determine whether communication with the back end is encrypted and authenticated.
* Determine whether its firmware and configuration are protected.

## How to Test

### OMSP-CHARGE-02.1 Physical security

Check the enclosure, the locks, the tamper detection and the exposed ports (Ethernet, USB, debug headers, SIM slot).

**Expected result.** Opening the enclosure is detected and reported to the back end. Debug interfaces are disabled in production.

### OMSP-CHARGE-02.2 Local management interfaces

Review the installer interfaces (web, Bluetooth, USB, serial console) for default credentials, missing authentication and functions that change electrical parameters.

**Expected result.** Each charging point has unique credentials, and changing electrical limits requires authenticated and logged access.

### OMSP-CHARGE-02.3 Communication with the back end

Identify the OCPP version and security profile in use and check whether traffic can be read or modified. OCPP 2.0.1 defines three security profiles (basic authentication without TLS, basic authentication with TLS, and TLS with client certificates).

**Expected result.** Security profile 3 (mutual TLS with a certificate per charging point) or, at least, profile 2. Messages that change the charging profile are accepted only from the authenticated back end.

### OMSP-CHARGE-02.4 Internet exposure

Check whether management services of the charging point are reachable from the Internet or from the cellular network.

**Expected result.** No management service is exposed. The charging point only initiates outbound connections to its back end.

### OMSP-CHARGE-02.5 Firmware and updates

Check whether firmware updates are signed, whether the bootloader verifies them, and whether the firmware can be extracted and modified through physical access.

**Expected result.** Secure boot and signed updates, as required by OCPP 2.0.1 for secure firmware updates.

### OMSP-CHARGE-02.6 Electrical safety functions

Review, together with the manufacturer, which safety functions (overcurrent, overtemperature, ground fault, emergency stop) depend on software and whether they can be changed remotely.

**Expected result.** Electrical protection does not depend only on configurable software. Hardware protections remain active regardless of the configuration received.

## Remediation

* Use OCPP 2.0.1 security profile 3 and signed firmware updates.
* Disable debug ports and default credentials before deployment.
* Keep electrical safety protections in hardware.

## Tools

* [Wireshark](https://www.wireshark.org/), which includes an OCPP dissector.
* [OpenOCD](https://openocd.org/), for on chip debugging of the controller board in the laboratory.

## References

* ["Charging infrastructure for electric cars: expansion instead of security". Mathias Dalheimer. 34C3. 2017](https://www.youtube.com/watch?v=szYeqOIQ9Bw)
* ["Open Charge Point Protocol". Open Charge Alliance](https://openchargealliance.org/protocols/open-charge-point-protocol/)
* ["EV Charging Systems. Security Requirements". ElaadNL and NKL. 2016 (archived)](http://web.archive.org/web/20190507053236/http://www.nklnederland.nl/kennisloket/wp-content/uploads/2016/10/Security_Requirements_Charge_Points_v1.0_april2016.pdf)
