# [OMSP-TESTENV-02] Secure development lifecycle

| Attribute | Value |
|---|---|
| Applies to | Development environment |
| Attack vector | Supply chain |
| Vehicle state | Not applicable |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.6, 4.3.7 |

## Summary

In this control the tester evaluates the secure software development lifecycle (SSDLC) of the software that is installed in the vehicle and its ecosystem, to identify vulnerabilities and malicious code that could reach production without being noticed.

A vehicle includes many kinds of software written in many languages, such as control unit firmware in C on AUTOSAR Classic, C++ services on AUTOSAR Adaptive or Linux, Android Automotive applications in the infotainment system, mobile applications and back end services. ISO/SAE 21434 describes the cybersecurity activities of the lifecycle. In the concept phase, the item is defined and a threat analysis and risk assessment (TARA) produces cybersecurity goals. In product development, these goals become requirements, design decisions and code, which are verified with reviews, static analysis and tests. Cybersecurity validation then confirms that the goals are met on the vehicle, and after release the manufacturer monitors new threats and vulnerabilities and fixes them in the field. UN Regulation No. 155 requires manufacturers to show that these processes exist and have been applied to each vehicle type.

Automation is what makes these activities repeatable. Modern teams run static analysis, dependency checks, secret scanning and fuzzing in their CI and CD pipelines, and replay regression tests on SIL and HIL benches for every release. Frameworks such as the NIST Secure Software Development Framework (SSDF) and OWASP SAMM help to measure the maturity of these practices, and the EU Cyber Resilience Act turns secure development and vulnerability handling into legal obligations for products with digital elements outside vehicle type approval, with the reporting of actively exploited vulnerabilities required since 11 September 2026.

The figure shows the lifecycle and the test cases that cover each phase.

```mermaid
flowchart LR
    A["Item definition<br/>and TARA<br/>TESTENV-02.1"] --> B["Cybersecurity<br/>requirements"]
    B --> C["Design and<br/>implementation<br/>TESTENV-02.2"]
    C --> D["CI and CD<br/>security gates<br/>TESTENV-02.5"]
    D --> E["Verification and<br/>validation testing<br/>TESTENV-02.3"]
    E --> F["Release build<br/>TESTENV-02.6"]
    F --> G["Monitoring and<br/>vulnerability management<br/>TESTENV-02.4"]
    G -. "New threats and findings" .-> A
```

## Threats

* Vulnerabilities introduced in design or code reach production because they are not identified by analysis or testing.
* Malicious code is introduced by an insider or a compromised account without review.
* Debug features, test keys or engineering services remain enabled in release builds.
* Vulnerabilities reported by researchers or suppliers are not fixed in vehicles in the field.

## Test Objectives

* Determine whether security requirements are derived from a TARA and verified for each component.
* Determine whether code is reviewed and analyzed for vulnerabilities before release.
* Determine whether security testing and automated security gates are part of the release process.
* Determine whether release builds are hardened.
* Determine whether vulnerabilities are received, tracked and fixed until the vehicles in the field are updated.

## Before You Start

* **Access.** Read access to the TARA, the requirements, the code repositories, the pipeline configuration and the results of analysis and testing tools for the components in scope, and a release build of each component.
* **Information.** The development process description, the coding standards applied, the release criteria and the vulnerability management procedure.
* **Equipment.** Static analysis and fuzzing tools for the languages and protocols in scope, and a bench to run release builds.
* **Safety.** This control mainly reviews documents and code. Fuzzing of control units must be run on benches, never on vehicles in use.

## How to Test

Maturity models such as [OWASP SAMM](https://owaspsamm.org/) and the [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final), together with source code analysis tools, help the tester to assess the security of the software used in vehicles from an internal point of view.

### OMSP-TESTENV-02.1 Requirements and threat analysis

**Level.** L2

Check whether each component has a TARA and whether cybersecurity requirements are derived from it and traced to design decisions and tests.

**Evidence.** TARA of a sample of components, the derived requirements and the traceability to tests.

**Expected result.** Each component has an up to date TARA, and its requirements are traceable to tests.

### OMSP-TESTENV-02.2 Code review and analysis

**Level.** L3

Review a sample of the source code and the results of the static and dynamic analysis tools used by the client, and check whether the findings are addressed. For embedded C and C++ code, check whether a coding standard such as MISRA C:2023, MISRA C++:2023 or the SEI CERT coding standards is enforced, and whether memory safe languages are considered for new components with external interfaces.

**Evidence.** Findings of the code review, the configuration and results of the analysis tools, and the deviations accepted with their justification.

**Expected result.** Code is reviewed and analyzed before each release, critical findings block the release, and deviations from the coding standard are justified and approved.

### OMSP-TESTENV-02.3 Security testing

**Level.** L2

Check whether the release process includes fuzzing and penetration testing for components exposed to external interfaces (for example Bluetooth, Wi-Fi, cellular, charging, diagnostics, USB and the vehicle network), and whether the results of the cybersecurity validation of ISO/SAE 21434 are available for the vehicle type.

**Evidence.** Test plans, fuzzing campaigns with their coverage, penetration test reports and the status of their findings.

**Expected result.** Components with external interfaces are fuzzed and tested before release, and findings are fixed or formally accepted before production.

### OMSP-TESTENV-02.4 Vulnerability management

**Level.** L2

Check how vulnerabilities reported internally, by suppliers or by external researchers are received, assessed, tracked and fixed, whether there is a public vulnerability disclosure policy and a security contact, and whether actively exploited vulnerabilities can be reported to the authorities within the deadlines that apply.

**Evidence.** The disclosure policy, the security contact published (for example in a `security.txt` file), and the history of a sample of vulnerabilities from report to fix in the field.

**Expected result.** There is a published disclosure policy and a process that tracks each vulnerability until it is fixed in the vehicles in the field, aligned with ISO/IEC 29147 and ISO/IEC 30111.

### OMSP-TESTENV-02.5 Security gates in CI and CD

**Level.** L2

Review the pipelines of the components in scope and check which security checks run automatically (static analysis, dependency and license checks, secret scanning, fuzzing, regression tests on SIL or HIL benches), whether their failure blocks a merge or a release, and who can bypass or disable them.

**Evidence.** Pipeline configuration, the results of the last runs and the list of people who can override a failed gate.

**Expected result.** Security checks run on every change, critical findings block the merge or the release, and overrides are restricted, justified and logged.

### OMSP-TESTENV-02.6 Release build configuration

**Level.** L3

Compare a release build with an engineering build and check whether debug interfaces, engineering diagnostic sessions, verbose logging and test keys are disabled, and whether compiler and platform hardening (stack protection, address space layout randomization, non executable memory, memory protection units on microcontrollers) is enabled.

**Evidence.** Differences found between the builds and the hardening options observed in the release binaries.

**Expected result.** Release builds contain no debug features, engineering services or test keys, and they use the hardening options available on the platform.

## Remediation

* Integrate TARA, secure coding standards, code analysis and fuzzing in the lifecycle.
* Automate security checks in CI and CD and make critical findings block the release.
* Separate release and engineering build configurations and verify the release configuration before production.
* Publish a vulnerability disclosure policy and track vulnerabilities to closure in the field.

## Tools

* [OWASP Threat Dragon](https://github.com/OWASP/threat-dragon), an open source threat modeling tool.
* [Semgrep](https://github.com/semgrep/semgrep), a lightweight static analysis tool for many languages.
* [Cppcheck](https://github.com/cppcheck-opensource/cppcheck), a static analysis tool for C and C++ code.
* [AFL++](https://github.com/AFLplusplus/AFLplusplus), a coverage guided fuzzer.
* [boofuzz](https://github.com/jtpereyda/boofuzz), a framework for fuzzing network protocols.
* [Gitleaks](https://github.com/gitleaks/gitleaks), which finds secrets in Git repositories and can run in pipelines.

## References

* "ISO/SAE 21434:2021 Road vehicles. Cybersecurity engineering". ISO and SAE.
* "ISO/IEC 29147:2018 Information technology. Security techniques. Vulnerability disclosure". ISO and IEC.
* "ISO/IEC 30111:2019 Information technology. Security techniques. Vulnerability handling processes". ISO and IEC.
* ["OWASP Software Assurance Maturity Model (SAMM)". OWASP](https://owaspsamm.org/)
* ["NIST SP 800-218. Secure Software Development Framework (SSDF) Version 1.1". NIST. 2022](https://csrc.nist.gov/pubs/sp/800/218/final)
* ["SEI CERT C Coding Standard". Carnegie Mellon University](https://cmu-sei.github.io/secure-coding-standards/sei-cert-c-coding-standard/)
* ["RFC 9116. A File Format to Aid in Security Vulnerability Disclosure". IETF. 2022](https://www.rfc-editor.org/rfc/rfc9116)
* ["Regulation (EU) 2024/2847 (Cyber Resilience Act)". European Union. 2024](https://eur-lex.europa.eu/eli/reg/2024/2847/oj)
* ["UN Regulation No 155. Uniform provisions concerning the approval of vehicles with regards to cybersecurity and cybersecurity management system". UNECE, published in the Official Journal of the European Union. 2021](https://eur-lex.europa.eu/eli/reg/2021/387/oj)
