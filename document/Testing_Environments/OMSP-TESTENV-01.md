# [OMSP-TESTENV-01] Hardening review

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Development environment | Remote, Supply chain | Not applicable |

## Summary

In this control the tester evaluates the security of the development and test environment, to check that an attacker could not take control of it and use it to attack the vehicles being designed.

Applications and services exposed to the Internet are among the most critical assets of an organization, because they are constantly exposed to hacktivists, criminal groups and state actors. The internal environment matters as much. An insider, such as a disgruntled employee, or an attacker who has breached the perimeter, can alter, destroy or steal patents, source code, test plans and signing keys. The growing use of cloud services and of shared environments with suppliers blurs the boundaries of trust and makes it harder to apply security measures.

## Test Objectives

* Determine whether the services exposed to the Internet by the development environment are secure.
* Determine whether the internal development network is segmented and hardened.
* Determine whether test benches and vehicles in development are isolated from corporate networks.
* Determine whether access by suppliers is controlled.

## How to Test

Methodologies such as the [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/), [OSSTMM](https://www.isecom.org/OSSTMM.3.pdf) and [MITRE ATT&CK](https://attack.mitre.org/) help to define a standard and repeatable test plan for the external and internal security of the development environment.

### OMSP-TESTENV-01.1 External exposure

Identify the services of the development environment exposed to the Internet (code repositories, build servers, artifact repositories, collaboration tools, VPN) and test them.

**Expected result.** Only the required services are exposed, they require multi factor authentication and they are up to date.

### OMSP-TESTENV-01.2 Internal hardening

From the position of an internal user, review the hardening of servers and workstations, the management of privileged accounts and the segmentation of the network.

**Expected result.** Systems follow a hardening baseline, privileged accounts are protected and the network is segmented.

### OMSP-TESTENV-01.3 Test benches and prototype vehicles

Check how test benches, hardware in the loop systems and prototype vehicles are connected to the network and who can access them remotely.

**Expected result.** Test benches and prototypes are in isolated segments, and remote access is controlled and logged.

### OMSP-TESTENV-01.4 Supplier access

Review how suppliers access shared environments, repositories and data.

**Expected result.** Each supplier only has access to what it needs, with individual accounts and multi factor authentication.

## Remediation

* Reduce exposure, require multi factor authentication and keep systems updated.
* Apply a hardening baseline and segment the network.
* Isolate test benches and control supplier access.

## Tools

* [Nmap](https://nmap.org/), for host discovery and service enumeration.

## References

* ["MITRE ATT&CK". MITRE](https://attack.mitre.org/)
* ["Open Source Security Testing Methodology Manual (OSSTMM)". ISECOM](https://www.isecom.org/OSSTMM.3.pdf)
