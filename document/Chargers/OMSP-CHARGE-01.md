# [OMSP-CHARGE-01] Car

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing | Physical | Charging |

## Summary

During a charging session the vehicle and the charging point exchange information such as the maximum current, the energy requested, the departure time, the price and, with Plug and Charge, the contract certificate that identifies who pays. In DC charging this exchange uses high level communication over the power line (DIN SPEC 70121, ISO 15118-2 or ISO 15118-20).

The charging inlet is a physical interface of the vehicle that is exposed to any charging point the vehicle connects to, including a malicious one. This control evaluates the vehicle side of that communication.

![OMSP](/images/carcharger.jpg)

## Test Objectives

* Identify the charging protocols the vehicle supports and whether it falls back to less secure ones.
* Determine whether communication with the charging point is encrypted and authenticated.
* Determine whether the vehicle validates the values it receives from the charging point.
* Determine whether the charging interface can be used to reach other vehicle networks.

## How to Test

### OMSP-CHARGE-01.1 Protocol negotiation

Using a charging point emulator in a laboratory, record the supported application protocols the vehicle offers and check whether it accepts a downgrade to a protocol without TLS.

**Expected result.** When ISO 15118-20 is supported, TLS 1.3 is used and the vehicle does not silently fall back to unencrypted protocols for Plug and Charge.

### OMSP-CHARGE-01.2 Certificate handling

Check how the vehicle validates the charging point certificate (trust anchors, expiry, revocation) and how contract certificates are installed, stored and protected.

**Expected result.** The vehicle validates the full chain against the V2G root certificates, and private keys are stored in a secure element or equivalent.

### OMSP-CHARGE-01.3 Input validation

From the emulator, send out of range, malformed or inconsistent parameters (current limits, voltages, timestamps, tariffs) and observe how the vehicle reacts.

**Expected result.** The vehicle rejects invalid values, stops the session safely and logs the event. The battery management system never exceeds its own limits.

### OMSP-CHARGE-01.4 Segregation from other networks

Identify which ECU handles charging communication and whether it is connected to other vehicle networks. Check whether messages received from the charging point can reach other ECUs.

**Expected result.** The charging communication controller is isolated from safety relevant networks by a gateway that filters traffic.

## Remediation

* Support ISO 15118-20 with TLS 1.3 and disable unencrypted fallback for authenticated sessions.
* Store contract keys in a secure element.
* Validate every value received from the charging point against the vehicle's own limits.

## Tools

* [Wireshark](https://www.wireshark.org/), with the V2G dissectors, to analyze the high level communication.
* A HomePlug Green PHY modem to capture power line communication in the laboratory.

## References

* "ISO 15118-20:2022 Road vehicles. Vehicle to grid communication interface. Part 20, 2nd generation network layer and application layer requirements". ISO.
* ["EV Charging Systems. Security Requirements". ElaadNL and NKL. 2016 (archived)](http://web.archive.org/web/20190507053236/http://www.nklnederland.nl/kennisloket/wp-content/uploads/2016/10/Security_Requirements_Charge_Points_v1.0_april2016.pdf)
