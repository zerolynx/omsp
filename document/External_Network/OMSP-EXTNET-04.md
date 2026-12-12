# [OMSP-EXTNET-04] Telematics back end and APIs

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing, Trains | Remote | Not applicable |

## Summary

Every connected vehicle talks to a back end operated by the manufacturer or by a supplier. The back end receives data from the vehicles (location, status, diagnostics), sends them commands, manages their certificates and serves the APIs used by the mobile applications, dealers, fleet customers and third party services.

Because one back end serves every vehicle of a brand, a single vulnerability in it can affect millions of vehicles at once. Public research in recent years has shown that this is one of the most effective ways to attack connected vehicles.

## Test Objectives

* Identify the back end services and APIs used by the vehicle, the applications and partners.
* Determine whether every API enforces authentication and authorization at the level of each vehicle.
* Determine whether internal and partner portals are protected.
* Determine whether vehicles authenticate the back end and vice versa.

## How to Test

Test the back end only within the scope agreed in writing with its owner, with test accounts and test vehicles.

### OMSP-EXTNET-04.1 API inventory

List the APIs used by the mobile application, the vehicle, dealer tools and partner integrations, including older versions that may still be active.

**Expected result.** Every exposed API is documented, and old versions are retired.

### OMSP-EXTNET-04.2 Object level authorization

Check whether requests that include a VIN, a vehicle identifier or a user identifier are authorized against the authenticated user, following the OWASP API Security Top 10.

**Expected result.** A user can only read data from and send commands to the vehicles linked to their account.

### OMSP-EXTNET-04.3 Dealer, fleet and partner portals

Review the authentication and authorization of portals used by dealers, fleet managers, call centers and partners, which often have access to any vehicle of the brand.

**Expected result.** These portals use multi factor authentication, restrict access to the vehicles each organization manages and log every access.

### OMSP-EXTNET-04.4 Vehicle to back end authentication

Check how vehicles authenticate to the back end and how they validate it (certificates per vehicle, certificate pinning, revocation).

**Expected result.** Mutual TLS with a unique certificate per vehicle, stored in hardware, and revocation of compromised vehicles.

### OMSP-EXTNET-04.5 Data minimization

Review which data each API returns and whether personal data (location history, owner identity) is exposed more than needed.

**Expected result.** APIs return only the data needed by each client, and location data is protected.

## Remediation

* Keep an API inventory and retire old versions.
* Authorize every request at the level of the vehicle and the user.
* Protect partner and dealer portals with multi factor authentication and least privilege.

## Tools

* An intercepting proxy for HTTP, WebSocket and MQTT traffic.
* [Frida](https://frida.re/), to observe the API calls made by mobile applications.

## References

* ["OWASP API Security Top 10 2023". OWASP](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
* ["UN Regulation No. 155. Cyber security and cyber security management system". UNECE](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-155-cyber-security-and-cyber-security)
