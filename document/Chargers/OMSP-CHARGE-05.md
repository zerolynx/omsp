# [OMSP-CHARGE-05] Charging back end and roaming

| Attribute | Value |
|---|---|
| Applies to | Charging infrastructure |
| Attack vector | Remote |
| Vehicle state | Charging, Not applicable |
| Typical impact | Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.1, 4.3.5, 4.3.7 |

## Summary

Charging point operators manage their charging points from a charging station management system (CSMS). Each charging point keeps a WebSocket connection open to the CSMS and uses OCPP to report its status and meter values, ask for authorization and receive commands, such as remote start and stop, charging profiles, configuration changes, certificate installation and firmware updates. OCPP 2.0.1, also published as IEC 63584, added security profiles, security event logging, certificate management and secure firmware updates, and OCPP 2.1, released in 2025, adds bidirectional charging, control of distributed energy resources, local cost calculation and support for ad hoc payment.

The CSMS is connected to many other parties. Mobility service providers, which issue cards and apps to drivers, exchange locations, tariffs, tokens, sessions and charge detail records with operators through OCPI, directly or through a roaming hub. OCPI 2.2.1 is widely deployed, and OCPI 2.3.0 adds the data required by AFIR and optional modules for payment terminals and booking. Each OCPI connection is authenticated with tokens that the partners exchange in a credentials handshake. With Plug and Charge, operators and mobility service providers also take part in a public key infrastructure, where a V2G root signs the certificates of charging points, vehicle manufacturer roots sign vehicle and provisioning certificates, and mobility operator roots sign the contract certificates installed in vehicles through the CSMS. Grid operators, aggregators and energy management systems send limits to the CSMS for smart charging, and AFIR requires operators to publish static and dynamic data about their charging points through national access points.

Because one CSMS can control the power drawn by thousands of charging points at the same time, a compromise goes beyond fraud. Research by Sandia National Laboratories and others has shown that synchronized load changes from many chargers can affect the stability of the electricity grid, and the EU now treats operators of charging points as a sector of high criticality under the NIS2 Directive.

The figure shows the interfaces of a CSMS and the test cases that cover each one.

```mermaid
flowchart LR
    CP["Charging points"] -- "OCPP over TLS<br/>CHARGE-05.1, 05.5" --> CSMS["CSMS of the operator"]
    OPS["Operator staff<br/>and integrations"] -- "Administration<br/>CHARGE-05.2" --> CSMS
    GRID["Grid operator, aggregator<br/>or energy management"] -- "Smart charging limits<br/>CHARGE-05.6" --> CSMS
    CSMS -- "OCPI<br/>CHARGE-05.3" --> HUB["Roaming hub"]
    HUB -- "OCPI" --> EMSP["Mobility service provider"]
    CSMS -- "OCPI peer to peer<br/>CHARGE-05.3" --> EMSP
    CSMS -- "Static and dynamic data" --> NAP["National access point"]
    PKI["Plug and Charge PKI<br/>CHARGE-05.4"] -.-> CSMS
    PKI -.-> EMSP
```

## Threats

* A client connects to the CSMS with the identity of another charging point, reports false meter values or receives the commands meant for it.
* An attacker with an operator account, a stolen API key or a flaw in the CSMS starts, stops or limits thousands of sessions at once, or pushes malicious firmware.
* A malicious or compromised charging point attacks the CSMS or its operators through crafted OCPP messages.
* A roaming partner reads or modifies the tokens, sessions, tariffs or charge detail records of other partners.
* Plug and Charge certificates are issued fraudulently, are not revoked, or have their keys stolen.
* Manipulated smart charging signals make many charging points change their load at the same moment.

## Case Studies

* **OCPP back ends without charging point authentication (2026).** In February and March 2026, CISA published several advisories, including ICSA-26-057-07 and ICSA-26-062-08, for OCPP back ends whose WebSocket endpoint accepted a connection for any known charging point identifier without authentication, did not limit authentication attempts, and let a second connection with the same identifier displace the legitimate charging point and receive its commands. The identifiers were also visible on public charging maps. Test cases [OMSP-CHARGE-05.1](#omsp-charge-051-charging-point-authentication) and [OMSP-CHARGE-05.7](#omsp-charge-057-connection-handling-and-rate-limiting) detect these weaknesses.
* **Security analysis of charging station management systems (2022).** Nasr and colleagues analyzed the firmware, web and mobile components of 16 charging station management systems, found high and critical vulnerabilities such as SQL injection, cross site scripting, server side request forgery and cross site request forgery that allowed remote control of charging stations, and simulated the effect of coordinated load changes on the power grid. One vendor reserved 12 CVEs. Test cases [OMSP-CHARGE-05.2](#omsp-charge-052-mass-operations) and [OMSP-CHARGE-05.5](#omsp-charge-055-ocpp-message-handling) target these weaknesses.
* **Public charging data as an attack vector on the grid (2020).** Acharya, Dvorkin and Karri combined the public availability and usage data of charging stations in Manhattan with public grid data and showed that an attacker could plan load changes that target the frequency stability of the grid, an attack they found not possible at the penetration level of the time but practical as electric vehicles grow. Test cases [OMSP-CHARGE-05.2](#omsp-charge-052-mass-operations) and [OMSP-CHARGE-05.6](#omsp-charge-056-smart-charging-and-grid-signals) check the controls that limit coordinated load changes.

## Test Objectives

* Determine whether only legitimate charging points can connect to the CSMS, each with its own identity.
* Determine whether operator functions that change charging profiles, configuration or firmware are protected.
* Determine whether the CSMS handles malicious OCPP input safely.
* Determine whether roaming interfaces authenticate and authorize partners.
* Determine whether Plug and Charge certificates and smart charging limits are managed securely.
* Determine whether the CSMS limits connection attempts and detects and reports security events from charging points.

## Before You Start

* **Access.** A test or staging CSMS, test charging points or charging point simulators, operator accounts for each role, and test credentials for the roaming interfaces. Never send commands to production charging points or to roaming partners without written permission.
* **Information.** OCPP versions and security profiles, the roles and their rights, the roaming agreements and the OCPI modules in use, and the providers of the Plug and Charge PKI.
* **Equipment.** OCPP charging point simulators, an intercepting proxy for HTTP and WebSocket traffic, and API testing tools.
* **Safety.** Commands sent to real charging points can interrupt charging for real users and change the load on the grid. Use simulators wherever possible.

## How to Test

### OMSP-CHARGE-05.1 Charging point authentication

**Level.** L2

Check how the CSMS authenticates charging points (security profile, client certificates, passwords) and whether a client can connect with the identity of another charging point, for example by using its identifier in the connection URL with other credentials, or with a certificate whose subject does not match the identifier. Check also how the CSMS handles the certificate signing requests that charging points send to renew their certificates.

**Evidence.** Connection attempts with mismatched identifiers, certificates and passwords, and the responses of the CSMS.

**Example.** A table with one row per attempt (valid certificate of CP-TEST-0001 used for CP-TEST-0002, correct password with a wrong identifier, no credentials, expired certificate) and columns for the expected result, the observed result and the log entry produced. Any row where the CSMS accepts the connection is a Fail.

**Expected result.** Each charging point has its own credentials or certificate, the identity in the URL and in the OCPP messages must match the authenticated one, a second connection with the same identity is detected, and certificate signing requests are only accepted from the authenticated charging point and for its own identity.

### OMSP-CHARGE-05.2 Mass operations

**Level.** L2

Review which roles and API clients can send charging profiles, remote start and stop commands, configuration changes, certificate operations or firmware updates to many charging points at once, and how those operations are approved and logged.

**Evidence.** Matrix of roles and mass operations, the approval workflow, and the log entries of a test operation on simulators.

**Example.** A matrix with one row per role (support agent, operator, administrator, API client) and one column per mass operation (remote stop, charging profile, configuration change, firmware update), where each cell records whether the operation is allowed, the maximum number of charging points per request, and whether a second approval is required.

**Expected result.** Mass operations require a privileged role with multi factor authentication, a second approval and full logging. Rate limits and staged rollouts prevent sudden changes of the total load.

### OMSP-CHARGE-05.3 Roaming interfaces

**Level.** L2

Check the OCPI or equivalent interfaces, including the credentials handshake and the rotation of tokens, the authorization between partners, the access to tokens, sessions, charge detail records and tariffs of other partners by changing country codes, party identifiers or object identifiers, and the exposure of personal data of drivers.

**Evidence.** Requests made with the credentials of a test partner to objects of other partners, and the responses.

**Example.** An excerpt with placeholder identifiers where the test partner NL-TST reads a charge detail record of partner DE-ABC is a Fail.

```http
GET /ocpi/2.2.1/cdrs/DE/ABC/CDR-0001 HTTP/1.1
Authorization: Token <credentials of NL-TST>

HTTP/1.1 200 OK
{"data":{"country_code":"DE","party_id":"ABC","id":"CDR-0001","total_energy":28.4},"status_code":1000}
```

**Expected result.** Each partner can only access its own tokens, sessions, charge detail records and tariffs, credentials are unique per partner, sent only over TLS and rotated, and personal data is limited to what each role requires.

### OMSP-CHARGE-05.4 Plug and Charge certificates

**Level.** L2

Review how charging point and contract certificates are issued, installed, renewed and revoked, how the CSMS forwards the certificate installation and update requests of vehicles, and whether the revocation status is checked, for example with OCSP, before a session is authorized.

**Evidence.** Description of the certificate lifecycle, the result of a session with a revoked test contract certificate, and the revocation checks observed.

**Expected result.** Certificate issuance requires authentication of the requester, the private keys of the operator are kept in hardware security modules, and revoked or expired contract certificates are refused before the session starts.

### OMSP-CHARGE-05.5 OCPP message handling

**Level.** L2

From a simulated charging point, send malformed, oversized or unexpected OCPP messages, identifiers and free text fields (for example in vendor specific data transfer messages, status notifications, security events and meter values), and check how the CSMS and the operator interfaces that display this data handle them.

**Evidence.** Messages sent, the responses and errors of the CSMS, and the way the data appears in the operator panel and in reports.

**Example.** A status notification whose free text field is shown as markup in the operator panel instead of plain text, or a meter value of several megawatt hours for a 22 kW charging point that is stored without any warning, is a Fail.

**Expected result.** The CSMS validates every message against the OCPP schema, rejects or neutralizes unexpected content before storing or displaying it, applies plausibility checks to meter values and identifiers, and a single charging point cannot degrade the service for the others.

### OMSP-CHARGE-05.6 Smart charging and grid signals

**Level.** L2

Identify how the CSMS receives limits from grid operators, aggregators or energy management systems, for example through OpenADR, IEEE 2030.5 or proprietary APIs, and how it turns them into charging profiles. Check how those sources are authenticated and whether the CSMS validates and smooths the limits before sending them to many charging points.

**Evidence.** List of sources of smart charging signals, their authentication, and the charging profiles produced from out of range or abrupt test signals.

**Expected result.** Only authenticated sources can send limits, values outside the agreed ranges are rejected, and changes are spread over time so that charging points do not switch their load at the same moment.

### OMSP-CHARGE-05.7 Connection handling and rate limiting

**Level.** L2

From charging point simulators, open a second connection with the identifier of a connected test charging point, repeat failed authentication attempts, and open many connections at once. Check also whether the identifiers or credentials of charging points can be found in public sources, such as charging maps, roaming data or documentation.

**Evidence.** The reaction of the CSMS to each scenario, the alerts raised, the state of the legitimate connection, and the identifiers found in public sources.

**Example.** A log excerpt with placeholder identifiers like the following shows a Fail, because the new connection displaced the legitimate charging point without authentication or alert.

```text
2026-03-01T10:00:02Z  CP-TEST-0001  connected      source 198.51.100.10  profile 2
2026-03-01T10:05:41Z  CP-TEST-0001  connected      source 203.0.113.25   no credentials
2026-03-01T10:05:41Z  CP-TEST-0001  disconnected   source 198.51.100.10  replaced by newer connection
```

**Expected result.** Every connection is authenticated, failed attempts are rate limited and raise alerts, a second connection with the same identity is rejected or reported instead of replacing the first one, and the identifiers used for authentication are not the public identifiers shown on maps.

### OMSP-CHARGE-05.8 Security event monitoring

**Level.** L2

From charging point simulators, generate the security events defined by OCPP, such as failed firmware updates, invalid certificates, tamper detection, reset and settings changes, and check whether the CSMS stores them, alerts the operator and links them to the charging point and to the operator actions that caused them.

**Evidence.** Events sent, the records and alerts in the CSMS, the time until an alert reaches the operator, and the retention of the security log.

**Expected result.** Security events from charging points and operator actions are recorded centrally, critical events raise alerts that are handled by a defined process, and the records are kept long enough to investigate incidents.

## Remediation

* Use OCPP security profile 3, or at least profile 2, for every charging point, and bind each connection to the identity in its credentials.
* Protect mass operations with privileged roles, multi factor authentication, approval workflows, staged rollouts and rate limits.
* Validate every OCPP message against the schema and treat data from charging points as untrusted.
* Apply least privilege to roaming partners, rotate OCPI credentials and test object level authorization.
* Keep Plug and Charge keys in hardware security modules and check revocation before each session.
* Authenticate smart charging sources and limit the rate of load changes.
* Reject duplicate connections, rate limit authentication and do not use public charging point identifiers as credentials.
* Monitor OCPP security events and operator actions centrally and alert on critical events.

## Tools

* [OCPP for Python](https://github.com/mobilityhouse/ocpp), a library to build OCPP charging point simulators.
* [EVerest](https://github.com/EVerest/EVerest), an open source charging stack that can simulate charging points.
* [CitrineOS](https://github.com/citrineos/citrineos-core), an open source charging station management system for laboratory setups.
* [mitmproxy](https://www.mitmproxy.org/), an open source intercepting proxy for HTTP and WebSocket traffic.
* [Schemathesis](https://github.com/schemathesis/schemathesis), which generates API tests from OpenAPI schemas.

## References

* ["Open Charge Point Protocol". Open Charge Alliance](https://openchargealliance.org/protocols/open-charge-point-protocol/)
* ["Security Operations Guide". Open Charge Alliance. 2026](https://openchargealliance.org/ocpp-info-whitepapers/security-operations-guide/)
* ["Open Charge Point Interface (OCPI)". EVRoaming Foundation](https://evroaming.org/ocpi/)
* ["OCPI specification". EVRoaming Foundation](https://github.com/ocpi/ocpi)
* ["Cybersecurity for Electric Vehicle Charging Infrastructure". Jay Johnson et al. Sandia National Laboratories. 2022](https://www.osti.gov/biblio/1877784)
* ["NIST IR 8473. Cybersecurity Framework Profile for Electric Vehicle Extreme Fast Charging Infrastructure". NIST. 2023](https://csrc.nist.gov/pubs/ir/8473/final)
* ["OWASP Top 10 API Security Risks 2023". OWASP. 2023](https://api-security.owasp.org/editions/2023/en/0x11-t10/)
* ["ICSA-26-057-07. EV Energy ev.energy". CISA. 2026](https://www.cisa.gov/news-events/ics-advisories/icsa-26-057-07)
* ["ICSA-26-062-08. Everon OCPP Backends". CISA. 2026](https://www.cisa.gov/news-events/ics-advisories/icsa-26-062-08)
* ["Power jacking your station. In-depth security analysis of electric vehicle charging station management systems". Tony Nasr, Sadegh Torabi, Elias Bou-Harb, Claude Fachkha and Chadi Assi. Computers and Security. 2022](https://doi.org/10.1016/j.cose.2021.102511)
* ["Public Plug-in Electric Vehicles + Grid Data. Is a New Cyberattack Vector Viable?". Samrat Acharya, Yury Dvorkin and Ramesh Karri. IEEE Transactions on Smart Grid. 2020](https://doi.org/10.1109/TSG.2020.2994177)
