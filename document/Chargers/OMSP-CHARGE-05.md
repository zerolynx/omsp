# [OMSP-CHARGE-05] Charging back end and roaming

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Charging infrastructure | Remote | Not applicable |

## Summary

Charging point operators manage their charging points from a central management system (CSMS). The CSMS receives OCPP connections from every charging point, sets charging profiles, pushes firmware updates and exchanges sessions and tariffs with roaming platforms and mobility service providers through protocols such as OCPI. With Plug and Charge, the operator also takes part in a public key infrastructure that issues certificates to vehicles and charging points.

Because one CSMS can control the power drawn by thousands of charging points at the same time, a compromise can have consequences beyond fraud, including effects on the stability of the local electricity grid.

## Test Objectives

* Determine whether only legitimate charging points can connect to the CSMS.
* Determine whether operator functions that change charging profiles or firmware are protected.
* Determine whether roaming interfaces authenticate and authorize partners.

## How to Test

### OMSP-CHARGE-05.1 Charging point authentication

Check how the CSMS authenticates charging points (security profile, certificates, passwords) and whether a client can connect with the identity of another charging point.

**Expected result.** Each charging point has its own credentials or certificate, and the identity in the OCPP messages must match the authenticated one.

### OMSP-CHARGE-05.2 Mass operations

Review which roles can send charging profiles, remote start and stop commands, configuration changes or firmware updates to many charging points at once, and how those operations are approved and logged.

**Expected result.** Mass operations require a privileged role, a second approval and full logging. Rate limits prevent sudden changes of the total load.

### OMSP-CHARGE-05.3 Roaming interfaces

Check the OCPI or equivalent interfaces for token management, authorization between partners and exposure of session data of other operators' users.

**Expected result.** Each partner can only access its own tokens, sessions and tariffs.

### OMSP-CHARGE-05.4 Plug and Charge certificates

Review how contract and charging point certificates are issued, renewed and revoked.

**Expected result.** Certificate issuance requires authentication of the requester, and revocation is checked before authorizing a session.

## Remediation

* Use OCPP security profile 3 for every charging point.
* Protect mass operations with approval workflows and rate limits.
* Apply least privilege to roaming partners.

## Tools

* [Wireshark](https://www.wireshark.org/), which includes an OCPP dissector.

## References

* ["Open Charge Point Protocol". Open Charge Alliance](https://openchargealliance.org/protocols/open-charge-point-protocol/)
* ["Open Charge Point Interface (OCPI)". EVRoaming Foundation](https://evroaming.org/ocpi/)
* ["OWASP API Security Top 10 2023". OWASP](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
