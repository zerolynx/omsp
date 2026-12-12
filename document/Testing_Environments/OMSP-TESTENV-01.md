# [OMSP-TESTENV-01] Development environment hardening

| Attribute | Value |
|---|---|
| Applies to | Development environment |
| Attack vector | Remote, Supply chain |
| Vehicle state | Not applicable |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.3, 4.3.6, 4.3.7 |

## Summary

In this control the tester evaluates the security of the development and test environment, to check that an attacker could not take control of it and use it to attack the vehicles being designed or the vehicles already in the field.

A vehicle development environment usually spans several zones. Services exposed to the Internet, such as VPN gateways, code hosting, collaboration and ticketing tools and supplier exchange platforms, are constantly targeted by criminal groups and state actors. Behind them, the engineering network hosts build servers, artifact repositories, engineering diagnostic tools and the cloud tenants used for simulation and CI. The laboratory holds software in the loop benches, where control unit software runs on simulated hardware, and hardware in the loop benches, where real control units are connected to a real time simulation of the vehicle and its sensors. Prototype and test fleet vehicles run engineering software, often with development keys and debug access enabled, and their data loggers upload measurement data that can include camera images and locations. Benches and loggers are frequently managed by small teams, run old operating systems and are reachable remotely by suppliers, which makes them a convenient entry point.

The internal environment matters as much as the perimeter. An insider, such as a disgruntled employee, or an attacker who has breached the perimeter, can alter, destroy or steal patents, source code, test plans and signing keys. The growing use of cloud services and of shared environments with suppliers blurs the boundaries of trust and makes it harder to apply security measures consistently.

The figure shows the usual zones of a development environment and the test cases that cover each one.

```mermaid
flowchart LR
    INET["Internet"] --> EDGE["Exposed services<br/>VPN, code hosting, collaboration<br/>TESTENV-01.1"]
    SUP["Suppliers"] -- "Individual accounts<br/>TESTENV-01.4" --> EDGE
    EDGE --> CORP["Corporate network<br/>TESTENV-01.2"]
    CORP --> ENG["Engineering network<br/>build, repositories, tools<br/>TESTENV-01.2, 01.6"]
    ENG --> LAB["Laboratory segment<br/>SIL and HIL benches<br/>TESTENV-01.3"]
    LAB --> PROTO["Prototype and<br/>test fleet vehicles<br/>TESTENV-01.3"]
    CLOUD["Cloud tenants and<br/>identity provider<br/>TESTENV-01.5"] --- ENG
```

## Threats

* Compromise of an exposed development service that gives access to source code, build systems or signing infrastructure.
* Lateral movement from the corporate network or a supplier connection into the engineering network and the laboratory.
* Remote access to test benches or prototype vehicles to extract keys, engineering software or diagnostic secrets.
* Theft of intellectual property, measurement data or personal data recorded during test drives.
* Takeover of cloud tenants or of the identity provider used by developers and pipelines.
* Leakage of credentials and keys stored in repositories, pipelines and collaboration tools.

## Test Objectives

* Determine whether the services exposed to the Internet by the development environment are secure.
* Determine whether the internal development network is segmented and hardened.
* Determine whether test benches and prototype vehicles are isolated from corporate networks.
* Determine whether access by suppliers is controlled.
* Determine whether cloud tenants, identities and secrets used in development are protected.

## Before You Start

* **Access.** The external address ranges and domains in scope, a standard developer account and workstation, network access to the engineering and laboratory segments, and read access to the configuration of cloud tenants and the identity provider.
* **Information.** Network diagrams, the list of development services and their owners, the inventory of test benches and prototype vehicles, and the list of suppliers with access.
* **Equipment.** Network scanning and enumeration tools, directory and cloud configuration review tools, and secret scanning tools.
* **Safety.** Test benches can be in use by engineering teams and some can move actuators or power high voltage components. Agree time windows with their owners, and do not scan or reconfigure benches during test runs.

## How to Test

Methodologies such as the [OWASP Web Security Testing Guide](https://owasp.org/projects/web-security-testing-guide), [OSSTMM](https://www.isecom.org/OSSTMM.3.pdf) and [MITRE ATT&CK](https://attack.mitre.org/) help to define a standard and repeatable test plan for the external and internal security of the development environment.

### OMSP-TESTENV-01.1 External exposure

**Level.** L1

Identify the services of the development environment exposed to the Internet (code repositories, build servers, artifact repositories, collaboration tools, supplier portals, VPN gateways) and test them.

**Evidence.** Inventory of exposed services with their versions, authentication methods and the findings of each test.

**Expected result.** Only the required services are exposed, they require multi factor authentication and they are up to date.

### OMSP-TESTENV-01.2 Internal hardening

**Level.** L2

From the position of an internal user, review the hardening of servers and workstations against a recognized baseline, the management of privileged accounts and of the directory, and the segmentation between the corporate network, the engineering network and the laboratory.

**Evidence.** Hardening deviations found, attack paths to privileged accounts, and the reachability matrix between segments.

**Expected result.** Systems follow a hardening baseline, privileged accounts are protected and separated from daily use, and the network is segmented so that only the required flows are allowed.

### OMSP-TESTENV-01.3 Test benches and prototype vehicles

**Level.** L2

Check how SIL and HIL test benches, measurement data loggers and prototype vehicles are connected to the network, who can access them remotely, which credentials and keys they hold, and whether lab equipment such as programmable power supplies, bus interfaces and simulators exposes management services.

**Evidence.** Network position of each bench, its remote access paths, the services exposed and the credentials or keys found.

**Expected result.** Test benches and prototypes are in isolated segments, remote access is individual, controlled and logged, lab equipment does not use default credentials, and development keys cannot be used on production vehicles.

### OMSP-TESTENV-01.4 Supplier access

**Level.** L2

Review how suppliers access shared environments, repositories, benches and data, and how that access is granted, reviewed and removed.

**Evidence.** List of supplier accounts and connections with their permissions, and the result of the last access review.

**Expected result.** Each supplier only has access to what it needs, with individual accounts and multi factor authentication, and access is reviewed periodically and removed when the project ends.

### OMSP-TESTENV-01.5 Cloud and identity platform

**Level.** L2

Review the cloud tenants used for development, simulation and CI, and the identity provider used by developers and pipelines. Check the enforcement of multi factor authentication and conditional access, the number of privileged roles, the use of long lived access keys, and whether storage buckets with firmware, logs or measurement data are publicly accessible.

**Evidence.** Configuration review results, the list of privileged identities and the storage exposed publicly, if any.

**Expected result.** Multi factor authentication is enforced for every human identity, privileged roles are few and protected, pipelines use short lived credentials, and no development data is publicly accessible.

### OMSP-TESTENV-01.6 Secrets in development tools

**Level.** L2

Search source repositories and their history, CI variables and logs, container and firmware images, wikis and tickets for credentials, private keys, API tokens and diagnostic secrets.

**Evidence.** Secrets found, their location and whether they were still valid.

**Expected result.** No valid secrets are stored in plain text in development tools, secrets are kept in a dedicated vault, and secret scanning blocks new leaks.

## Remediation

* Reduce exposure, require multi factor authentication and keep systems updated.
* Apply a hardening baseline, protect privileged accounts and segment the corporate, engineering and laboratory networks.
* Isolate test benches and prototype vehicles, control remote access to them and keep development keys away from production.
* Give suppliers individual accounts with the least privilege needed and review them periodically.
* Enforce multi factor authentication and short lived credentials in cloud tenants and pipelines.
* Store secrets in a vault and scan repositories and pipelines for leaks.

## Tools

* [Nmap](https://nmap.org/), for host discovery and service enumeration.
* [BloodHound](https://github.com/SpecterOps/BloodHound), which maps attack paths in Active Directory and Entra ID.
* [ScoutSuite](https://github.com/nccgroup/ScoutSuite), a multi cloud security auditing tool.
* [Prowler](https://github.com/prowler-cloud/prowler), an open source cloud security assessment tool.
* [testssl.sh](https://github.com/testssl/testssl.sh), which checks the TLS configuration of exposed services.
* [Gitleaks](https://github.com/gitleaks/gitleaks), which finds secrets in Git repositories.
* [TruffleHog](https://github.com/trufflesecurity/trufflehog), which finds and verifies leaked credentials.

## References

* ["MITRE ATT&CK". MITRE](https://attack.mitre.org/)
* ["Open Source Security Testing Methodology Manual (OSSTMM)". ISECOM](https://www.isecom.org/OSSTMM.3.pdf)
* ["OWASP Web Security Testing Guide". OWASP](https://owasp.org/projects/web-security-testing-guide)
* ["NIST SP 800-82 Rev. 3. Guide to Operational Technology (OT) Security". NIST. 2023](https://csrc.nist.gov/pubs/sp/800/82/r3/final)
* ["Good Practices for Supply Chain Cybersecurity". ENISA. 2023](https://www.enisa.europa.eu/publications/good-practices-for-supply-chain-cybersecurity)
* ["UN Regulation No 155. Uniform provisions concerning the approval of vehicles with regards to cybersecurity and cybersecurity management system". UNECE, published in the Official Journal of the European Union. 2021](https://eur-lex.europa.eu/eli/reg/2021/387/oj)
