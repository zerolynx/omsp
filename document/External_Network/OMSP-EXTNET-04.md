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
    APP["Mobile apps<br/>EXTNET-02"] --> GWY["API gateway<br/>04.1, 04.2, 04.5, 04.7"]
    PORT["Dealer, fleet and<br/>partner portals<br/>04.3"] --> GWY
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

## Test Objectives

* Identify the back end services and APIs used by the vehicle, the applications and partners.
* Determine whether every API enforces authentication and authorization at the level of each vehicle and each user.
* Determine whether internal and partner portals are protected.
* Determine whether vehicles authenticate the back end and vice versa, and whether each vehicle is isolated from the others.
* Determine whether data returned and shared is limited to what each client needs.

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

**Expected result.** Every exposed API is documented and owned, old versions are retired, and non production environments are not reachable from the Internet.

### OMSP-EXTNET-04.2 Object level authorization

**Level.** L2

Check whether requests that include a VIN, a vehicle identifier, a user identifier or a license plate are authorized against the authenticated user, and whether functions reserved to other roles can be called with a customer account, following the OWASP API Security Top 10.

**Evidence.** Requests and responses for each endpoint tested with identifiers that belong to another test account, and with functions of other roles.

**Expected result.** A user can only read data from and send commands to the vehicles linked to their account, and only with the functions allowed for their role.

### OMSP-EXTNET-04.3 Dealer, fleet and partner portals

**Level.** L2

Review the authentication and authorization of portals used by dealers, workshops, fleet managers, call centers and partners, which often have access to any vehicle of the brand, including how accounts are created, how they are removed when an employee leaves, and which searches and actions they allow.

**Evidence.** Authentication methods, the scope of vehicles visible to each test account, the actions available and the audit trail generated.

**Expected result.** These portals use phishing resistant multi factor authentication, restrict access to the vehicles each organization manages, require a justification for sensitive actions and log every access.

### OMSP-EXTNET-04.4 Vehicle to back end authentication

**Level.** L2

Check how vehicles authenticate to the back end and how they validate it (a certificate per vehicle, certificate pinning or a private trust anchor, revocation), and whether a vehicle certificate can be revoked when a unit is compromised or replaced.

**Evidence.** Description of the vehicle PKI, the TLS configuration observed on the vehicle connection and the result of a revocation test with a test vehicle.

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

**Expected result.** Each vehicle can only subscribe and publish to its own topics, the identity is taken from its certificate and not from the message, and violations are logged.

### OMSP-EXTNET-04.7 Rate limiting and abuse detection

**Level.** L2

Check whether the APIs limit the number of authentication attempts, commands and data requests per account, per vehicle and per client, and whether the back end detects and alerts on unusual patterns, such as one account querying many vehicles or a burst of unlock commands.

**Evidence.** Limits observed for each endpoint tested, within the rate agreed with the client, and the alerts generated by the back end.

**Expected result.** Limits are enforced on every sensitive endpoint, abuse at scale is detected and alerted, and a single account or partner cannot act on many vehicles in a short time unless its role requires it.

### OMSP-EXTNET-04.8 Third party data sharing

**Level.** L2

Review the interfaces used to share vehicle data with third parties at the request of the user, as required by the EU Data Act. Check how the user identity and the consent are verified, which data and which vehicles each grant covers, how third parties authenticate, and how a grant is revoked.

**Evidence.** Description of the consent and data sharing flow, the scope of a test grant and the result of its revocation.

**Expected result.** Data is only shared after the user who has the right to it has authenticated and consented, each grant is limited to the agreed data and vehicle, third parties authenticate strongly, and revocation stops the sharing immediately.

## Remediation

* Keep an API inventory, retire old versions and remove non production environments from the Internet.
* Authorize every request at the level of the vehicle, the user and the role.
* Protect partner, dealer and call center portals with phishing resistant multi factor authentication and least privilege.
* Use mutual TLS with a unique certificate per vehicle stored in hardware, and enforce per vehicle permissions in the broker.
* Minimize the data returned by each API and apply rate limits and abuse detection.
* Apply the same controls to the data sharing interfaces created for the EU Data Act.

## Tools

* [mitmproxy](https://mitmproxy.org/), an open source intercepting proxy for HTTP, WebSocket and other protocols.
* [Frida](https://frida.re/), to observe the API calls made by mobile applications.
* [Kiterunner](https://github.com/assetnote/kiterunner), a content discovery tool for API endpoints.
* [Wireshark](https://www.wireshark.org/), which includes an MQTT dissector.

## References

* ["OWASP API Security Top 10 2023". OWASP](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
* ["Web Hackers vs. The Auto Industry. Critical Vulnerabilities in Ferrari, BMW, Rolls Royce, Porsche, and More". Sam Curry. 2023](https://samcurry.net/web-hackers-vs-the-auto-industry)
* ["Hacking Kia. Remotely Controlling Cars With Just a License Plate". Sam Curry. 2024](https://samcurry.net/hacking-kia)
* ["Hacking Subaru. Tracking and Controlling Cars via the STARLINK Admin Panel". Sam Curry. 2025](https://samcurry.net/hacking-subaru)
* ["Data Act". European Commission](https://digital-strategy.ec.europa.eu/en/policies/data-act)
* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
* "UN Regulation No. 155. Cyber security and cyber security management system". UNECE.
