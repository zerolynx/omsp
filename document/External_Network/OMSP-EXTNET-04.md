# [OMSP-EXTNET-04] Telematics back end and APIs

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing, Trains |
| Attack vector | Remote |
| Vehicle state | Not applicable |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.1, 4.3.5, 4.3.7 |

## Summary

Every connected vehicle talks to a back end operated by the manufacturer or by a supplier. A typical back end has a vehicle connectivity layer, where the telematics units connect over mutual TLS, often through an MQTT broker or a proprietary protocol, a device management service that issues and revokes vehicle certificates, command and data services, a data platform, and an API gateway that serves the mobile applications. Around this core there are portals and APIs for dealers, workshops, call centers, fleet customers, insurers and other partners, and an identity provider for all of them. In trains, the equivalent systems collect diagnostic and operational data from the fleet and feed maintenance and passenger information systems.

Because one back end serves every vehicle of a brand, a single vulnerability in it can affect millions of vehicles at once, without any physical proximity. Public research since 2022 has repeatedly shown this, with flaws in customer APIs, dealer portals and administration panels that allowed researchers to locate, unlock and start vehicles of several manufacturers knowing only a VIN or a license plate. The OWASP API Security Top 10 (2023) describes the most frequent weaknesses, such as broken object level authorization (API1), broken authentication (API2), broken object property level authorization (API3), unrestricted resource consumption (API4), broken function level authorization (API5) and improper inventory management (API9).

The exposure is growing. Since 12 September 2025 the EU Data Act gives users of connected products, including vehicles, the right to access the data they generate and to share it with third parties of their choice, so manufacturers expose new consent flows and data sharing interfaces that must be as well protected as the rest of the back end.

The figure shows a simplified back end and where each test case applies.

```mermaid
flowchart LR
    APP["Mobile apps<br/>EXTNET-02"] --> GWY["API gateway<br/>04.1, 04.2, 04.5, 04.7, 04.9"]
    PORT["Dealer, fleet and<br/>partner portals<br/>04.3, 04.10"] --> GWY
    TP["Third parties under<br/>the EU Data Act<br/>04.8"] --> GWY
    IDP["Identity provider"] --- GWY
    GWY --> SVC["Command and<br/>data services"]
    SVC --> BRK["Vehicle connectivity<br/>MQTT broker<br/>04.6"]
    PKI["Vehicle PKI and<br/>device management<br/>04.4"] --- BRK
    BRK -- "mutual TLS" --> TCU["Vehicle TCU"]
```

## Threats

* Mass location, unlocking or starting of vehicles through an authorization flaw in a customer API.
* Access to any vehicle of the brand through a dealer, call center or administration portal with weak authentication.
* Old or undocumented API versions that lack the controls of the current ones.
* Impersonation of a vehicle, or of the back end towards the vehicle, because of shared or unrevoked certificates.
* A compromised vehicle certificate used to read or publish messages of other vehicles in the broker.
* Exposure of personal data, such as location history and owner identity, through excessive API responses or data sharing interfaces.
* Abuse of commands or data requests at scale because there are no rate limits or abuse detection.

## Case Studies

* **Fleet telematics platform with millions of devices (2023).** Among the findings published by Sam Curry and other researchers on more than a dozen automotive companies, flaws in the Spireon telematics platform gave administrator access to about 15.5 million devices and to fleet management functions. Test cases [OMSP-EXTNET-04.2](#omsp-extnet-042-object-level-authorization) and [OMSP-EXTNET-04.3](#omsp-extnet-043-dealer-fleet-and-partner-portals) target this kind of exposure.
* **Dealer portal open to self registration (2024).** Sam Curry and other researchers registered an account in the Kia dealer portal as any user could, and used its APIs to look up the owner of a vehicle from its license plate and to make themselves primary user, gaining remote location, unlocking and starting. Test cases [OMSP-EXTNET-04.3](#omsp-extnet-043-dealer-fleet-and-partner-portals), [OMSP-EXTNET-04.2](#omsp-extnet-042-object-level-authorization) and [OMSP-EXTNET-04.7](#omsp-extnet-047-rate-limiting-and-abuse-detection) would detect the open registration, the missing authorization and the lack of abuse detection.
* **Employee portal of a connected vehicle service (2025).** Sam Curry and Shubham Shah found that the password reset of the Subaru STARLINK employee portal accepted requests without a confirmation token and that its second factor was only enforced in the browser. Inside the portal they could search customers, lock, unlock, start and locate vehicles, read a year of location history and add themselves as authorized users without notifying the owner. Subaru fixed the issue within a day. Test cases [OMSP-EXTNET-04.3](#omsp-extnet-043-dealer-fleet-and-partner-portals) and [OMSP-EXTNET-04.10](#omsp-extnet-0410-staff-actions-on-customer-vehicles) cover these portals and the actions staff can perform.
* **Location data of 800,000 electric vehicles (2024).** The Chaos Computer Club reported that a memory dump of an application of Cariad, the software company of the Volkswagen Group, was reachable from the Internet and contained credentials to the cloud storage where precise location data of about 800,000 electric vehicles of several group brands was kept, linked in part to owner data. Test cases [OMSP-EXTNET-04.9](#omsp-extnet-049-exposed-secrets-and-diagnostic-endpoints), [OMSP-EXTNET-04.1](#omsp-extnet-041-api-inventory) and [OMSP-EXTNET-04.5](#omsp-extnet-045-data-minimization) would detect the exposed endpoint and question the amount of data kept.

## Test Objectives

* Identify the back end services and APIs used by the vehicle, the applications and partners.
* Determine whether every API enforces authentication and authorization at the level of each vehicle and each user.
* Determine whether internal and partner portals are protected.
* Determine whether vehicles authenticate the back end and vice versa, and whether each vehicle is isolated from the others.
* Determine whether data returned and shared is limited to what each client needs.
* Determine whether secrets, diagnostic endpoints and cloud storage of the back end are exposed.
* Determine whether staff actions on customer vehicles are verified, notified and logged.

## Before You Start

* **Access.** Test the back end only within the scope agreed in writing with its owner, with test accounts of every role, test vehicles or simulated vehicles, and partner and dealer test accounts where they are in scope.
* **Information.** API documentation or specifications, the list of environments and versions, the architecture of the vehicle connectivity layer and the roles of each portal.
* **Equipment.** An intercepting proxy for HTTP, WebSocket and MQTT traffic, and dynamic instrumentation for the mobile applications.
* **Safety.** Production back ends serve real customers. Avoid load tests and mass enumeration on production, agree rate limits for automated tests, and never access data of real customers beyond what is needed to prove a finding.

## How to Test

### OMSP-EXTNET-04.1 API inventory

**Level.** L2

List the APIs used by the mobile application, the vehicle, dealer tools, call centers and partner integrations, including older versions, staging environments and endpoints exposed by mistake that may still be reachable.

**Evidence.** API inventory compared with the documentation provided by the client, with the endpoints that are reachable but undocumented.

**Example.** An inventory table with columns for host, API version, environment, owner, whether it is documented and the authentication it requires. An undocumented host that serves an old API version and still answers vehicle queries with production tokens is a finding, even if the current version is well protected.

**Expected result.** Every exposed API is documented and owned, old versions are retired, and non production environments are not reachable from the Internet.

### OMSP-EXTNET-04.2 Object level authorization

**Level.** L2

Check whether requests that include a VIN, a vehicle identifier, a user identifier or a license plate are authorized against the authenticated user, and whether functions reserved to other roles can be called with a customer account, following the OWASP API Security Top 10.

**Evidence.** Requests and responses for each endpoint tested with identifiers that belong to another test account, and with functions of other roles.

**Example.** A sanitized request and response that proves the finding without collecting more data than needed. ACCOUNT_A is not linked to VIN_B, so any answer other than an authorization error is a Fail.

```http
GET /api/v2/vehicles/VIN_B/location HTTP/1.1
Authorization: Bearer TOKEN_ACCOUNT_A

HTTP/1.1 200 OK
{"vin": "VIN_B", "lat": "REDACTED", "lon": "REDACTED", "timestamp": "2026-04-02T08:15:00Z"}
```

**Expected result.** A user can only read data from and send commands to the vehicles linked to their account, and only with the functions allowed for their role.

### OMSP-EXTNET-04.3 Dealer, fleet and partner portals

**Level.** L2

Review the authentication and authorization of portals used by dealers, workshops, fleet managers, call centers and partners, which often have access to any vehicle of the brand, including how accounts are created, how they are removed when an employee leaves, and which searches and actions they allow.

**Evidence.** Authentication methods, the scope of vehicles visible to each test account, the actions available and the audit trail generated.

**Example.** A test account of DEALER_A that can search any VIN of the brand, including vehicles sold and serviced by other dealers, and see the name, phone number and address of the owner without giving a reason, is a Fail. A passing portal limits the search to the vehicles of the dealer, asks for a case number before showing personal data and records both in the audit trail.

**Expected result.** These portals use phishing resistant multi factor authentication, restrict access to the vehicles each organization manages, require a justification for sensitive actions and log every access.

### OMSP-EXTNET-04.4 Vehicle to back end authentication

**Level.** L2

Check how vehicles authenticate to the back end and how they validate it (a certificate per vehicle, certificate pinning or a private trust anchor, revocation), and whether a vehicle certificate can be revoked when a unit is compromised or replaced.

**Evidence.** Description of the vehicle PKI, the TLS configuration observed on the vehicle connection and the result of a revocation test with a test vehicle.

**Example.** Mutual TLS is observed with a client certificate whose subject contains the VIN and that is issued by the vehicle CA of the manufacturer. After the certificate of VEHICLE_A is revoked, the broker still accepts its connections 24 hours later, which is a Fail for the revocation part of this test case.

**Expected result.** Mutual TLS with a unique certificate per vehicle, whose private key is stored in hardware, validation of the back end against a trust anchor controlled by the manufacturer, and effective revocation of compromised vehicles.

### OMSP-EXTNET-04.5 Data minimization

**Level.** L2

Review which data each API returns and whether personal data (location history, owner identity, contact details) or internal properties are exposed more than needed, and whether clients can change properties they should not, such as the owner or the role of an account.

**Evidence.** Fields returned by each endpoint compared with the fields used by the client, and the result of sending unexpected properties.

**Expected result.** APIs return only the data needed by each client, location data is protected, and only the intended properties can be changed.

### OMSP-EXTNET-04.6 Vehicle message broker authorization

**Level.** L2

With the credentials of a test vehicle, check which topics or channels it can subscribe and publish to in the vehicle connectivity layer, and whether it can read messages addressed to other vehicles or publish messages on their behalf.

**Evidence.** Topic or channel permissions observed for the test vehicle and the result of accessing those of another test vehicle.

**Example.** A permission table for a test vehicle connected with its own certificate.

```text
client            action     topic                        result     verdict
VEHICLE_A cert    subscribe  vehicles/VIN_A/commands      allowed    PASS
VEHICLE_A cert    subscribe  vehicles/+/commands          allowed    FAIL
VEHICLE_A cert    publish    vehicles/VIN_B/telemetry     allowed    FAIL
VEHICLE_A cert    publish    vehicles/VIN_A/telemetry     allowed    PASS
```

**Expected result.** Each vehicle can only subscribe and publish to its own topics, the identity is taken from its certificate and not from the message, and violations are logged.

### OMSP-EXTNET-04.7 Rate limiting and abuse detection

**Level.** L2

Check whether the APIs limit the number of authentication attempts, commands and data requests per account, per vehicle and per client, and whether the back end detects and alerts on unusual patterns, such as one account querying many vehicles or a burst of unlock commands.

**Evidence.** Limits observed for each endpoint tested, within the rate agreed with the client, and the alerts generated by the back end.

**Example.** Within the rate agreed with the client, one customer account requests the location of 50 different test vehicles in one minute and every request is answered, and no alert appears in the monitoring of the back end. Both observations are findings, because a customer account normally acts on a handful of vehicles.

**Expected result.** Limits are enforced on every sensitive endpoint, abuse at scale is detected and alerted, and a single account or partner cannot act on many vehicles in a short time unless its role requires it.

### OMSP-EXTNET-04.8 Third party data sharing

**Level.** L2

Review the interfaces used to share vehicle data with third parties at the request of the user, as required by the EU Data Act. Check how the user identity and the consent are verified, which data and which vehicles each grant covers, how third parties authenticate, and how a grant is revoked.

**Evidence.** Description of the consent and data sharing flow, the scope of a test grant and the result of its revocation.

**Expected result.** Data is only shared after the user who has the right to it has authenticated and consented, each grant is limited to the agreed data and vehicle, third parties authenticate strongly, and revocation stops the sharing immediately.

### OMSP-EXTNET-04.9 Exposed secrets and diagnostic endpoints

**Level.** L2

Look for management and diagnostic endpoints of the back end applications that are reachable from the Internet (framework management endpoints, memory and thread dumps, debug consoles, metrics), for cloud storage with public or overly broad access, and for secrets such as cloud keys, API keys, signing keys or tokens exposed in those endpoints, in public code repositories, in mobile applications or in client side code. Do not use any secret found beyond what the rules of engagement allow to prove the finding.

**Evidence.** Endpoints and storage locations found with their access control, and each secret found with the place where it was exposed and the resources it gives access to.

**Example.** A sanitized result table.

```text
url                                               status  content                                    verdict
https://api.oem.example/management/heapdump       200     memory dump with cloud storage keys        FAIL
https://api.oem.example/management/health         200     status only, no details                    PASS
https://telemetry.oem.example/                    403     listing refused                            PASS
```

**Expected result.** Management and diagnostic endpoints are not reachable from the Internet, cloud storage is private and accessible only to the services that need it, no secret is exposed in dumps, repositories, applications or client code, and any exposed secret is revoked and rotated.

### OMSP-EXTNET-04.10 Staff actions on customer vehicles

**Level.** L2

With test accounts for employee, call center and dealer roles, check which actions staff can perform on a customer's vehicle or account, such as adding an authorized user, changing the owner, sending remote commands or reading location history. Verify whether each action requires a confirmation by the customer, for example in the application or in the vehicle, whether the customer is notified, and whether every action is logged with the identity of the employee and the reason.

**Evidence.** List of staff actions with the verification required for each one, the notifications received by the test customer and the audit log entries generated.

**Example.** A passing audit entry for an action performed by a call center test account.

```text
2026-05-12T09:41:07Z agent=AGENT_17 role=call_center action=add_authorized_user vehicle=VIN_A
    case=CASE_88213 customer_confirmation=in_app owner_notified=yes
```

**Expected result.** Actions that grant access to a vehicle, change its owner or reveal its location require a confirmation by the customer or a documented emergency procedure, the customer is notified, access to location history is limited to what each role needs, and every action is logged with the identity of the employee and the reason.

## Remediation

* Keep an API inventory, retire old versions and remove non production environments from the Internet.
* Authorize every request at the level of the vehicle, the user and the role.
* Protect partner, dealer and call center portals with phishing resistant multi factor authentication and least privilege.
* Use mutual TLS with a unique certificate per vehicle stored in hardware, and enforce per vehicle permissions in the broker.
* Minimize the data returned by each API and apply rate limits and abuse detection.
* Apply the same controls to the data sharing interfaces created for the EU Data Act.
* Keep management and diagnostic endpoints off the Internet, keep cloud storage private, and scan code, applications and dumps for secrets.
* Require customer confirmation for staff actions that grant access to a vehicle or reveal its location, and log them with the identity of the employee and the reason.

## Tools

* [mitmproxy](https://mitmproxy.org/), an open source intercepting proxy for HTTP, WebSocket and other protocols.
* [Frida](https://frida.re/), to observe the API calls made by mobile applications.
* [Kiterunner](https://github.com/assetnote/kiterunner), a content discovery tool for API endpoints.
* [Wireshark](https://www.wireshark.org/), which includes an MQTT dissector.
* [Gitleaks](https://github.com/gitleaks/gitleaks), an open source tool to find secrets in code repositories and files.

## References

* ["OWASP API Security Top 10 2023". OWASP](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
* ["Web Hackers vs. The Auto Industry. Critical Vulnerabilities in Ferrari, BMW, Rolls Royce, Porsche, and More". Sam Curry. 2023](https://samcurry.net/web-hackers-vs-the-auto-industry)
* ["Hacking Kia. Remotely Controlling Cars With Just a License Plate". Sam Curry. 2024](https://samcurry.net/hacking-kia)
* ["Hacking Subaru. Tracking and Controlling Cars via the STARLINK Admin Panel". Sam Curry. 2025](https://samcurry.net/hacking-subaru)
* ["Data Act". European Commission](https://digital-strategy.ec.europa.eu/en/policies/data-act)
* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
* "UN Regulation No. 155. Cyber security and cyber security management system". UNECE.
* ["Wir wissen, wo dein Auto steht". Chaos Computer Club. 2024](https://www.ccc.de/en/updates/2024/wir-wissen-wo-dein-auto-steht)
* ["Stored in the cloud. Terabytes of movement data from VW electric cars found". heise online. 2024](https://www.heise.de/en/news/Stored-in-the-cloud-Terabytes-of-movement-data-from-VW-electric-cars-found-10220700.html)
