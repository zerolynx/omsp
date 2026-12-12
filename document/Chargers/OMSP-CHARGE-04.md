# [OMSP-CHARGE-04] Mobile charging apps

| Attribute | Value |
|---|---|
| Applies to | Charging infrastructure |
| Attack vector | Short range, Remote |
| Vehicle state | Charging, Not applicable |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.1, 4.3.4, 4.3.5 |

## Summary

Mobile applications are the main user interface of charging. Apps of charging point operators and mobility service providers let users find charging points, see prices, start and stop sessions, pay and download invoices. Home charger apps add the commissioning of the charger over Bluetooth or the local network, the choice of the maximum current, charging schedules, solar surplus charging and, in most cases, remote control through the cloud of the manufacturer. Apps of vehicle manufacturers also start and stop charging and set charge limits through the telematics back end of the vehicle.

Behind every app there is an API, and most serious findings in this area come from those APIs rather than from the app itself, for example objects of other users that can be reached by changing an identifier, or installer functions available to any account. Because one cloud can control thousands of home chargers, an authorization flaw can let an attacker stop charging or switch large loads for many users at once, and raising the maximum current of a home charger above the rating of the installation can create a fire risk. Home chargers and their apps are also subject to consumer IoT rules, such as the UK Electric Vehicles (Smart Charge Points) Regulations 2021, whose security requirements follow the ETSI EN 303 645 baseline, and the cybersecurity requirements of the EU Radio Equipment Directive.

The figure shows the channels used by charging apps and the test cases that cover each one.

```mermaid
flowchart LR
    APP["Charging app<br/>CHARGE-04.1"] -- "HTTPS API<br/>CHARGE-04.2" --> CLOUD["Operator or<br/>manufacturer cloud"]
    APP -- "Bluetooth or local network<br/>CHARGE-04.3" --> HOME["Home charger"]
    CLOUD -- "OCPP or proprietary protocol<br/>CHARGE-04.4" --> HOME
    CLOUD -- "OCPP" --> PUB["Public charging point"]
    CLOUD -- "Payment API" --> PSP["Payment provider"]
```

![OMSP](../../images/charger_app.png)

## Threats

* Starting, stopping or reading the sessions, invoices and charging points of other users through the API.
* Changing the maximum current, the schedules or the configuration of a home charger from nearby or remotely.
* Theft of account credentials, tokens or payment data stored by the app.
* Control of many home chargers at once through a compromised account or a flaw in the cloud, with an effect on the grid.
* Exposure of location history and charging habits.

## Test Objectives

* Evaluate the mobile application against the OWASP MASVS.
* Determine whether the API enforces authorization for every user, charging point and session.
* Determine whether local configuration of home chargers requires authentication and proof of possession.
* Determine whether remote control of home chargers through the cloud is authorized, limited and logged.

## Before You Start

* **Access.** Two or more user accounts, a home charger of the model in scope installed in the laboratory, and payment methods from the test environment of the payment provider.
* **Information.** API documentation, the roles that exist (user, installer, fleet manager, support staff) and the pairing process of the home charger.
* **Equipment.** A rooted or jailbroken test phone, an intercepting proxy, a dynamic instrumentation toolkit and a Bluetooth Low Energy sniffer.
* **Safety.** Never raise the current limit of a charger above the rating of the installation, and test API authorization only with accounts and devices that belong to the assessment.

## How to Test

### OMSP-CHARGE-04.1 Mobile application

**Level.** L2

Test the application following the [OWASP MASTG](https://mas.owasp.org/MASTG/), with particular attention to the storage of credentials, tokens and payment data, certificate validation, deep links used in the payment flow, and the protection of local Bluetooth commands.

**Evidence.** Results of the MASTG tests agreed with the client.

**Expected result.** The application meets the MASVS requirements agreed with the client, at least those of the storage, network and authentication groups.

### OMSP-CHARGE-04.2 API authorization

**Level.** L1

With two user accounts, check whether one can start, stop or read the sessions, invoices, payment methods, schedules or charging points of the other by changing identifiers in API requests, and whether a user account can call functions meant for installers, fleet managers or support staff.

**Evidence.** Requests and responses for each object type and function tested.

**Expected result.** Every request is authorized against the identity and role of the user and the ownership of the charging point or session, as described in API1 and API5 of the OWASP API Security Top 10 2023.

### OMSP-CHARGE-04.3 Local pairing of home chargers

**Level.** L2

Review how the app pairs with a home charger over Bluetooth or the local network, and whether a nearby attacker can pair, change the maximum current or take control of the device, for example when the charger stays in pairing mode or uses a static PIN.

**Evidence.** Description of the pairing process, the traffic captured and the result of pairing attempts from a phone that is not authorized.

**Expected result.** Pairing requires physical proof of possession, such as a code printed inside the charger or a button on the device, the local channel is encrypted and authenticated, and configuration changes are authenticated and limited to the rating of the installation.

### OMSP-CHARGE-04.4 Remote control of home chargers

**Level.** L2

For home chargers controlled through the cloud, list the commands that the app and the cloud can send (start, stop, current limit, schedules, cable lock, firmware update) and check whether the limits set during installation can be raised remotely, whether the cloud limits the rate and scope of commands, and whether a removed user or a previous owner loses access.

**Evidence.** List of remote commands, the result of trying to exceed the installation limits remotely, and the access of a removed user after removal.

**Expected result.** Remote commands are limited to the owner and the users the owner has authorized, cannot exceed the limits set by the installer, are rate limited and logged, and access is revoked when a user is removed or the charger changes hands.

## Remediation

* Apply the OWASP MASVS to the application, and object level and function level authorization to every API endpoint.
* Require proof of possession to pair with a charger, and encrypt and authenticate the local channel.
* Keep installer limits on the charger and do not let remote commands exceed them.
* Rate limit and log remote commands, and revoke access when ownership changes.

## Tools

* [Frida](https://frida.re/), a dynamic instrumentation toolkit.
* [objection](https://github.com/sensepost/objection), a runtime mobile exploration toolkit based on Frida.
* [mitmproxy](https://www.mitmproxy.org/), an open source intercepting proxy for HTTP and WebSocket traffic.
* [Sniffle](https://github.com/nccgroup/Sniffle), an open source sniffer for Bluetooth Low Energy.
* [Schemathesis](https://github.com/schemathesis/schemathesis), which generates API tests from OpenAPI and GraphQL schemas.

## References

* ["OWASP Mobile Application Security". OWASP](https://mas.owasp.org/)
* ["OWASP Top 10 API Security Risks 2023". OWASP. 2023](https://api-security.owasp.org/editions/2023/en/0x11-t10/)
* ["ETSI EN 303 645 V3.1.3. Cyber Security for Consumer Internet of Things. Baseline Requirements". ETSI. 2024](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/03.01.03_60/en_303645v030103p.pdf)
* ["The Electric Vehicles (Smart Charge Points) Regulations 2021". UK Government. 2021](https://www.legislation.gov.uk/uksi/2021/1467/contents/made)
* ["Pwn2Own Automotive 2025. Day Three and Final Results". Zero Day Initiative. 2025](https://www.zerodayinitiative.com/blog/2025/1/23/pwn2own-automotive-2025-day-three-and-final-results)
