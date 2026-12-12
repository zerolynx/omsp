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

![Mobile application of a home charger](../../images/charger_app.png)

Screens of the mobile application of a home charger, which shows the state of the charger, the energy delivered and the charging schedule, and connects to the charger through Bluetooth.

## Threats

* Starting, stopping or reading the sessions, invoices and charging points of other users through the API.
* Changing the maximum current, the schedules or the configuration of a home charger from nearby or remotely.
* Theft of account credentials, tokens or payment data stored by the app.
* Control of many home chargers at once through a compromised account or a flaw in the cloud, with an effect on the grid.
* Exposure of location history and charging habits.
* Takeover of user accounts, or registration of a charger that belongs to someone else, through weak account and claim processes.

## Case Studies

* **Smart home chargers controlled through their cloud (2021).** Pen Test Partners reviewed the home chargers and apps of six brands and found API flaws that allowed account takeover, control of any charger whose username or predictable serial number was known, changes of user role and remote firmware updates, with a possible effect on grid stability. Test cases [OMSP-CHARGE-04.2](#omsp-charge-042-api-authorization), [OMSP-CHARGE-04.4](#omsp-charge-044-remote-control-of-home-chargers) and [OMSP-CHARGE-04.6](#omsp-charge-046-charger-registration-and-ownership) detect these weaknesses.
* **Cloud application of an energy manufacturer (2025).** CISA advisory ICSA-25-105-04 reported cloud application flaws that let unauthenticated attackers rename the EV chargers of other users, read charger information and energy consumption, change the email address of accounts to take them over, and hijack devices. Test cases [OMSP-CHARGE-04.2](#omsp-charge-042-api-authorization), [OMSP-CHARGE-04.5](#omsp-charge-045-account-security) and [OMSP-CHARGE-04.7](#omsp-charge-047-charging-data-and-privacy) target these issues.
* **Service app and Bluetooth of a DC charger (2026).** ElaadNL reported, with CVE registration through DIVD, an adversary in the middle weakness in the service app of a DC charger manufacturer and missing authentication on the Bluetooth communication of the charger, among other findings in its firmware. Test cases [OMSP-CHARGE-04.1](#omsp-charge-041-mobile-application) and [OMSP-CHARGE-04.3](#omsp-charge-043-local-pairing-of-home-chargers) cover these channels.

## Test Objectives

* Evaluate the mobile application against the OWASP MASVS.
* Determine whether the API enforces authorization for every user, charging point and session.
* Determine whether local configuration of home chargers requires authentication and proof of possession.
* Determine whether remote control of home chargers through the cloud is authorized, limited and logged.
* Determine whether accounts, charger registration and charging data are protected against takeover and unnecessary exposure.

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

**Example.** A table with one row per MASTG test agreed with the client and columns for the MASVS control, the result and the evidence reference. A row such as "MASVS NETWORK 1, app accepts a certificate issued by an untrusted authority, Fail" summarizes the most common finding in this area.

**Expected result.** The application meets the MASVS requirements agreed with the client, at least those of the storage, network and authentication groups.

### OMSP-CHARGE-04.2 API authorization

**Level.** L1

With two user accounts, check whether one can start, stop or read the sessions, invoices, payment methods, schedules or charging points of the other by changing identifiers in API requests, and whether a user account can call functions meant for installers, fleet managers or support staff.

**Evidence.** Requests and responses for each object type and function tested.

**Example.** An excerpt with placeholder identifiers where account B reads a charging point registered to account A is a Fail.

```http
GET /api/v1/chargers/CHG-0000-A/sessions HTTP/1.1
Authorization: Bearer <token of account B>

HTTP/1.1 200 OK
{"charger":"CHG-0000-A","owner":"user-A","sessions":[{"start":"2026-03-01T22:00Z","kWh":31.4}]}
```

**Expected result.** Every request is authorized against the identity and role of the user and the ownership of the charging point or session, as described in API1 and API5 of the OWASP API Security Top 10 2023.

### OMSP-CHARGE-04.3 Local pairing of home chargers

**Level.** L2

Review how the app pairs with a home charger over Bluetooth or the local network, and whether a nearby attacker can pair, change the maximum current or take control of the device, for example when the charger stays in pairing mode or uses a static PIN.

**Evidence.** Description of the pairing process, the traffic captured and the result of pairing attempts from a phone that is not authorized.

**Example.** A charger that accepts a Bluetooth connection from any phone in range, and whose local password can be derived from the serial number printed on the outside of the enclosure, is a Fail.

**Expected result.** Pairing requires physical proof of possession, such as a code printed inside the charger or a button on the device, the local channel is encrypted and authenticated, and configuration changes are authenticated and limited to the rating of the installation.

### OMSP-CHARGE-04.4 Remote control of home chargers

**Level.** L2

For home chargers controlled through the cloud, list the commands that the app and the cloud can send (start, stop, current limit, schedules, cable lock, firmware update) and check whether the limits set during installation can be raised remotely, whether the cloud limits the rate and scope of commands, and whether a removed user or a previous owner loses access.

**Evidence.** List of remote commands, the result of trying to exceed the installation limits remotely, and the access of a removed user after removal.

**Example.** A table with one row per remote command and columns for the roles allowed to send it, whether the charger enforces the installer limit, the rate limit observed and whether the command appears in the log seen by the owner.

**Expected result.** Remote commands are limited to the owner and the users the owner has authorized, cannot exceed the limits set by the installer, are rate limited and logged, and access is revoked when a user is removed or the charger changes hands.

### OMSP-CHARGE-04.5 Account security

**Level.** L1

Review the account functions of the app and its API, including registration, login, password reset, change of email address and phone number, session tokens and multi factor authentication, and check whether an account can be taken over without access to the mailbox or phone of its owner.

**Evidence.** Description of each account flow, the confirmations required, the rate limits observed and the lifetime of tokens.

**Expected result.** Changes of email address, phone number and password require the current credentials and a confirmation sent to the existing contact, reset links are single use and expire, login and reset attempts are rate limited, and the owner is notified of every change.

### OMSP-CHARGE-04.6 Charger registration and ownership

**Level.** L2

Check how a home charger is added to an account, whether the claim depends only on a serial number or other data visible on the device or in public, whether a charger already registered to another account can be claimed again, and what happens to the previous account when a charger is reset or sold.

**Evidence.** The data required to claim a charger, the result of claiming a test charger already registered to another test account, and the state of both accounts afterwards.

**Example.** A claim that succeeds with only the serial number printed on the label, and moves the charger from account A to account B without any confirmation from A or any action on the device, is a Fail.

**Expected result.** Claiming a charger requires proof of possession, such as a secret delivered with the device or an action on the charger, a charger registered to one account cannot be claimed by another without its release, and a factory reset removes the previous owner.

### OMSP-CHARGE-04.7 Charging data and privacy

**Level.** L1

Review which personal data the app and its API return, such as the address of the charger, charging history, energy consumption, vehicle data and payment details, who can see them, how long they are kept and whether the user can export and delete them.

**Evidence.** The data returned for each role, the retention periods stated and the result of an export and a deletion request for a test account.

**Expected result.** Each role only receives the data it needs, location and charging history are not exposed to other users or to installers after the installation, retention periods are defined and applied, and users can export and delete their data.

## Remediation

* Apply the OWASP MASVS to the application, and object level and function level authorization to every API endpoint.
* Require proof of possession to pair with a charger, and encrypt and authenticate the local channel.
* Keep installer limits on the charger and do not let remote commands exceed them.
* Rate limit and log remote commands, and revoke access when ownership changes.
* Protect account changes with the current credentials and a confirmation to the existing contact, and notify the owner.
* Require proof of possession to register a charger, and release it from the previous account on reset or sale.
* Minimize the personal data returned by the API and define retention periods for charging history.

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
* ["Smart car chargers. Plug-n-play for hackers?". Pen Test Partners. 2021](https://www.pentestpartners.com/security-blog/smart-car-chargers-plug-n-play-for-hackers/)
* ["ICSA-25-105-04. Growatt Cloud Applications". CISA. 2025](https://www.cisa.gov/news-events/ics-advisories/icsa-25-105-04)
* ["DIVD-2026-00001. EVbee Service App and DC Quick Charging Station". DIVD CSIRT. 2026](https://csirt.divd.nl/cases/DIVD-2026-00001/)
