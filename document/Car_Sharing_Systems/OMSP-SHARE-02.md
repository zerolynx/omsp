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
    CORE -- "Integrations<br/>SHARE-02.7, 02.8" --> EXT["Payments, identity checks,<br/>insurers, manufacturer APIs"]
```

## Threats

* A user reads or changes the rentals, invoices, location or vehicle commands of other users.
* An attacker with a stolen operator or staff account, or a flaw in the panel, opens, starts or immobilizes vehicles.
* A forged on board unit connects to the platform, or a forged platform sends commands to the units.
* Business rules are abused to rent without paying, to skip identity checks or to obtain promotions repeatedly.
* A single command or flaw affects every vehicle of the fleet at once.
* Location and trip histories of users are exposed or kept longer than needed.
* Fraudsters open accounts with stolen identities or payment cards and use rented vehicles for other crimes.

## Case Studies

* **Fraudulent rentals in a free floating service (2019).** A car sharing operator temporarily suspended its service in Chicago after as many as 100 vehicles were reported missing or stolen, and police arrested 21 people, one of them charged with identity theft and counterfeiting of payment cards. The company stated that it had not been hacked and that the incident was fraud. Test cases [OMSP-SHARE-02.4](#omsp-share-024-rental-business-rules) and [OMSP-SHARE-02.7](#omsp-share-027-account-fraud-and-identity-verification) check the controls that limit this kind of fraud.
* **Fleet telematics administration panel (2023).** Sam Curry and colleagues found SQL injection and an authorization bypass in a telematics provider that gave full access to an administration panel able to send commands such as unlock and disable starter to an estimated 15.5 million vehicles, read their location, update device firmware and take over fleets that included police and ambulance services. Test cases [OMSP-SHARE-02.2](#omsp-share-022-operator-panel) and [OMSP-SHARE-02.5](#omsp-share-025-fleet-wide-commands) target this exposure.
* **Employee panel of a connected vehicle service (2025).** Sam Curry and Shubham Shah reset the password of an employee account of a manufacturer's connected services panel without a confirmation token, bypassed its second factor because it was only enforced in the browser, and could then take over vehicles from a licence plate or a last name and retrieve a year of location history. Test cases [OMSP-SHARE-02.2](#omsp-share-022-operator-panel), [OMSP-SHARE-02.6](#omsp-share-026-location-and-trip-data-protection) and [OMSP-SHARE-02.8](#omsp-share-028-manufacturer-and-third-party-integrations) cover this path.
* **Location data of hundreds of thousands of vehicles (2024).** The Chaos Computer Club reported that a vehicle manufacturer group collected precise location data of hundreds of thousands of vehicles, kept it for long periods and left it reachable without protection on the Internet, including the movements of fleet vehicles such as 35 electric patrol cars of the Hamburg police. Test cases [OMSP-SHARE-02.6](#omsp-share-026-location-and-trip-data-protection) and [OMSP-SHARE-02.8](#omsp-share-028-manufacturer-and-third-party-integrations) check how such data is minimized and protected.

## Test Objectives

* Determine whether a user can access the vehicles, rentals or personal data of other users.
* Determine whether operator and staff functions are protected by strong authentication and authorization.
* Determine whether the channel between the platform and the vehicles is authenticated in both directions.
* Determine whether business rules and fleet wide operations are enforced by the back end.
* Determine whether location and trip data are protected and minimized.
* Determine whether account opening resists fraud and whether integrations with manufacturers and other third parties are limited and protected.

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

**Example.** An excerpt with placeholder identifiers where user B sends an open command for the vehicle rented by user A is a Fail.

```http
POST /api/v2/vehicles/VH-0001/commands HTTP/1.1
Authorization: Bearer <token of user B>
{"command":"unlock"}

HTTP/1.1 202 Accepted
{"vehicle":"VH-0001","command":"unlock","status":"queued"}
```

**Expected result.** Every request is authorized against the identity of the user and the state of the rental, and vehicle commands are only accepted for the vehicle of the active rental.

### OMSP-SHARE-02.2 Operator panel

**Level.** L2

Check how operators and field staff authenticate (multi factor authentication, single sign on), which roles exist, whether customer accounts can reach staff functions, whether sensitive actions such as remote opening or immobilization require a reason, and whether they are logged.

**Evidence.** Authentication settings, the matrix of roles and functions, and the log entries generated by test actions.

**Example.** A matrix with one row per role (customer service, field staff, fleet manager, administrator) and one column per sensitive function (locate, open, immobilize, change configuration, export data), where each cell records whether the function is allowed, whether a reason is required and whether the action appears in the log. A second factor that is only enforced by the browser and can be skipped by calling the back end directly is a Fail.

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

**Example.** A table with one row per rule (one active rental per account, return area, licence check before the first rental, payment before extension, single use of promotional codes) and columns for where the rule is enforced, the result of the test and the evidence reference. A rule enforced only in the mobile application is a Fail.

**Expected result.** Rules are enforced by the back end with data reported by the vehicle, not by the mobile application.

### OMSP-SHARE-02.5 Fleet wide commands

**Level.** L2

Review which roles and integrations can send commands, configuration changes or firmware updates to many vehicles at once, and how those operations are approved, limited and logged.

**Evidence.** List of bulk operations, the roles allowed to run them, the approval workflow and the log of a test operation on test vehicles.

**Example.** A test operation that sends an immobilize command to a group of test vehicles from a single operator account, without a second approval, and that the platform would have applied to the whole fleet if the filter had been empty, is a Fail.

**Expected result.** Bulk operations require a privileged role, a second approval and full logging, are rate limited and rolled out in stages, and cannot immobilize vehicles in motion.

### OMSP-SHARE-02.6 Location and trip data protection

**Level.** L2

Check who can see the current location and the trip history of vehicles and users, how long that data is kept, whether it is linked to the identity of the user after the rental ends, and whether access by staff and partners is logged.

**Evidence.** Data retention settings, the roles with access to location data, and the log of a test access.

**Example.** A table with one row per data set (live position, trip history, end of rental position, telemetry exports) and columns for the roles with access, the retention period configured, the oldest record found in the test environment, and whether the record is still linked to a user.

**Expected result.** Location data is only available to roles that need it, is separated from the identity of the user or deleted after the retention period, and every access is logged, in line with the EDPB guidelines on connected vehicles.

### OMSP-SHARE-02.7 Account fraud and identity verification

**Level.** L1

Review the controls applied when an account is opened and before the first rental, such as the verification of the identity document and the driving licence, the check that the person matches the document, the verification of the payment method, the detection of several accounts for the same person or device, and the monitoring of unusual rentals, using only test identities agreed with the operator.

**Evidence.** Description of each control, the result of the agreed test cases, and the alerts raised by the fraud monitoring.

**Example.** A table with one row per test case (expired licence, document of another person, payment card that fails verification, second account on the same device, many rentals of high value vehicles in a short time) and columns for the expected reaction, the observed reaction and the alert raised.

**Expected result.** Identity, licence and payment are verified by the back end before the first rental, duplicate and suspicious accounts are detected, and unusual rental patterns raise alerts that staff review.

### OMSP-SHARE-02.8 Manufacturer and third party integrations

**Level.** L2

List the integrations of the platform, such as connected car APIs of vehicle manufacturers, payment providers, identity checks, insurers, cities and fleet partners. For each one, check the credentials used and where they are stored, the scope of the data and commands allowed, whether the operator can limit them to its own vehicles, and whether data received from partners is validated.

**Evidence.** List of integrations with their credentials, scopes and data flows, and the result of requests outside the expected scope made with test credentials.

**Expected result.** Each integration uses its own credentials with the least scope needed, credentials are stored in a secrets manager and rotated, partners only receive the data they need, and commands and data from partners are authorized and validated as if they came from users.

## Remediation

* Apply object level and function level authorization to every API endpoint.
* Require multi factor authentication for operators and staff, and log every remote action with its reason.
* Use one identity per on board unit, bind it to the vehicle and revoke it when the unit leaves the fleet.
* Enforce business rules on the back end with data reported by the vehicle.
* Protect fleet wide operations with approvals, rate limits and staged rollouts.
* Minimize and protect location and trip data.
* Verify identity, licence and payment on the back end before the first rental, and monitor rentals for fraud.
* Give each integration its own credentials with the least scope, and treat data and commands from partners as untrusted.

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
* ["21 People Arrested In car2go Fraud Incident That Caused App To Temporarily Suspend Its Service In Chicago". CBS Chicago. 2019](https://www.cbsnews.com/chicago/news/21-people-arrested-in-car2go-fraud-incident-that-caused-app-to-temporarily-suspend-its-service-in-chicago/)
* ["Wir wissen, wo dein Auto steht". Chaos Computer Club. 2024](https://www.ccc.de/de/updates/2024/wir-wissen-wo-dein-auto-steht)
