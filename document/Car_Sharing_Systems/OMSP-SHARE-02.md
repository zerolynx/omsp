# [OMSP-SHARE-02] Fleet management platform

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Car sharing | Remote | Not applicable |

## Summary

The car sharing operator manages the fleet from a central platform. It is made of a back end that talks to the on board units, an API used by the mobile application and a web panel for operators and maintenance staff. From this panel an operator can usually locate every vehicle, open it, immobilize it and change its configuration.

A vulnerability in this platform can affect the whole fleet at once, which makes it one of the most critical assets of a car sharing service.

## Test Objectives

* Determine whether a user can access vehicles, rentals or personal data of other users.
* Determine whether operator functions are protected by strong authentication and authorization.
* Determine whether the channel between the platform and the vehicles is authenticated in both directions.

## How to Test

### OMSP-SHARE-02.1 User API authorization

Using two test accounts, check whether one user can read or change the rentals, invoices, location or vehicle commands of the other by changing identifiers in API requests.

**Expected result.** Every request is authorized against the identity of the user and the state of the rental.

### OMSP-SHARE-02.2 Operator panel

Check how operators authenticate (multi factor authentication, single sign on), which roles exist, whether sensitive actions such as remote opening or immobilization require a reason and whether they are logged.

**Expected result.** Operators use multi factor authentication, roles follow least privilege and every remote action is logged with the operator's identity.

### OMSP-SHARE-02.3 Platform to vehicle channel

Review how on board units authenticate to the platform and how the platform authenticates to them, including certificate management and what happens when a unit is decommissioned.

**Expected result.** Mutual TLS with one certificate per unit, and revocation of decommissioned units.

### OMSP-SHARE-02.4 Rental business rules

Check the rules that protect the business, such as starting several rentals at once, ending a rental outside the allowed area, manipulating the reported fuel or battery level, or reusing promotional codes.

**Expected result.** Rules are enforced by the back end with data reported by the vehicle, not by the mobile application.

## Remediation

* Apply object level authorization to every API endpoint.
* Require multi factor authentication for operators and log every remote action.
* Use one identity per on board unit and revoke it when the unit leaves the fleet.

## Tools

* [Frida](https://frida.re/), a dynamic instrumentation toolkit for mobile applications.
* An intercepting proxy for HTTP and WebSocket traffic.

## References

* ["OWASP API Security Top 10 2023". OWASP](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
* ["OWASP Web Security Testing Guide". OWASP](https://owasp.org/www-project-web-security-testing-guide/)
