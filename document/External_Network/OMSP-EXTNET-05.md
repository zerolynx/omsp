# [OMSP-EXTNET-05] Over the air updates

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing, Trains |
| Attack vector | Physical, Remote, Supply chain |
| Vehicle state | Stationary |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.1, 4.3.3, 4.3.7 |

## Summary

Over the air (OTA) updates let manufacturers fix vulnerabilities and add functions without bringing the vehicle to a workshop. The same mechanism, if it is not protected, lets an attacker install malicious software in many vehicles at once. For this reason UN Regulation No. 156, mandatory for every new vehicle registered in the EU since July 2024, requires manufacturers to run a Software Update Management System (SUMS), to protect the delivery of updates, to inform the user, to make sure the vehicle is in a safe state during installation and to keep track of the software version of each vehicle type through the RXSWIN (R156 Software Identification Number). ISO 24089 describes how to engineer software updates at the organization and vehicle level.

An update chain usually starts with the build and signing of the software by the manufacturer and its suppliers, continues with a campaign management server that decides which vehicles receive which update and a content delivery network that hosts the packages, and ends in the vehicle. There, the telematics unit downloads the package, an update master (often in the central gateway or a high performance computer) checks it and distributes it to the target control units over the internal networks, usually with the UDS download services, and each target verifies and installs its image, often in an inactive partition so that it can switch back if something fails. The same packages may also be installed by workshops through the diagnostic interface or by the user from a USB drive.

Frameworks such as Uptane define how to sign and verify updates so that the compromise of one server or one key is not enough to install malicious software. Uptane separates an image repository, which signs the software images with keys kept offline, from a director repository, which signs per vehicle instructions online, uses several roles with thresholds and expiration dates, and protects against rollback, freeze and mix and match attacks.

The figure shows an update chain based on Uptane.

```mermaid
flowchart LR
    subgraph OEM["Manufacturer"]
        BUILD["Build and signing<br/>offline keys"] --> IMG["Image repository"]
        CAMP["Campaign management"] --> DIR["Director repository<br/>per vehicle metadata"]
    end
    subgraph VEH["Vehicle"]
        TCU["TCU and update master<br/>full verification"] -- "UDS or SOME/IP" --> ECU1["Target ECU<br/>verifies and installs"]
        TCU -- "UDS or SOME/IP" --> ECU2["Target ECU<br/>verifies and installs"]
    end
    IMG -- "signed images<br/>and metadata" --> TCU
    DIR -- "signed instructions" --> TCU
    USB["USB or workshop<br/>update paths"] -.-> TCU
    TCU -- "signed version report" --> DIR
```

## Threats

* Installation of malicious or modified software in one vehicle or in a whole fleet.
* Rollback to an older version with known vulnerabilities.
* Installation of software intended for another model or another control unit.
* Compromise of the update servers or of an online signing key that is enough to sign malicious updates.
* Installation while driving, or an interrupted installation that leaves the vehicle unusable.
* Alternative update paths, such as USB or workshop flashing, that skip the checks of the OTA path.

## Case Studies

* **Update keys taken from public examples (2022).** The owner of a 2021 Hyundai Ioniq documented that the key used to encrypt the update packages of its head unit was the first example key of NIST SP 800-38A, and that the RSA key used to sign the images matched a key published in a programming tutorial, so anyone could decrypt the packages and sign modified ones. Test cases [OMSP-EXTNET-05.7](#omsp-extnet-057-update-key-management) and [OMSP-EXTNET-05.2](#omsp-extnet-052-package-signature) target this weakness.
* **Insufficient validation of update packages in a head unit (2024).** At Pwn2Own Automotive 2024, researchers ran their own code on a Sony XAV-AX5500 aftermarket head unit because it lacked proper validation of software update packages, a vulnerability later published as ZDI-24-874 and fixed by Sony. Test cases [OMSP-EXTNET-05.2](#omsp-extnet-052-package-signature) and [OMSP-EXTNET-05.8](#omsp-extnet-058-alternative-update-paths) would detect it.
* **Update files processed before verification (2024).** The Zero Day Initiative published vulnerabilities in the Mazda Connect head unit that a crafted USB device could exploit in minutes, including command injection in the functions that locate and extract the files of software updates and a microcontroller, connected to the vehicle buses, that accepted a modified firmware image without validation. The vulnerabilities were unpatched at the time of publication. Test cases [OMSP-EXTNET-05.9](#omsp-extnet-059-verification-before-processing), [OMSP-EXTNET-05.8](#omsp-extnet-058-alternative-update-paths) and [OMSP-EXTNET-05.2](#omsp-extnet-052-package-signature) cover these weaknesses.
* **Over the air update recalled after loss of motive power (2025).** FCA US recalled 24,238 Jeep Wrangler 4xe plug in hybrids because a telematics box software update delivered over the air could cause incomplete communication with the hybrid control processor, which could then reset while driving. The records of the update campaign were used to identify the affected vehicles. Test cases [OMSP-EXTNET-05.10](#omsp-extnet-0510-campaign-rollout-monitoring-and-halt) and [OMSP-EXTNET-05.6](#omsp-extnet-056-software-version-reporting) check how campaigns are staged, monitored and traced.

## Test Objectives

* Determine whether update packages are signed and whether every target verifies the signature.
* Determine whether the vehicle accepts older versions (rollback) or packages for other models.
* Determine whether an interrupted update leaves the vehicle in a safe state.
* Determine whether updates are only installed in a safe vehicle state and with the user's consent when required.
* Determine whether the key management and the alternative update paths offer the same protection as the OTA path.
* Determine whether packages are verified before their contents are processed, and whether faulty campaigns can be detected and stopped.

## Before You Start

* **Access.** A test vehicle or a bench with the update master and representative target units, access to a test update campaign, and current and older signed packages provided by the client.
* **Information.** Description of the update architecture, the signing and key management process, the list of update paths (OTA, USB, workshop) and the documentation produced for UN Regulation No. 156.
* **Equipment.** An intercepting proxy, a stable power supply for the bench, a controllable power and network interruption setup, and tools to analyze update packages.
* **Safety.** Failed or modified updates can make units unusable. Run modification and interruption tests on a bench or on a test vehicle with spare units, and agree a recovery procedure with the client before starting.

## How to Test

### OMSP-EXTNET-05.1 Update channel

**Level.** L2

Capture the communication between the vehicle and the update servers and check whether it is encrypted, whether the servers are authenticated, and whether package metadata or campaign instructions can be modified, replayed or withheld without the vehicle noticing.

**Evidence.** Captured update traffic, the TLS configuration and the behavior of the vehicle with modified, replayed or expired metadata.

**Example.** A result table for the metadata tests. Modified metadata, with one byte changed in a target hash, is rejected (Pass). Metadata replayed from the previous campaign is accepted and the vehicle reports itself as up to date (Fail). Metadata that expired two days earlier is still accepted, so the vehicle can be frozen on an old version (Fail).

**Expected result.** TLS with certificate validation, and signed metadata with expiration dates as defined by Uptane or an equivalent framework, so that modified, replayed or stale metadata is rejected.

### OMSP-EXTNET-05.2 Package signature

**Level.** L2

On a bench, check whether the update master and each target ECU accept a modified package, a package signed with an untrusted key, or a package for another model or another hardware revision.

**Evidence.** Result of each installation attempt on the update master and on each target unit, with the log entries generated.

**Example.** A matrix with one row per package variant (image with one byte changed and the original signature, image signed with a test key that is not in the trust store, correctly signed image for another hardware revision) and one column each for the update master and for each target unit. A target unit that flashes the image for another hardware revision because only the update master checks compatibility is a Fail.

**Expected result.** Each target, or the update master on its behalf when the target cannot verify signatures, verifies the signature and the compatibility of the package before installation, and rejects anything else.

### OMSP-EXTNET-05.3 Rollback protection

**Level.** L2

Check whether an older, correctly signed version can be installed through each update path.

**Evidence.** Versions tested and the result of each installation attempt.

**Example.** With version 5.2 installed, the correctly signed version 5.0 is rejected through the OTA path (Pass) but accepted from a USB drive (Fail). The finding is reported against this test case and against [OMSP-EXTNET-05.8](#omsp-extnet-058-alternative-update-paths).

**Expected result.** Rollback to a version with known vulnerabilities is rejected, through version checks in the metadata and anti rollback counters in the target units.

### OMSP-EXTNET-05.4 Interrupted updates

**Level.** L2

Interrupt the download and the installation (loss of power, loss of connectivity, ignition cycle) at different stages and check the state of the vehicle afterwards.

**Evidence.** Stage of each interruption and the state of each unit and of the vehicle afterwards.

**Example.** A table with one row per interruption, with the stage, the state of each unit afterwards, whether the vehicle could be driven and whether the result was reported. A power cut at 60 percent of the flashing of the body controller after which the unit starts from its previous partition, the vehicle can be driven and the failure is reported at the next connection is a Pass.

**Expected result.** The vehicle returns to the previous version or completes the update, remains operable, and reports the result to the back end.

### OMSP-EXTNET-05.5 Installation conditions

**Level.** L2

Check whether installation requires the vehicle to be stopped and in a safe state, whether the vehicle checks that there is enough energy to complete it, and whether the user is informed of the content and consequences of the update and gives consent when required by UN Regulation No. 156.

**Evidence.** Preconditions enforced by the vehicle, the information shown to the user and the behavior when a precondition is not met.

**Expected result.** Updates that affect driving functions are only installed with the vehicle stopped and secured, with enough energy, after informing the user, and the vehicle cannot be driven while such an installation is in progress.

### OMSP-EXTNET-05.6 Software version reporting

**Level.** L2

Compare the software versions reported by the vehicle to the back end, the versions shown to the user and the versions actually installed in each unit, and check whether the report is signed by the vehicle and whether an inconsistent unit is detected.

**Evidence.** Version report sent by the vehicle, versions read from each unit and the reaction of the back end to a mismatch.

**Example.** A comparison of the versions reported to the back end and the versions read from each unit with diagnostic services. The back end did not flag the mismatch of the body controller, which is a Fail.

```text
unit   reported   read from unit   match
GW     04.12.01   04.12.01         yes
BCM    02.07.00   02.06.03         NO
TCU    11.0.4     11.0.4           yes
```

**Expected result.** The vehicle reports signed and accurate versions for every unit, consistent with the RXSWIN, and the back end detects units whose software does not match the expected configuration.

### OMSP-EXTNET-05.7 Update key management

**Level.** L3

Review how update signing keys are generated, stored and used, whether image signing keys are kept offline in hardware security modules, whether critical roles require several signatures, how keys are rotated and revoked in vehicles, and whether the compromise of the online servers alone is enough to sign an update that vehicles will accept.

**Evidence.** Key management procedures, the roles and thresholds used, and the result of the review of a key rotation.

**Example.** A key inventory with one row per role (root, targets, snapshot, timestamp, director) and columns for key type, storage, signature threshold, date of the last rotation and who can use it. An image signing key kept as a file on a build server and used without a second approver is a finding.

**Expected result.** Keys are separated by role, critical keys are kept offline in hardware security modules, thresholds protect the most critical roles, keys can be rotated and revoked in the field, and no single online system can sign an update accepted by vehicles.

### OMSP-EXTNET-05.8 Alternative update paths

**Level.** L2

Identify every other way to update the software of the vehicle, such as USB drives, workshop diagnostic tools, end of line stations and depot networks for trains, and check whether each one applies the same signature, compatibility and rollback checks as the OTA path.

**Evidence.** List of update paths and the result of installing a modified, foreign or older package through each one.

**Expected result.** Every update path enforces the same verification, and paths that are not needed in production are disabled.

### OMSP-EXTNET-05.9 Verification before processing

**Level.** L2

Check that the update master and the target units verify the signature of the metadata and of the packages before they parse, decompress or extract their contents, and that file names, paths, sizes and version strings found inside a package are treated as untrusted input. Use malformed packages without a valid signature, and packages signed with the test keys of the client to check how the content is parsed after verification.

**Evidence.** Processing steps observed before the signature check (logs, traces or analysis of the update software), and the reaction of each unit to the malformed packages.

**Example.** A log excerpt that shows the unit extracting a package before checking its signature. The package is rejected in the end, but extracting it first exposes the archive parser to unsigned input, which is a finding.

```text
10:02:11 update  USB volume mounted, package PKG_TEST.bin found
10:02:12 update  extracting archive to temporary directory
10:02:19 update  signature check failed, package rejected
```

**Expected result.** Signatures over the metadata or the whole package are verified before any content is parsed, decompressed or extracted, only a minimal and robust header parser runs before verification, and file names, paths and other fields from the package are validated and never passed to a shell.

### OMSP-EXTNET-05.10 Campaign rollout, monitoring and halt

**Level.** L2

Review how update campaigns are released, including the compatibility checks between the new software and the other units of the vehicle, the staged rollout to small groups of vehicles, the monitoring of installation results and of field failures after installation, the ability to pause a campaign and the ability to roll back or remedy vehicles that are already updated. In a test campaign, check that a failure reported by a vehicle stops the next stage.

**Evidence.** Campaign release procedure, the criteria used to move from one stage to the next, and the result of a test campaign with an induced failure.

**Example.** A campaign record with columns for stage, number of vehicles, failures reported, threshold and decision, for example stage 1 with 100 test vehicles, 2 failures reported, a threshold of 1 percent and the campaign paused automatically, which is a Pass.

**Expected result.** Campaigns are tested against the software of the other units they interact with, released in stages, monitored for installation and field failures, paused automatically when a threshold is exceeded, and vehicles that received a faulty update can be rolled back or fixed and identified from the campaign records.

## Remediation

* Adopt an update framework with signed metadata, separation of roles and offline keys, such as Uptane.
* Verify signatures and compatibility on each target ECU, or on the update master for units that cannot do it, and protect against rollback.
* Use A and B partitions or equivalent recovery mechanisms, and enforce safe state and energy preconditions before installation.
* Report signed software versions from the vehicle and keep them consistent with the RXSWIN.
* Apply the same checks to USB, workshop and depot update paths.
* Verify signatures before parsing or extracting any content of an update, and never pass fields of a package to a shell.
* Release campaigns in stages with monitoring, automatic pause thresholds and a tested rollback or remedy.

## Tools

* [Wireshark](https://www.wireshark.org/), to analyze the update traffic.
* [mitmproxy](https://mitmproxy.org/), to test how the vehicle handles modified, replayed or stale update metadata.
* [binwalk](https://github.com/ReFirmLabs/binwalk), to analyze update packages.
* [unblob](https://unblob.org/), an extraction suite for firmware and update package formats.
* [aktualizr](https://github.com/uptane/aktualizr), an open source Uptane client that can be used as a reference for the expected verification behavior.

## References

* "UN Regulation No. 156. Software update and software update management system". UNECE.
* "ISO 24089:2023 Road vehicles. Software update engineering". ISO.
* ["Uptane Standard 2.1.0". Uptane](https://uptane.org/docs/2.1.0/standard/uptane-standard)
* ["Uptane: Securing Software Updates for Automobiles". Trishank Karthik Kuppusamy and others. escar Europe. 2016](https://ssl.engineering.nyu.edu/papers/kuppusamy_escar_16.pdf)
* ["Uptane". Uptane](https://uptane.org/)
* ["How I Hacked my Car". Programming With Style. 2022](https://programmingwithstyle.com/posts/howihackedmycar/)
* ["ZDI-24-874. Sony XAV-AX5500 Insufficient Firmware Update Validation Remote Code Execution Vulnerability". Zero Day Initiative. 2024](https://www.zerodayinitiative.com/advisories/ZDI-24-874/)
* ["Multiple Vulnerabilities in the Mazda In-Vehicle Infotainment (IVI) System". Dmitry Janushkevich. Zero Day Initiative. 2024](https://www.zerodayinitiative.com/blog/2024/11/7/multiple-vulnerabilities-in-the-mazda-in-vehicle-infotainment-ivi-system)
* ["Part 573 Safety Recall Report 25V710". FCA US LLC and National Highway Traffic Safety Administration. 2025](https://static.nhtsa.gov/odi/rcl/2025/RCLRPT-25V710-7238.pdf)
