# [OMSP-TESTENV-03] Software supply chain

| Attribute | Value |
|---|---|
| Applies to | Development environment |
| Attack vector | Supply chain |
| Vehicle state | Not applicable |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.3, 4.3.6, 4.3.7 |

## Summary

A modern vehicle runs software from dozens of suppliers and thousands of open source components. The manufacturer must know which components each vehicle contains, so that it can react when a vulnerability is published, and must make sure that the software that reaches the vehicle is the software that was built and approved.

The software bill of materials (SBOM) is the inventory of those components. The two common formats are SPDX, whose version 2.2.1 is published as ISO/IEC 5962 and whose version 3 adds profiles for security and builds, and CycloneDX, published as ECMA-424. An SBOM is only useful if it is accurate and is checked continuously against vulnerability sources, and if it is complemented with Vulnerability Exploitability eXchange (VEX) statements that say whether a known vulnerability actually affects the product. Integrity is the other half of the problem. The SLSA framework defines levels of assurance for the build process, from recording the provenance of each artifact to running builds on hardened, isolated platforms that sign that provenance, and tools such as in-toto and Sigstore let the consumer verify it. For over the air updates, the Uptane framework separates the roles and keys that sign software so that the compromise of a single server or key is not enough to install malicious software in the fleet.

Compromising a build server, a dependency or a signing key can be enough to distribute malicious software to a whole fleet through a legitimate update, as the 2024 backdoor in the xz utils library showed for the open source world. UN Regulation No. 156 requires manufacturers to protect the integrity of the software they distribute, ISO 24089 describes software update engineering, and the EU Cyber Resilience Act requires an SBOM and vulnerability handling for products with digital elements outside vehicle type approval.

The figure shows the path from source code to the vehicle and the test cases that cover each step.

```mermaid
flowchart LR
    SRC["Source code and<br/>supplier deliveries<br/>TESTENV-03.4"] --> BUILD["Isolated build<br/>TESTENV-03.2"]
    DEP["Open source<br/>dependencies<br/>TESTENV-03.4"] --> BUILD
    BUILD --> IMG["Firmware image"]
    BUILD --> SBOM["SBOM and<br/>provenance<br/>TESTENV-03.1"]
    IMG --> CHECK{"Provenance and<br/>policy check<br/>TESTENV-03.5"}
    SBOM --> CHECK
    CHECK --> HSM["Signing with HSM<br/>TESTENV-03.3"]
    HSM --> OTA["Update back end<br/>Uptane repositories"]
    OTA --> VEH["Vehicle verifies<br/>the signatures"]
    SBOM --> MON["Vulnerability monitoring<br/>and VEX<br/>TESTENV-03.6"]
```

## Threats

* Malicious code inserted through a compromised dependency, a supplier delivery or a build server.
* Theft or misuse of the keys that sign firmware and updates.
* Distribution of an artifact that was not built from the reviewed source code.
* Vulnerable components in vehicles in the field that nobody knows about because the inventory is missing or wrong.
* Theft of tokens from developer workstations and pipelines through compromised packages or CI actions, and their use to publish malicious versions.

## Case Studies

* **Backdoor in a compression library (2024).** Andres Freund reported that the upstream repository and the release tarballs of the xz compression library had been backdoored, with one part of the backdoor present only in the distributed tarballs, which could compromise SSH servers on some Linux distributions. Test cases [OMSP-TESTENV-03.4](#omsp-testenv-034-third-party-components) and [OMSP-TESTENV-03.5](#omsp-testenv-035-provenance-verification-before-release) check how components are vetted and whether what is built matches the reviewed source.
* **Compromised GitHub Action (2025).** CISA warned that a widely used third party GitHub Action had been compromised so that workflows using it disclosed secrets such as access keys, personal access tokens, npm tokens and private keys in their logs, and asked organizations to find affected workflows and rotate the exposed secrets. Test cases [OMSP-TESTENV-03.2](#omsp-testenv-032-build-pipeline) and [OMSP-TESTENV-03.7](#omsp-testenv-037-ci-third-party-actions-and-workflow-permissions) target this risk.
* **Self replicating worm in the npm registry (2025).** CISA reported a worm that compromised more than 500 npm packages, searched the infected environments for GitHub personal access tokens and cloud API keys, and recommended pinning dependency versions, rotating developer credentials and requiring phishing resistant multi factor authentication for developer accounts. Test cases [OMSP-TESTENV-03.4](#omsp-testenv-034-third-party-components) and [OMSP-TESTENV-03.8](#omsp-testenv-038-package-registries-and-publishing) check these controls.
* **One supplier stack in many vehicle brands (2025).** The PerfektBlue vulnerabilities in a commercial Bluetooth stack affected infotainment units of several manufacturers, and the researchers had to use public Bluetooth certification data to find which vendors used it. Test cases [OMSP-TESTENV-03.1](#omsp-testenv-031-sbom) and [OMSP-TESTENV-03.6](#omsp-testenv-036-vulnerability-monitoring-and-fleet-impact) check that manufacturers can identify such components and the affected vehicles without outside help.

## Test Objectives

* Determine whether an accurate SBOM exists for each software release and whether it is used to monitor vulnerabilities.
* Determine whether the build pipeline is protected against tampering and records the provenance of each artifact.
* Determine whether signing keys are protected and their use is controlled.
* Determine whether third party and open source components are vetted.
* Determine whether provenance is verified before an artifact is signed and released.
* Determine whether CI workflows and package registry accounts are protected against the theft and misuse of their credentials.

## Before You Start

* **Access.** Read access to the pipeline configuration, the artifact repository, the SBOMs, the signing procedures and their logs, and a software image installed in a test vehicle or bench.
* **Information.** The list of suppliers and the delivery process, the dependency management policy, the signing architecture and the over the air update architecture.
* **Equipment.** SBOM generation and analysis tools, vulnerability scanners, and signature and provenance verification tools.
* **Safety.** Never use production signing keys during the assessment. Review the controls around them, and use test keys for any practical verification.

## How to Test

### OMSP-TESTENV-03.1 SBOM

**Level.** L2

Request the SBOM of a release and compare it with the components found in the software installed in the vehicle, for example with an SBOM generated from the firmware image. Check that it follows a standard format and contains at least the minimum elements recommended by NTIA and CISA, such as supplier, component name, version, unique identifiers and dependency relationships.

**Evidence.** The SBOM provided, the SBOM generated by the tester and the list of differences.

**Example.** A table with one row per difference and columns for the component, the version in the SBOM provided, the version found in the image, and the reason. A Bluetooth stack or an open source library found in the image but missing from the SBOM is a Fail.

**Expected result.** The SBOM is complete and accurate, it is produced automatically for every release, and it is checked against vulnerability databases continuously.

### OMSP-TESTENV-03.2 Build pipeline

**Level.** L2

Review who can change the build pipelines, how build agents are isolated, whether builds are reproducible, whether the provenance of each artifact is recorded and signed, and whether the pipeline is protected against the risks of the OWASP Top 10 CI/CD Security Risks, such as poisoned pipeline execution and insufficient credential hygiene.

**Evidence.** Pipeline configuration, the permissions on pipelines and agents, and a sample of provenance records.

**Example.** An abbreviated provenance record with placeholder values, in the in-toto format used by SLSA, shows what the tester expects to find for each release artifact.

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [{"name": "ecu-app-1.4.2.bin", "digest": {"sha256": "<digest>"}}],
  "predicateType": "https://slsa.dev/provenance/v1",
  "predicate": {
    "buildDefinition": {"externalParameters": {"repository": "<repository>", "ref": "refs/tags/v1.4.2"}},
    "runDetails": {"builder": {"id": "<approved builder>"}}
  }
}
```

**Expected result.** Changes to pipelines require review, build agents are ephemeral and isolated, credentials are short lived and scoped, and each artifact has signed provenance that meets at least SLSA Build Level 2.

### OMSP-TESTENV-03.3 Signing keys

**Level.** L2

Check where the keys that sign firmware, updates and certificates are stored, who can use them, and how their use is approved and logged. Check whether test and production keys are separated and whether the update architecture survives the compromise of a single key.

**Evidence.** Description of the key storage and of the signing workflow, a sample of signing logs and the key hierarchy.

**Example.** A table with one row per key (root, targets, timestamp, ECU firmware, test) and columns for where it is stored, whether it is offline, the people who can use it, the number of approvals required, and whether production vehicles trust it. A test key trusted by production vehicles is a Fail.

**Expected result.** Keys are stored in hardware security modules, their use requires approval by more than one person, every signature is logged, test keys are never trusted by production vehicles, and the update architecture uses separate roles and offline root keys as in Uptane.

### OMSP-TESTENV-03.4 Third party components

**Level.** L2

Review how suppliers deliver software, how their deliveries are verified, how open source dependencies are selected, pinned and updated, and whether the health of the open source projects used is assessed.

**Evidence.** Supplier delivery process, the dependency policy, and a sample of dependencies with their source and update status.

**Expected result.** Deliveries are signed and verified, come with an SBOM, dependencies come from controlled sources, are pinned and kept up to date, and critical open source projects are assessed before adoption.

### OMSP-TESTENV-03.5 Provenance verification before release

**Level.** L2

Check whether the signing service and the update back end verify the provenance of an artifact before signing or distributing it, for example that it was built by the approved pipeline from a reviewed commit, and whether an artifact built elsewhere is rejected.

**Evidence.** Policy applied before signing, and the result of submitting a test artifact without valid provenance in a test environment.

**Example.** A test artifact built on a developer workstation and submitted to the signing service of the test environment is signed without any warning. The result is a Fail, even if the artifact is identical to the one produced by the pipeline.

**Expected result.** Only artifacts with valid provenance from the approved pipeline are signed and distributed, and attempts to sign other artifacts are blocked and logged.

### OMSP-TESTENV-03.6 Vulnerability monitoring and fleet impact

**Level.** L2

Check how a newly published vulnerability in a component is matched against the SBOMs of every release, how the affected vehicles are identified, how VEX statements are produced and shared, and how quickly the information reaches the teams and suppliers who must fix it.

**Evidence.** The monitoring process and tools, and the history of a recent vulnerability from publication to the decision on the affected vehicles.

**Example.** A timeline for a recent vulnerability with one row per milestone (publication, match against the SBOMs, list of affected releases and vehicles, VEX statement, supplier notified, fix released, share of the fleet updated) and the date of each one.

**Expected result.** New vulnerabilities are matched automatically against all releases in the field, affected vehicles are identified, exploitability is documented with VEX, and fixes are planned within defined deadlines.

### OMSP-TESTENV-03.7 CI third party actions and workflow permissions

**Level.** L2

Review the CI workflows of the components in scope and check whether third party actions, plugins and container images are pinned to an immutable reference such as a full commit hash, whether the default permissions of workflow tokens are read only, whether workflows triggered by external contributions can reach secrets, which secrets each job can read, and whether secrets are masked in logs.

**Evidence.** The workflow files, the list of third party actions with the reference used, the permissions of the workflow tokens, and the result of a static analysis of the workflows.

**Example.** A table with one row per third party action and columns for the workflow, the reference used (tag, branch or commit hash), the permissions of the job and the secrets available to it. An action referenced by a mutable tag in a job that can read publishing credentials is a Fail.

**Expected result.** Third party actions are pinned to commit hashes and updated through reviewed changes, workflow tokens have the least permissions needed, untrusted triggers never run with secrets, and secrets are short lived, scoped to the job that needs them and never printed in logs.

### OMSP-TESTENV-03.8 Package registries and publishing

**Level.** L2

For the libraries, SDKs and apps that the organization publishes in public or private registries, check how publishing is authorized, for example with trusted publishing based on short lived identity tokens or with long lived tokens, whether accounts require phishing resistant multi factor authentication, and whether packages carry provenance. For the dependencies the organization consumes, check whether they come through a controlled registry or proxy, whether lock files are enforced and whether install scripts are restricted.

**Evidence.** Publishing configuration and account settings for each registry, the tokens that exist with their scope and age, and the dependency installation settings of the pipelines.

**Expected result.** Packages are published only from the approved pipeline with short lived credentials and provenance, maintainer accounts use phishing resistant multi factor authentication, long lived publishing tokens do not exist, and dependencies are installed from controlled sources with lock files and without unreviewed install scripts.

## Remediation

* Produce SBOMs automatically for every release and monitor them continuously.
* Harden build pipelines, use ephemeral agents and short lived credentials, and record signed provenance.
* Protect signing keys in hardware security modules with multi person approval, and separate test and production keys.
* Verify provenance before signing and distributing an artifact.
* Vet suppliers and open source components, and require signed deliveries with an SBOM.
* Use VEX to communicate whether known vulnerabilities affect each product.
* Pin CI actions to commit hashes, give workflow tokens the least permissions, and keep secrets away from untrusted triggers.
* Publish packages through trusted publishing with provenance, and protect registry accounts with phishing resistant multi factor authentication.

## Tools

* [Syft](https://github.com/anchore/syft), which generates SBOMs from container images and file systems.
* [cdxgen](https://github.com/cdxgen/cdxgen), which generates CycloneDX SBOMs from source code and images.
* [Grype](https://github.com/anchore/grype), a vulnerability scanner that works with SBOMs.
* [OSV-Scanner](https://github.com/google/osv-scanner), which matches dependencies against the OSV vulnerability database.
* [Dependency-Track](https://dependencytrack.org/), an OWASP platform that monitors SBOMs for vulnerabilities.
* [cosign](https://github.com/sigstore/cosign), which signs and verifies artifacts and attestations with Sigstore.
* [slsa-verifier](https://github.com/slsa-framework/slsa-verifier), which verifies SLSA provenance.
* [OpenSSF Scorecard](https://github.com/ossf/scorecard), which assesses the security practices of open source projects.
* [zizmor](https://github.com/zizmorcore/zizmor), a static analysis tool for GitHub Actions workflows.

## References

* ["CycloneDX". OWASP](https://cyclonedx.org/)
* ["SPDX". The Linux Foundation](https://spdx.dev/)
* ["SLSA specification v1.0". OpenSSF](https://slsa.dev/spec/v1.0/)
* ["Uptane Standard". Uptane](https://uptane.org/docs/latest/standard/uptane-standard)
* ["The Minimum Elements For a Software Bill of Materials (SBOM)". NTIA. 2021](https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom)
* ["Minimum Requirements for Vulnerability Exploitability eXchange (VEX)". CISA](https://www.cisa.gov/resources-tools/resources/minimum-requirements-vulnerability-exploitability-exchange-vex)
* ["OWASP Top 10 CI/CD Security Risks". OWASP](https://owasp.org/projects/top-10-cicd-security-risks)
* ["NIST SP 800-204D. Strategies for the Integration of Software Supply Chain Security in DevSecOps CI/CD Pipelines". NIST. 2024](https://csrc.nist.gov/pubs/sp/800/204/d/final)
* ["UN Regulation No 156. Uniform provisions concerning the approval of vehicles with regards to software update and software updates management system". UNECE, published in the Official Journal of the European Union. 2021](https://eur-lex.europa.eu/eli/reg/2021/388/oj)
* ["Regulation (EU) 2024/2847 (Cyber Resilience Act)". European Union. 2024](https://eur-lex.europa.eu/eli/reg/2024/2847/oj)
* "ISO 24089:2023 Road vehicles. Software update engineering". ISO.
* ["backdoor in upstream xz/liblzma leading to ssh server compromise". Andres Freund. oss-security mailing list. 2024](https://www.openwall.com/lists/oss-security/2024/03/29/4)
* ["Supply Chain Compromise of Third-Party tj-actions/changed-files (CVE-2025-30066) and reviewdog/action-setup@v1 (CVE-2025-30154)". CISA. 2025](https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction)
* ["Widespread Supply Chain Compromise Impacting npm Ecosystem". CISA. 2025](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem)
* ["PerfektBlue. 1-Click RCE in Bluetooth". PCA Cyber Security. 2025](https://perfektblue.pcacybersecurity.com/)
* ["Secure use reference". GitHub Docs](https://docs.github.com/en/actions/reference/security/secure-use)
* ["Trusted publishing for npm packages". npm Docs](https://docs.npmjs.com/trusted-publishers/)
