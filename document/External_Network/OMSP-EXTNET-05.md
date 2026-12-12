# [OMSP-EXTNET-05] Over the air updates

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing, Trains | Remote, Supply chain | Stationary |

## Summary

Over the air (OTA) updates let manufacturers fix vulnerabilities and add functions without bringing the vehicle to a workshop. The same mechanism, if it is not protected, lets an attacker install malicious software in many vehicles at once. For this reason UN Regulation No. 156 requires manufacturers to run a Software Update Management System, and ISO 24089 describes how to engineer software updates.

An update chain usually includes the update server, the telematics unit that downloads the package, a master unit that distributes it, and the target ECUs that verify and install it. Frameworks such as Uptane define how to sign and verify updates so that the compromise of one server is not enough to install malicious software.

## Test Objectives

* Determine whether update packages are signed and whether every target verifies the signature.
* Determine whether the vehicle accepts older versions (rollback) or packages for other models.
* Determine whether an interrupted update leaves the vehicle in a safe state.
* Determine whether updates are only installed in a safe vehicle state and with the user's consent when required.

## How to Test

### OMSP-EXTNET-05.1 Update channel

Capture the communication between the vehicle and the update server and check whether it is encrypted, whether the server is authenticated and whether package metadata can be modified.

**Expected result.** TLS with certificate validation, and signed metadata as defined by Uptane or an equivalent framework.

### OMSP-EXTNET-05.2 Package signature

In a laboratory, check whether a target ECU accepts a modified package, a package signed with an untrusted key or a package for another model.

**Expected result.** Each target verifies the signature and the compatibility of the package before installation.

### OMSP-EXTNET-05.3 Rollback protection

Check whether an older, correctly signed version can be installed.

**Expected result.** Rollback to a version with known vulnerabilities is rejected.

### OMSP-EXTNET-05.4 Interrupted updates

Interrupt the download and the installation (loss of power, loss of connectivity) and check the state of the vehicle afterwards.

**Expected result.** The vehicle returns to the previous version or completes the update, and remains operable.

### OMSP-EXTNET-05.5 Installation conditions

Check whether installation requires the vehicle to be stopped and in a safe state, and whether the user is informed as required by UN Regulation No. 156.

**Expected result.** Updates that affect driving functions are only installed with the vehicle stopped, after informing the user.

## Remediation

* Adopt an update framework with signed metadata and separation of keys, such as Uptane.
* Verify signatures on each target ECU and protect against rollback.
* Use A/B partitions or equivalent recovery mechanisms.

## Tools

* [Wireshark](https://www.wireshark.org/), to analyze the update traffic.
* [binwalk](https://github.com/ReFirmLabs/binwalk), to analyze update packages.

## References

* ["UN Regulation No. 156. Software update and software update management system". UNECE](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-156-software-update-and-software-update)
* "ISO 24089:2023 Road vehicles. Software update engineering". ISO.
* ["Uptane Standard". Uptane](https://uptane.org/)
