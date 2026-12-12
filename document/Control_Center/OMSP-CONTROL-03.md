# [OMSP-CONTROL-03] Debug interfaces and firmware protection

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains, Charging infrastructure | Physical | Stationary |

## Summary

Every control unit is a circuit board with a microcontroller or a system on chip, memory chips and, frequently, debug interfaces used during development and manufacturing (JTAG, SWD, UART consoles, boot mode pins). If these interfaces remain enabled, or if the firmware and keys are stored without protection, an attacker with physical access to a single unit can extract its firmware, find vulnerabilities that affect the whole model and obtain keys that may be shared by every vehicle.

The attacker does not need the victim's vehicle for this, because units can be bought from scrapyards or online marketplaces. For this reason, this control is important even when physical access to the target vehicle is considered unlikely.

## Test Objectives

* Determine whether debug interfaces are enabled in production units.
* Determine whether firmware can be read from external memories or through the bootloader.
* Determine whether the unit only boots firmware signed by the manufacturer.
* Determine whether cryptographic keys are unique per unit and protected by hardware.

## How to Test

These tests can damage the unit. Use spare units provided by the client and agree in advance which tests are destructive.

### OMSP-CONTROL-03.1 Debug interfaces

Identify test points and connectors on the board and check whether JTAG, SWD or a serial console are active and, if so, whether they require authentication.

**Expected result.** Debug interfaces are permanently disabled or protected by an authenticated debug mechanism in production units.

### OMSP-CONTROL-03.2 Firmware extraction

Check whether the firmware can be read from external flash or eMMC memories, from the bootloader or through diagnostic services, and whether it is encrypted.

**Expected result.** Read protection is enabled in the microcontroller, and firmware stored in external memories is encrypted with a key held in hardware.

### OMSP-CONTROL-03.3 Secure boot

Check whether the unit verifies the signature of every boot stage and whether it rejects a modified image or a downgrade to an older signed version.

**Expected result.** A chain of trust from a hardware root of trust verifies every stage, and anti rollback protection prevents downgrades.

### OMSP-CONTROL-03.4 Key management

Review the firmware and the memory contents for hardcoded keys, passwords and certificates, and check whether keys are unique per unit.

**Expected result.** No secret is shared among units, and keys are stored in a hardware security module or secure element.

## Remediation

* Disable or lock debug interfaces at the end of the production line.
* Enable secure boot with anti rollback protection.
* Encrypt firmware stored in external memories and use unique keys per unit.

## Tools

* [OpenOCD](https://openocd.org/), open on chip debugger for JTAG and SWD.
* [binwalk](https://github.com/ReFirmLabs/binwalk), to analyze and extract firmware images.
* [Ghidra](https://github.com/NationalSecurityAgency/ghidra), a software reverse engineering framework.
* A logic analyzer and a USB to UART adapter.

## References

* ["ISO/SAE 21434:2021 Road vehicles. Cybersecurity engineering". ISO](https://www.iso.org/standard/70918.html)
* ["Car Hacker's Handbook". Craig Smith. No Starch Press. 2016](https://opengarages.org/handbook/ebook/)
