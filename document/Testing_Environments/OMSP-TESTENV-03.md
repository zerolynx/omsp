# [OMSP-TESTENV-03] Software supply chain

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Development environment | Supply chain | Not applicable |

## Summary

A modern vehicle runs software from dozens of suppliers and thousands of open source components. The manufacturer must know which components each vehicle contains, so it can react when a vulnerability is published, and must make sure that the software that reaches the vehicle is the software that was built and approved. The software bill of materials (SBOM), in formats such as SPDX or CycloneDX, and the protection of the build and signing infrastructure are the main tools for this.

Compromising a build server or a signing key can be enough to install malicious software in a whole fleet through a legitimate update. UN Regulation No. 156 requires manufacturers to manage the integrity of the software they distribute.

## Test Objectives

* Determine whether an SBOM exists for each software release and whether it is used to monitor vulnerabilities.
* Determine whether the build pipeline is protected against tampering.
* Determine whether signing keys are protected and their use is controlled.
* Determine whether third party and open source components are vetted.

## How to Test

### OMSP-TESTENV-03.1 SBOM

Request the SBOM of a release and compare it with the components found in the software installed in the vehicle.

**Expected result.** The SBOM is complete and accurate, and it is checked against vulnerability databases continuously.

### OMSP-TESTENV-03.2 Build pipeline

Review who can change the build pipelines, how build agents are isolated, whether builds are reproducible and whether the provenance of each artifact is recorded.

**Expected result.** Changes to pipelines require review, build agents are ephemeral and isolated, and each artifact has signed provenance.

### OMSP-TESTENV-03.3 Signing keys

Check where the keys that sign firmware and updates are stored, who can use them and how their use is approved and logged.

**Expected result.** Keys are stored in hardware security modules, their use requires approval by more than one person and every signature is logged.

### OMSP-TESTENV-03.4 Third party components

Review how suppliers deliver software, how their deliveries are verified and how open source dependencies are selected and updated.

**Expected result.** Deliveries are signed and verified, and dependencies come from controlled sources and are kept up to date.

## Remediation

* Produce and monitor SBOMs for every release.
* Harden build pipelines and record provenance.
* Protect signing keys in hardware security modules with multi person approval.

## Tools

* [Syft](https://github.com/anchore/syft), which generates SBOMs from container images and file systems.

## References

* ["CycloneDX". OWASP](https://cyclonedx.org/)
* ["SPDX". The Linux Foundation](https://spdx.dev/)
* ["SLSA, Supply chain Levels for Software Artifacts". OpenSSF](https://slsa.dev/)
* ["UN Regulation No. 156. Software update and software update management system". UNECE](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-156-software-update-and-software-update)
