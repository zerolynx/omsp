# [OMSP-TESTENV] Testing Environments

## Summary

Organizations often devote considerable effort to developing their systems securely, analyzing their code and running security audits, but pay less attention to the security of the development environment itself. That environment holds the most valuable assets of a vehicle program, such as source code, signing keys, diagnostic secrets, test plans, calibration data and the infrastructure that builds and distributes software to every vehicle in the field.

The development environment of a vehicle is wider than a software company's. It includes source repositories and CI and CD pipelines, artifact repositories, signing services and the over the air update back end, but also software in the loop (SIL) and hardware in the loop (HIL) test benches, prototype and test fleet vehicles running engineering software, measurement data loggers, engineering diagnostic tools and the exchange platforms shared with dozens of suppliers. Weaknesses in any of them can allow an attacker to modify code before it reaches the vehicle, to steal signing keys, or simply to steal intellectual property by taking advantage of a lower level of security than in production. Incidents such as the backdoor inserted in the xz utils compression library in 2024 show that the threat also comes from the open source components that the vehicle reuses.

Regulation covers these risks. UN Regulation No. 155 requires manufacturers to manage cyber risks across the supply chain, UN Regulation No. 156 requires them to protect the integrity of the software updates they distribute, ISO/SAE 21434 defines the cybersecurity activities of the development lifecycle, and the EU Cyber Resilience Act sets secure development, SBOM and vulnerability handling obligations for products with digital elements that are not covered by vehicle type approval, such as charging points, aftermarket telematics units and many mobile apps.

The figure shows the main elements of a development environment and where each control applies.

```mermaid
flowchart LR
    DEV["Developers and suppliers<br/>TESTENV-01.4"] --> REPO["Source repositories<br/>TESTENV-02"]
    REPO --> CI["CI and CD pipeline<br/>TESTENV-02.5, TESTENV-03.2, 03.7"]
    DEPS["Open source and<br/>supplier components<br/>TESTENV-03.4"] --> CI
    CI --> ART["Artifacts with SBOM<br/>and provenance<br/>TESTENV-03.1"]
    ART --> SIGN["Signing service with HSM<br/>TESTENV-03.3"]
    SIGN --> OTA["Update back end"]
    OTA --> FLEET["Vehicles in the field"]
    CI --> BENCH["SIL and HIL benches,<br/>prototype vehicles<br/>TESTENV-01.3"]
    INFRA["Corporate, cloud and<br/>identity infrastructure<br/>TESTENV-01"] -.- CI
```

## Controls

* [**OMSP-TESTENV-01** Development environment hardening](./OMSP-TESTENV-01.md)
* [**OMSP-TESTENV-02** Secure development lifecycle](./OMSP-TESTENV-02.md)
* [**OMSP-TESTENV-03** Software supply chain](./OMSP-TESTENV-03.md)
