# [OMSP-SHARE-02] Fleet management platform

| Attribute | Value |
|---|---|
| Applies to | Car sharing |
| Attack vector | Remote |
| Vehicle state | Stationary, In motion, Not applicable |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.1, 4.3.4, 4.3.5 |

## Summary

The car sharing operator manages the fleet from a central platform. It is usually made of an API used by the customer app, a back end that talks to the on board units over a cellular link (often with MQTT or a proprietary protocol over TLS), a web panel for customer service and fleet managers, an app for field staff who clean, refuel, charge and relocate vehicles, and integrations with payment providers, identity and driving licence checks, insurers, cities and, more and more, the connected car APIs of vehicle manufacturers. From the operator panel an employee can usually locate every vehicle, open it, immobilize it and change its configuration.

A vulnerability in this platform can affect the whole fleet at once, which makes it one of the most critical assets of a car sharing service. Public research on vehicle back ends has repeatedly found administration panels, dealer portals and telematics APIs where a single flaw gave control of large numbers of vehicles, including their location and remote opening and starting. The OWASP API Security Top 10 2023 describes the weaknesses found most often in this kind of platform, such as broken object level authorization, broken authentication, broken function level authorization and unrestricted access to sensitive business flows.

The figure shows the main components of a fleet management platform.

```mermaid
flowchart LR
    APP["Customer app"] -- "User API<br/>SHARE-02.1, 02.4" --> API["API gateway"]
    STAFF["Field staff app"] -- "Staff API<br/>SHARE-02.2" --> API
    PANEL["Operator panel"] -- "Single sign on with MFA<br/>SHARE-02.2" --> ADMIN["Administration back end"]
    API --> CORE["Rental and fleet services<br/>SHARE-02.5, 02.6"]
    ADMIN --> CORE
    CORE -- "Commands and telemetry<br/>mutual TLS<br/>SHARE-02.3" --> OBU["On board units"]
    CORE --> EXT["Payments, identity checks,<br/>insurers, manufacturer APIs"]
```

## Threats

* A user reads or changes the rentals, invoices, location or vehicle commands of other users.
* An attacker with a stolen operator or staff account, or a flaw in the panel, opens, starts or immobilizes vehicles.
* A forged on board unit connects to the platform, or a forged platform sends commands to the units.
* Business rules are abused to rent without paying, to skip identity checks or to obtain promotions repeatedly.
* A single command or flaw affects every vehicle of the fleet at once.
* Location and trip histories of users are exposed or kept longer than needed.

## Test Objectives

* Determine whether a user can access the vehicles, rentals or personal data of other users.
* Determine whether operator and staff functions are protected by strong authentication and authorization.
* Determine whether the channel between the platform and the vehicles is authenticated in both directions.
* Determine whether business rules and fleet wide operations are enforced by the back end.
* Determine whether location and trip data are protected and minimized.

## Before You Start

* **Access.** Two or more customer accounts, operator and staff accounts for each role in a test or staging environment, and a test vehicle or a simulated on board unit.
* **Information.** API documentation, the list of roles and their rights, the business rules of the service and the protocol between the platform and the units.
* **Equipment.** An intercepting proxy for HTTP and WebSocket traffic, a dynamic instrumentation toolkit for the mobile apps and API testing tools.
* **Safety.** Remote commands affect real vehicles that may be in use. Only send commands to vehicles reserved for the assessment, and never immobilize a vehicle that is being driven.

## How to Test

### OMSP-SHARE-02.1 User API authorization

**Level.** L1

Using two customer accounts, check whether one user can read or change the rentals, invoices, location, payment methods or vehicle commands of the other by changing identifiers in API requests, and whether the API accepts commands for a vehicle outside the user's rental.

**Evidence.** Requests and responses for each object type and command tested.

**Expected result.** Every request is authorized against the identity of the user and the state of the rental, and vehicle commands are only accepted for the vehicle of the active rental.

### OMSP-SHARE-02.2 Operator panel

**Level.** L2

Check how operators and field staff authenticate (multi factor authentication, single sign on), which roles exist, whether customer accounts can reach staff functions, whether sensitive actions such as remote opening or immobilization require a reason, and whether they are logged.

**Evidence.** Authentication settings, the matrix of roles and functions, and the log entries generated by test actions.

**Expected result.** Operators use multi factor authentication, roles follow least privilege, staff functions are not reachable with customer accounts, and every remote action is logged with the identity of the operator and the reason.

### OMSP-SHARE-02.3 Platform to vehicle channel

**Level.** L2

Review how on board units authenticate to the platform and how the platform authenticates to them, including certificate management, the uniqueness of the credentials of each unit, and what happens when a unit is decommissioned or stolen.

**Evidence.** Description of the authentication, the result of connecting with the identity of another unit, and the revocation procedure.

**Expected result.** Mutual TLS with a certificate unique to each unit, the identity of the unit is checked against the vehicle it belongs to, and decommissioned or stolen units are revoked.

### OMSP-SHARE-02.4 Rental business rules

**Level.** L1

Check the rules that protect the business, such as starting several rentals at once, ending a rental outside the allowed area, skipping the identity or driving licence check, manipulating the reported fuel or battery level, extending a rental after the payment has failed, or reusing promotional codes with new accounts.

**Evidence.** Description of each rule tested and the requests used to test it.

**Expected result.** Rules are enforced by the back end with data reported by the vehicle, not by the mobile application.

### OMSP-SHARE-02.5 Fleet wide commands

**Level.** L2

Review which roles and integrations can send commands, configuration changes or firmware updates to many vehicles at once, and how those operations are approved, limited and logged.

**Evidence.** List of bulk operations, the roles allowed to run them, the approval workflow and the log of a test operation on test vehicles.

**Expected result.** Bulk operations require a privileged role, a second approval and full logging, are rate limited and rolled out in stages, and cannot immobilize vehicles in motion.

### OMSP-SHARE-02.6 Location and trip data protection

**Level.** L2

Check who can see the current location and the trip history of vehicles and users, how long that data is kept, whether it is linked to the identity of the user after the rental ends, and whether access by staff and partners is logged.

**Evidence.** Data retention settings, the roles with access to location data, and the log of a test access.

**Expected result.** Location data is only available to roles that need it, is separated from the identity of the user or deleted after the retention period, and every access is logged, in line with the EDPB guidelines on connected vehicles.

## Remediation

* Apply object level and function level authorization to every API endpoint.
* Require multi factor authentication for operators and staff, and log every remote action with its reason.
* Use one identity per on board unit, bind it to the vehicle and revoke it when the unit leaves the fleet.
* Enforce business rules on the back end with data reported by the vehicle.
* Protect fleet wide operations with approvals, rate limits and staged rollouts.
* Minimize and protect location and trip data.

## Tools

* [Frida](https://frida.re/), a dynamic instrumentation toolkit for mobile applications.
* [mitmproxy](https://www.mitmproxy.org/), an open source intercepting proxy for HTTP and WebSocket traffic.
* [Schemathesis](https://github.com/schemathesis/schemathesis), which generates API tests from OpenAPI and GraphQL schemas.
* [jwt_tool](https://github.com/ticarpi/jwt_tool), a toolkit to test the validation of JSON Web Tokens.

## References

* ["OWASP Top 10 API Security Risks 2023". OWASP. 2023](https://api-security.owasp.org/editions/2023/en/0x11-t10/)
* ["OWASP Web Security Testing Guide". OWASP](https://owasp.org/projects/web-security-testing-guide)
* ["Web Hackers vs. The Auto Industry". Sam Curry et al. 2023](https://samcurry.net/web-hackers-vs-the-auto-industry)
* ["Hacking Kia. Remotely Controlling Cars With Just a License Plate". Sam Curry et al. 2024](https://samcurry.net/hacking-kia)
* ["Hacking Subaru. Tracking and Controlling Cars via the STARLINK Admin Panel". Sam Curry and Shubham Shah. 2025](https://samcurry.net/hacking-subaru)
* ["Guidelines 01/2020 on processing personal data in the context of connected vehicles and mobility related applications". EDPB. 2021](https://www.edpb.europa.eu/documents/guideline/guidelines-012020-on-processing-personal-data-in-the-context-of-connected_en)
