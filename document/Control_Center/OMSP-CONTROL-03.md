# [OMSP-CONTROL-03] Debug interfaces and firmware protection

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains, Charging infrastructure |
| Attack vector | Physical |
| Vehicle state | Stationary |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.3, 4.3.6, 4.3.7 |

## Summary

Every control unit is a circuit board with a microcontroller or a system on chip, memory chips and, frequently, interfaces used during development and manufacturing. Microcontrollers keep their firmware in internal flash, while systems on chip boot from external NOR or NAND flash, eMMC or UFS memories. The debug interfaces include JTAG (IEEE 1149.1), Arm Serial Wire Debug (SWD), vendor specific debug and trace ports, UART consoles, boot mode pins that start a serial bootloader in the chip's ROM, and test pads used to program the unit at the end of the production line. In production these interfaces should be permanently disabled with fuses, locked with a password unique per unit, or protected by authenticated debug, in which the unit only opens the debug port after verifying a certificate or a response signed by the manufacturer.

The firmware is protected by a chain of trust. Immutable boot code in ROM verifies the signature of the first bootloader with a public key whose hash is stored in one time programmable memory, and each stage verifies the next one before running it. Anti rollback counters stored in fuses or in the hardware security module (HSM) prevent the installation of older signed versions with known vulnerabilities, and firmware stored in external memories can be encrypted with a key held in hardware. Automotive microcontrollers include an HSM, or at least the Secure Hardware Extensions (SHE) defined by AUTOSAR, that stores keys unique to the unit and performs cryptographic operations. These elements are the foundation of SecOC, diagnostic authentication, secure updates under UN Regulation No. 156 and V2X.

The figure shows a secure boot chain and where debug interfaces must be closed.

```mermaid
flowchart LR
    ROM["Boot ROM<br/>immutable code"] -- "verifies with key hash in OTP" --> BL["First stage bootloader"]
    BL -- "verifies signature and version" --> OS["Operating system<br/>or application firmware"]
    OS -- "verifies signature" --> APP["Applications and<br/>calibration data"]
    HSM["HSM or secure element<br/>unique keys and monotonic counters"] -.-> BL
    HSM -.-> OS
    DBG["JTAG, SWD, UART<br/>and boot mode pins"] -. "disabled or authenticated<br/>in production" .-> ROM
```

If debug interfaces remain enabled, or if the firmware and keys are stored without protection, an attacker with physical access to a single unit can extract its firmware, find vulnerabilities that affect the whole model and obtain keys that may be shared by every vehicle. The attacker does not need the victim's vehicle, because units can be bought from scrapyards or online marketplaces, so this control is important even when physical access to the target vehicle is considered unlikely. Even with debug disabled, fault injection (voltage, clock or electromagnetic glitches) can make a chip skip a security check, as researchers showed in 2023 against the AMD based infotainment computer of Tesla.

## Threats

* Extraction of firmware, enabling vulnerability research on a whole model, cloning of units and unlocking of paid features (see [OMSP-BUSLOGIC-02](../Business_Logic/OMSP-BUSLOGIC-02.md)).
* Extraction of keys shared by units or vehicles, such as SecOC keys, diagnostic secrets, immobilizer secrets or back end client certificates.
* Execution of modified firmware to manipulate the odometer, disable safety functions or keep persistent access, when secure boot is missing or can be bypassed.
* Downgrade to an older signed firmware with known vulnerabilities.
* Bypass of protections by fault injection when the hardware has no countermeasures.
* Use of example keys from public documents or tutorials to encrypt or sign firmware.
* Units left in a development or failure analysis lifecycle state, which keeps debug access and test keys enabled.

## Case Studies

* **Read protection of a safety microcontroller bypassed by voltage glitching (2022).** A researcher read the firmware of the electric power steering unit of a 2021 Toyota RAV4 Prime, whose Renesas RH850/P1M-E microcontroller is meant for ASIL-D applications and had programmer access disabled, by voltage fault injection on the debug interface without desoldering the chip. The firmware later allowed the extraction of the SecOC keys of the unit, as described in [OMSP-INTNET-02](../Internal_Network/OMSP-INTNET-02.md). Test cases [OMSP-CONTROL-03.1](#omsp-control-031-debug-interfaces), [OMSP-CONTROL-03.2](#omsp-control-032-firmware-extraction) and [OMSP-CONTROL-03.5](#omsp-control-035-fault-injection-resistance) would identify the exposed interface and the missing countermeasures.
* **Debug password bypassed on several variants of a microcontroller family (2026).** Quarkslab reported that the 16 byte password that locks the debug access of several variants of the RH850 family, the microcontrollers they find most often in automotive assessments, could be bypassed by voltage fault injection in about one minute once the attack was tuned. Test cases [OMSP-CONTROL-03.1](#omsp-control-031-debug-interfaces), [OMSP-CONTROL-03.4](#omsp-control-034-key-management) and [OMSP-CONTROL-03.5](#omsp-control-035-fault-injection-resistance) check that a password unique per unit, and not only the lock itself, limits the impact.
* **Example keys protecting head unit updates (2022).** The owner of a 2021 Hyundai Ioniq found that the firmware updates of its head unit were encrypted with the first AES 128 CBC example key listed in NIST SP 800-38A, and that the key pair used for their signature matched one published in a public programming tutorial. Anyone who found these keys could build update packages that the unit would accept. Test cases [OMSP-CONTROL-03.3](#omsp-control-033-secure-boot) and [OMSP-CONTROL-03.4](#omsp-control-034-key-management) would detect both keys.

## Test Objectives

* Determine whether debug interfaces are enabled in production units or can be enabled again.
* Determine whether firmware can be read from external memories, through the bootloader or through diagnostic services.
* Determine whether the unit only boots firmware signed by the manufacturer and refuses older versions.
* Determine whether cryptographic keys are unique per unit and protected by hardware.
* Determine whether high risk units resist fault injection.
* Determine whether the HSM or SHE is configured securely and whether production units are in their final lifecycle state.

## Before You Start

* **Access.** Spare production units provided by the client, at least two of each model to compare keys and configuration, with the production configuration rather than engineering samples.
* **Information.** Datasheets of the microcontroller or system on chip, the security configuration (fuse map), the secure boot and key management design, and the test reports of the supplier, if the client can share them.
* **Equipment.** A microscope, a multimeter, a logic analyzer, a USB to UART adapter, a JTAG and SWD probe, a flash programmer with clips or sockets, a hot air rework station, and a bench power supply.
* **Safety.** These tests can damage the unit. Use spare units, agree in advance which tests are destructive (chip removal, fault injection), back up every memory before modifying it, and handle extracted keys and firmware as confidential client data that is deleted at the end of the engagement.

## How to Test

### OMSP-CONTROL-03.1 Debug interfaces

**Level.** L3

Identify test points and connectors on the board and check whether JTAG, SWD, vendor debug ports, a serial console or boot mode pins are active and, if so, whether they require authentication.

**Evidence.** Photographs of the board with the interfaces marked, the state of each interface and the result of connection attempts.

**Example.** A sanitized summary of the interfaces found on a gateway board. The serial console is a finding, because it prints the boot log and offers a login prompt in a production unit.

```text
Label   Interface           State                     Authentication
TP1     Two wire debug      Locked                    Password, value under analysis
J5      UART console        Active, 115200 baud       Login prompt
TP7     Boot mode pin       Serial boot rejected      Not applicable
```

**Expected result.** Debug interfaces and serial consoles are permanently disabled or protected by authenticated debug in production units, and boot mode pins do not give access to memory or code execution.

### OMSP-CONTROL-03.2 Firmware extraction

**Level.** L3

Check whether the firmware can be read from external flash, eMMC or UFS memories, from the bootloader, or through diagnostic services (see [OMSP-INTNET-06](../Internal_Network/OMSP-INTNET-06.md)), and whether it is encrypted.

**Evidence.** The methods tried, the data obtained and whether it was encrypted.

**Expected result.** Read protection is enabled in the microcontroller, and firmware stored in external memories is encrypted with a key held in hardware.

### OMSP-CONTROL-03.3 Secure boot

**Level.** L3

Check whether the unit verifies the signature of every boot stage, whether it rejects a modified image, and whether it rejects a downgrade to an older signed version.

**Evidence.** Behavior of the unit with a modified image and with an older signed image.

**Example.** A table with the columns boot stage, signature verified, key location, anti rollback and reaction to a modified image. A bootloader that only checks a CRC before running the application, or a unit that accepts the previous signed release with a known vulnerability, fails.

**Expected result.** A chain of trust from a hardware root of trust verifies every stage, a failed verification leads to a defined safe state, and anti rollback protection prevents downgrades.

### OMSP-CONTROL-03.4 Key management

**Level.** L3

Review the firmware and the memory contents for hardcoded keys, passwords and certificates, compare the keys of two units of the same model, and check where keys are stored and how they are injected during production.

**Evidence.** List of secrets found, the comparison between units and the description of key storage and injection.

**Example.** A table with the columns secret, purpose, location, same value in both units and source. An update encryption key that matches an example value of a public standard, or a debug password that is identical in the two units compared, is recorded as a finding. The report identifies the secrets by purpose and a short fingerprint, never by their value.

**Expected result.** No secret is shared among units, and keys are generated or injected in a protected environment and stored in an HSM or secure element.

### OMSP-CONTROL-03.5 Fault injection resistance

**Level.** L3

For high risk units (gateways, telematics units, key and immobilizer related units, chargers), check whether the chip and the boot code have countermeasures against voltage, clock and electromagnetic fault injection, such as glitch detectors and redundant security checks, and whether the supplier has tested them. Where agreed with the client, verify the countermeasures in a laboratory.

**Evidence.** Countermeasures declared by the chip and software suppliers, their test reports and the results of the laboratory verification.

**Expected result.** High risk units use parts with fault injection countermeasures and boot code with redundant checks, and a successful fault on one unit does not reveal secrets shared with other units.

### OMSP-CONTROL-03.6 Debug unlock through software

**Level.** L3

Check whether debug interfaces, serial consoles or engineering modes can be enabled again through diagnostic routines, bootloader commands, service tools or configuration values, and how this unlock is authorized.

**Evidence.** The unlock mechanisms found and the authorization each one requires.

**Example.** An engineering mode of the head unit that is opened with a four digit code published in owner forums, and that offers the copy of logs and the installation of individual packages from USB, fails, because the code is the same for every unit and is not issued by the manufacturer.

**Expected result.** Debug can only be enabled again with an authorization bound to the individual unit and issued by the manufacturer, every unlock is logged, and no fixed password or shared secret enables debug.

### OMSP-CONTROL-03.7 HSM and SHE configuration

**Level.** L3

Review with the supplier, and where possible read from the units, the configuration of the HSM or the Secure Hardware Extensions. Check whether every key slot in use holds a key unique to the unit, including the master key used to authorize key updates, whether keys are disabled when a debugger is attached or secure boot fails, whether key updates without the unit identifier are disabled, whether keys for encryption and for MAC are separated, and whether the HSM firmware is up to date and its own debug access is closed.

**Evidence.** Key slot table with the purpose, protection flags and uniqueness of each key, the HSM firmware version, and the state of its debug access.

**Example.** A sanitized extract of the key slot table compared between two units. The master key row is a finding, because both units share the same value.

```text
Slot             Purpose               Unique per unit   Write prot.   Boot prot.   Debugger prot.   Wildcard update
MASTER_ECU_KEY   Key update            No, same value    No            No           Yes              Disabled
BOOT_MAC_KEY     Secure boot           Yes               No            No           Yes              Disabled
KEY_1            SecOC body domain     Yes               No            Yes          Yes              Disabled
```

**Expected result.** Every key in use is unique per unit and injected in a protected environment, keys are disabled when a debugger is attached or secure boot fails, key updates require the unit identifier and an authorization from the manufacturer, and the HSM firmware is current and locked.

### OMSP-CONTROL-03.8 Lifecycle states and field returns

**Level.** L3

Check the lifecycle state of the chips of production units (development, production, secured, failure analysis or similar states defined by the chip vendor), whether a unit can return to a state with debug access, and how units returned from the field for failure analysis are opened, which authorization this requires and whether keys are erased when the state changes. Check also whether engineering samples or units in a development state can be obtained on the secondary market.

**Evidence.** Lifecycle state read from each unit, the description of the transitions and the authorization they require, and the procedure for field returns.

**Example.** Of two units bought from a scrapyard, one reports the final secured state and the other still reports a development state with debug access open and test keys loaded. The result is Fail, because the production process does not guarantee the final state for every unit.

**Expected result.** Every production unit is in the final lifecycle state, transitions to states with debug access require an authorization bound to the unit and erase its keys, and field returns follow a documented and logged procedure.

## Remediation

* Disable or lock debug interfaces and serial consoles at the end of the production line, or protect them with authenticated debug bound to each unit.
* Enable read protection, and encrypt firmware stored in external memories with a key held in hardware.
* Enable secure boot from a hardware root of trust with anti rollback protection and a defined reaction to failed verification.
* Generate or inject keys unique per unit in a protected environment and store them in an HSM or secure element, never in the firmware.
* Select parts with fault injection countermeasures for high risk units and include fault injection in their security testing.
* Consider units bought on the secondary market as a threat source in the TARA.
* Never use example keys from standards, tutorials or reference code, and check every release for known public keys before signing.
* Configure the HSM or SHE with keys unique per unit, disable keys when a debugger is attached or secure boot fails, and disable wildcard key updates in production.
* Move every unit to the final lifecycle state at the end of the production line, and erase keys before a unit returns to a state with debug access.

## Tools

* [OpenOCD](https://openocd.org/), open on chip debugger for JTAG and SWD.
* [JTAGulator](https://grandideastudio.com/portfolio/security/jtagulator/), open source hardware that identifies JTAG and UART pins on a board.
* [flashrom](https://www.flashrom.org/), to read and write many flash memory chips.
* [sigrok](https://sigrok.org/), open source signal analysis software for logic analyzers, with protocol decoders for UART, SPI and I2C.
* [binwalk](https://github.com/ReFirmLabs/binwalk), to analyze and extract firmware images.
* [Ghidra](https://github.com/NationalSecurityAgency/ghidra), a software reverse engineering framework.
* [EMBA](https://github.com/e-m-b-a/emba), a firmware security analyzer that finds hardcoded secrets, outdated components and weak configurations.
* [ChipWhisperer](https://github.com/newaetech/chipwhisperer), an open source toolchain for side channel analysis and fault injection testing.

## References

* "ISO/SAE 21434:2021 Road vehicles. Cybersecurity engineering". ISO.
* ["Car Hacker's Handbook". Craig Smith. No Starch Press. 2016](https://opengarages.org/handbook/ebook/)
* ["Platform Firmware Resiliency Guidelines". NIST SP 800-193. NIST. 2018](https://csrc.nist.gov/pubs/sp/800/193/final)
* ["Specification of Secure Hardware Extensions". AUTOSAR. 2025](https://www.autosar.org/fileadmin/standards/R25-11/FO/AUTOSAR_FO_TR_SecureHardwareExtensions.pdf)
* ["Jailbreaking an Electric Vehicle in 2023 or What It Means to Hotwire Tesla's x86-Based Seat Heater". Christian Werling, Niclas Kühnapfel, Hans Niklas Jacob and Oleg Drokin. Black Hat USA. 2023](https://i.blackhat.com/BH-US-23/Presentations/US-23-Werling-Jailbreaking-Teslas.pdf)
* ["Bypassing the Renesas RH850/P1M-E read protection using fault injection". Willem Melching. 2022](https://icanhack.nl/blog/rh850-glitch/)
* ["Bypassing debug password protection on the RH850 family using fault injection". Philippe Azalbert, Quarkslab. 2026](https://blog.quarkslab.com/bypassing-debug-password-protection-on-the-rh850-family-using-fault-injection.html)
* ["How I Hacked my Car". greenluigi1. Programming With Style. 2022](https://programmingwithstyle.com/posts/howihackedmycar/)
