# [OMSP-TESTENV-02] SSDLC

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Development environment | Supply chain | Not applicable |

## Summary

In this control the tester evaluates the secure software development lifecycle (SSDLC) of the software that is installed in the vehicle and its ecosystem, to identify vulnerabilities and malicious code that an attacker could have added without being noticed.

A vehicle includes many kinds of software written in many languages, such as ECU firmware in C, infotainment applications, mobile applications and back end services. Their security must be checked before they reach production, so that they do not put users at risk because of poor coding or because an attacker has tampered with them. ISO/SAE 21434 describes the cybersecurity activities that must be part of this lifecycle.

## Test Objectives

* Determine whether security requirements are defined and verified for each component.
* Determine whether code is reviewed and analyzed for vulnerabilities before release.
* Determine whether vulnerabilities found are tracked until they are fixed.

## How to Test

Maturity models such as [OWASP SAMM](https://owaspsamm.org/) and source code analysis tools help the tester to assess the security of the software used in vehicles from an internal point of view.

### OMSP-TESTENV-02.1 Requirements and threat analysis

Check whether each component has a threat analysis and risk assessment (TARA) and whether cybersecurity requirements are derived from it.

**Expected result.** Each component has an up to date TARA, and its requirements are traceable to tests.

### OMSP-TESTENV-02.2 Code review and analysis

Review a sample of the source code and the results of the static and dynamic analysis tools used by the client, and check whether the findings are addressed. For embedded C code, check whether a coding standard such as MISRA C or CERT C is enforced.

**Expected result.** Code is reviewed and analyzed before each release, and critical findings block the release.

### OMSP-TESTENV-02.3 Security testing

Check whether the release process includes fuzzing and penetration testing for components exposed to external interfaces.

**Expected result.** Components with external interfaces are fuzzed and tested before release.

### OMSP-TESTENV-02.4 Vulnerability management

Check how vulnerabilities reported internally, by suppliers or by external researchers are received, tracked and fixed, and whether there is a public vulnerability disclosure policy.

**Expected result.** There is a disclosure policy and a process that tracks each vulnerability until it is fixed in the vehicles in the field.

## Remediation

* Integrate TARA, secure coding standards, code analysis and fuzzing in the lifecycle.
* Publish a vulnerability disclosure policy and track vulnerabilities to closure.

## Tools

## References

* ["OWASP Software Assurance Maturity Model (SAMM)". OWASP](https://owaspsamm.org/)
* ["ISO/SAE 21434:2021 Road vehicles. Cybersecurity engineering". ISO](https://www.iso.org/standard/70918.html)
