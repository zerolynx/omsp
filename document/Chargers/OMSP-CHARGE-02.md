# [OMSP-CHARGE-02] Charging points

| Attribute | Value |
|---|---|
| Applies to | Charging infrastructure |
| Attack vector | Physical, Short range, Remote |
| Vehicle state | Charging, Not applicable |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.5, 4.3.7 |

## Summary

A charging point is an embedded system connected at the same time to the electrical grid, to the vehicle and to the back end of its operator. Inside there is usually a power stage with contactors, residual current protection and, in DC chargers, power converter modules; a charge controller that talks to the vehicle over the control pilot and power line communication; a main controller, often running embedded Linux, with the OCPP client and the user interface; a cellular modem or an Ethernet or Wi-Fi link; an RFID reader and a display; and, at many public DC stations, a payment terminal. A calibrated energy meter records the energy delivered, and in some markets it signs its readings so that customers can verify their bill.

Charging points also offer local interfaces for installers and maintenance staff, such as a web page, a Bluetooth or Wi-Fi commissioning app, a USB port or a serial console, and debug ports on the boards. Many expose local energy management interfaces, for example Modbus TCP, EEBus or an OCPP local controller, so that a building or a site controller can limit their current. Public charging points are installed where anybody can touch them, and home chargers sit on networks the operator does not control. At the Pwn2Own Automotive competitions of 2024 and 2025 several research teams took full control of commercial home and public chargers, which shows that this attack surface is real.

Several rules now apply to the security of charging points. In the EU, chargers with radio interfaces must meet the cybersecurity requirements of the Radio Equipment Directive since 1 August 2025, with the EN 18031 harmonised standards, and chargers are products with digital elements under the Cyber Resilience Act, whose main obligations apply from 11 December 2027. In Great Britain, private smart charge points must meet the security requirements of the Electric Vehicles (Smart Charge Points) Regulations 2021. ElaadNL and ENCS publish requirements based on IEC 62443 that many operators use in their procurement.

The figure shows the typical components of a public DC charging point and its connections.

```mermaid
flowchart LR
    subgraph CPT["Charging point"]
        MAIN["Main controller<br/>OCPP client and user interface"]
        CC["Charge controller<br/>control pilot and PLC"]
        PWR["Power stage<br/>contactors, protection, converters"]
        METER["Energy meter"]
        RFID["RFID reader and display"]
        LOCAL["Installer interfaces<br/>web, Bluetooth, USB, debug"]
        PAY["Payment terminal"]
    end
    MAIN --- CC
    CC --- PWR
    MAIN --- METER
    MAIN --- RFID
    MAIN --- LOCAL
    MAIN -.- PAY
    CC -- "Charging cable" --> EV["Vehicle"]
    MAIN -- "OCPP over cellular,<br/>Ethernet or Wi-Fi" --> CSMS["Operator back end"]
    PAY -- "Card payment" --> PSP["Payment provider"]
    EMS["Site energy manager<br/>Modbus, EEBus or OCPP"] --> MAIN
```

![OMSP](../../images/charger.png)

## Threats

* Remote takeover of the charging point through an exposed service, a vulnerable OCPP client or an insecure update, and its use as a foothold in the operator network.
* Physical access to debug ports, SIM cards or storage that reveals credentials shared by every charging point of the operator.
* Changes to current limits or protections that damage the vehicle, the cable or the electrical installation.
* Tampering with the payment terminal or the energy meter to steal card data or to bill incorrectly.
* Interception or manipulation of OCPP traffic to start free sessions or to impersonate the charging point.
* Use of many compromised charging points to switch large loads on and off at the same time.
* A malicious vehicle, or a device plugged into the charging connector, takes control of the charging point through the charging cable.

## Case Studies

* **Default credentials on an exposed web interface (2024).** CISA advisory ICSA-24-130-02 described DC charging points whose web interface, when exposed by a misconfiguration, still accepted the publicly known default administrator credentials, which could let an attacker disable the device, bypass payment or access payment data. The manufacturer moved to unique passwords per device. Test cases [OMSP-CHARGE-02.2](#omsp-charge-022-local-management-interfaces) and [OMSP-CHARGE-02.4](#omsp-charge-024-internet-exposure) detect this weakness.
* **Modbus enabled by default (2025).** CISA advisory ICSA-25-135-08 reported AC chargers that shipped with the Modbus service enabled by default, so that anyone on the same network could control the charger, and whose microcontroller lacked an immutable hardware root of trust. Test cases [OMSP-CHARGE-02.5](#omsp-charge-025-firmware-and-updates) and [OMSP-CHARGE-02.8](#omsp-charge-028-local-energy-management-interfaces) target both issues.
* **Firmware updates that owners cannot see (2025).** DIVD and an independent researcher reported 17 vulnerabilities in the AC chargers of one manufacturer, including command injection with root privileges, plaintext default credentials in the firmware and firmware files that executed a script while being processed. The fixed firmware was made available through distributors, so owners depended on intermediaries to learn about it and install it. Test cases [OMSP-CHARGE-02.2](#omsp-charge-022-local-management-interfaces), [OMSP-CHARGE-02.5](#omsp-charge-025-firmware-and-updates) and [OMSP-CHARGE-02.12](#omsp-charge-0212-security-updates-and-advisories) cover these findings.
* **Chargers compromised at Pwn2Own Automotive (2026).** At the 2025 edition a team took control of a home charger through its charging connector, and at the 2026 edition many teams reached code execution on home chargers and on a DC charger, some through the charging connector and others by combining hardcoded credentials with firmware downloads that were not checked for integrity. Test cases [OMSP-CHARGE-02.5](#omsp-charge-025-firmware-and-updates) and [OMSP-CHARGE-02.9](#omsp-charge-029-charging-cable-interface) target these paths.

## Test Objectives

* Determine whether the charging point is protected against physical tampering.
* Determine whether its local and remote management interfaces require authentication.
* Determine whether communication with the back end is encrypted and authenticated.
* Determine whether firmware, configuration and credentials are protected.
* Determine whether electrical safety, payment and energy management functions are protected from the rest of the system.
* Determine whether the charging point resists malicious input from the vehicle side and keeps its session state and billing data consistent.
* Determine whether security updates are published and can reach the charging points in the field.

## Before You Start

* **Access.** A charging point of the same model and firmware as the deployed ones, installed in a laboratory, and access to a test back end. Public charging points are out of scope unless the operator has given written permission.
* **Information.** Installation and service manuals, the OCPP version and security profile, the list of local interfaces, the hardware architecture and the firmware update process.
* **Equipment.** A test CSMS that supports the OCPP versions in use, a network tap or a switch with port mirroring, a vehicle emulator to start sessions without a car, a serial adapter and a debug probe.
* **Safety.** Charging points work with mains voltage and, for DC, with high voltage. Open enclosures and connect to boards only with the power stage disconnected or with the support of a qualified electrician, and agree in advance which firmware writes are allowed.

## How to Test

### OMSP-CHARGE-02.1 Physical security

**Level.** L2

Check the enclosure, the locks, the tamper detection switches and the exposed ports (Ethernet, USB, debug headers, SIM slot, removable storage). Check whether opening the enclosure is detected and reported, and whether the SIM card can be used outside the charging point.

**Evidence.** Photos of the exposed interfaces, the tamper events received by the back end and the result of using the SIM card in another device.

**Example.** A table with one row per interface (Ethernet port, USB port, debug header, SIM slot, removable storage) and columns for its location, whether it can be reached without opening the enclosure, whether opening the enclosure raised a tamper event in the back end, and the delay until that event arrived.

**Expected result.** Opening the enclosure is detected and reported to the back end, debug interfaces are disabled or locked in production, and the SIM card only works on the operator's private network and with the device it was issued for.

### OMSP-CHARGE-02.2 Local management interfaces

**Level.** L2

Review the installer and maintenance interfaces (web page, Bluetooth or Wi-Fi commissioning, USB, serial console) for default or shared credentials, missing authentication, hidden service accounts and functions that change electrical parameters or the address of the back end.

**Evidence.** List of local interfaces with the authentication they require and the functions available from each one.

**Example.** An installer web page that accepts the default password printed in the public installation manual, or a commissioning app that changes the maximum current over Bluetooth without pairing, is a Fail.

**Expected result.** Each charging point has unique credentials, local interfaces are disabled when not in use or require physical presence, and changing electrical limits or the back end address requires authenticated and logged access.

### OMSP-CHARGE-02.3 Communication with the back end

**Level.** L2

Identify the OCPP version and the security profile in use and check whether traffic can be read or modified. OCPP 2.0.1 and the security whitepaper for OCPP 1.6 define three security profiles, basic authentication without TLS, TLS with basic authentication, and TLS with client certificates. Check the TLS version and cipher suites, the validation of the back end certificate, how the password or the client certificate is provisioned and renewed, and whether the charging point accepts a lower security profile than the one configured.

**Evidence.** TLS configuration observed, the reaction of the charging point to a back end that presents an untrusted certificate, and the security related configuration variables.

**Example.** A configuration like the following, read from a charging point in the laboratory with placeholder identifiers, is a Fail, because the password and every OCPP message travel without TLS.

```text
OCPP version        1.6J
SecurityProfile     1 (basic authentication without TLS)
Connection URL      ws://csms.example.com/ocpp/CP-TEST-0001
```

**Expected result.** Security profile 3 (mutual TLS with a certificate unique to each charging point) or, at least, profile 2 with a unique strong password, always with TLS 1.2 or later. The charging point validates the back end certificate, never moves to a lower security profile, and only accepts commands that change charging or configuration from the authenticated back end.

### OMSP-CHARGE-02.4 Internet exposure

**Level.** L1

Check whether management services of the charging point (web interfaces, SSH, Telnet, Modbus, OCPP endpoints in server mode) are reachable from the Internet, from the cellular network or from the local network the charging point is connected to.

**Evidence.** Scan results from each network position in scope.

**Example.** A scan from the cellular network that finds the installer web interface and an SSH service listening on the address of the SIM card of the charging point is a Fail, even if both services require a password.

**Expected result.** No management service is exposed. The charging point only opens outbound connections to its back end, through a private cellular network or a firewall.

### OMSP-CHARGE-02.5 Firmware and updates

**Level.** L3

Check whether firmware updates are signed and verified before installation, whether the bootloader enforces secure boot, whether older vulnerable versions can be installed again, and whether firmware, credentials and keys can be extracted or modified through physical access to the boards.

**Evidence.** Result of installing a modified image and an older image, the configuration of the boot chain, and what could be read from flash memory and debug ports.

**Example.** If the charging point installs an image whose signature was removed, runs a script contained in the update package before checking its signature, or accepts the previous version with a known vulnerability, the result is Fail.

**Expected result.** Secure boot and signed firmware updates, as in the secure firmware update use case of OCPP 2.0.1, with protection against rollback, encrypted storage of credentials and a hardware protected key store.

### OMSP-CHARGE-02.6 Electrical safety functions

**Level.** L3

Review, together with the manufacturer, which safety functions (overcurrent, overtemperature, residual current detection, insulation monitoring for DC, emergency stop, cable lock) depend on software, and whether they can be changed through local interfaces, OCPP configuration or firmware updates.

**Evidence.** List of safety functions, the component that implements each one and the interfaces that can change its parameters.

**Expected result.** Electrical protection does not depend only on configurable software. Hardware protections remain active regardless of the configuration received, and software limits cannot be raised above the rating of the installation.

### OMSP-CHARGE-02.7 Payment terminal and ad hoc charging

**Level.** L2

Where the charging point offers ad hoc payment with a payment card or a contactless device, as AFIR requires at many public charging points, check how the payment terminal is integrated. Check whether it is a certified payment device, whether it is separated from the main controller, what the main controller, the logs and the OCPP messages receive about the card, and whether the amount reserved and charged matches the price shown and the energy delivered.

**Evidence.** Architecture of the payment integration, the data exchanged between the terminal and the main controller, and the logs and OCPP messages of a session paid with a test card from the payment provider's test environment.

**Expected result.** Card data is handled only by the certified payment terminal and the payment provider, the main controller and the back end only receive a token or a masked reference, and the amount charged matches the price shown before the session.

### OMSP-CHARGE-02.8 Local energy management interfaces

**Level.** L2

Identify the interfaces that a building, a site controller or a local OCPP controller uses to limit the power of the charging point, such as Modbus TCP, EEBus or the OCPP local controller, and check whether they require authentication and whether the values received are checked against the limits of the installation.

**Evidence.** List of energy management interfaces, the authentication observed and the reaction of the charging point to out of range limits.

**Example.** A charging point that answers Modbus TCP requests from any address of the local network, and accepts a write of a current limit above the rating of the installation, is a Fail even if the network is described as private.

**Expected result.** Energy management interfaces are only reachable from the local management network, require authentication where the protocol supports it, and cannot raise the current above the configured rating of the installation.

### OMSP-CHARGE-02.9 Charging cable interface

**Level.** L3

From a vehicle emulator connected to the charging cable, check how the charge controller handles malformed, oversized or out of order SLAC, SECC discovery and V2G messages, manipulated control pilot signals and unexpected changes of protocol, and whether a fault in the charge controller can be used to reach the main controller or the connection to the back end.

**Evidence.** Inputs sent from the vehicle side, crashes or restarts of the charge controller with the last message received, and the network paths between the charge controller and the other components.

**Example.** A restart of the charge controller after a malformed message from the emulator, recorded with its time and the message that caused it, is a Fail even if the charging point recovers on its own.

**Expected result.** The charge controller rejects invalid input without crashing, runs with the least privileges it needs, and is separated from the main controller, so that a vehicle or a device plugged into the connector cannot take control of the charging point.

### OMSP-CHARGE-02.10 Session state integrity

**Level.** L2

From the test back end and a vehicle emulator, send remote stop, authorization withdrawal, connector unlock and reset commands while the session is changing state, for example during authorization, during the cable check or while the vehicle pauses charging, and check that the final state of the charging point matches the commands.

**Evidence.** Sequences of commands and events with timestamps, the final state of the session and of the power stage, and the meter values reported.

**Expected result.** Every command is applied consistently whatever its timing, a stopped or deauthorized session does not keep delivering energy, and the state reported to the back end matches the state of the power stage.

### OMSP-CHARGE-02.11 Signed meter values

**Level.** L2

Where the charging point signs meter readings for billing, as calibration law requires in some markets, check that the signed record covers the session, the identifier of the user and the charging point, that the public key of the meter is shown on the device and in its documentation, and that verification software rejects a modified record.

**Evidence.** A signed record of a test session, the public key observed on the device, and the result of verifying the original record and a modified copy.

**Example.** An abbreviated record of a test session in the Open Charge Metering Format, with placeholder values, as it should be handed to the customer. Changing any reading in it must make the signature check fail.

```text
OCMF|{"FV":"1.4","GI":"<gateway model>","GS":"<gateway serial>","PG":"T<number>",
"MV":"<meter vendor>","MS":"<meter serial>","IS":true,"IT":"ISO14443","ID":"<token>",
"RD":[{"TM":"2026-03-01T10:00:00,000+0100 S","TX":"B","RV":1234.500,"RU":"kWh","ST":"G"},
{"TM":"2026-03-01T10:40:00,000+0100 S","TX":"E","RV":1262.300,"RU":"kWh","ST":"G"}]}
|{"SD":"<signature>"}
```

**Expected result.** Readings used for billing are signed by the meter, the signature covers the session and identification data, and customers can verify their bill with the public key of the meter.

### OMSP-CHARGE-02.12 Security updates and advisories

**Level.** L1

Check whether the manufacturer publishes firmware versions, release notes and security advisories, states the support period of the model, has a vulnerability disclosure contact, and gives owners and operators a way to see the installed version and to receive updates, remotely or through the operator back end.

**Evidence.** Links to the advisories, the support period and the disclosure policy, and the firmware version shown by the charging point compared with the latest version published.

**Expected result.** Security fixes and the versions that contain them are published, the installed version can be checked by the owner or the operator, updates reach charging points in the field without depending on a visit from an installer, and the support period and the disclosure contact are public, as the Cyber Resilience Act will require.

## Remediation

* Use OCPP 2.0.1 or OCPP 2.1 with security profile 3, or the security extensions for OCPP 1.6, with a certificate unique to each charging point.
* Enable secure boot, signed firmware updates with rollback protection and a hardware protected key store.
* Disable debug ports, default credentials and unused services before deployment, and restrict the SIM card to a private cellular network.
* Keep electrical safety protections in hardware and limit software settings to the rating of the installation.
* Separate payment terminals and energy management interfaces from the main controller and from public networks.
* Use a recognized set of requirements, such as the IEC 62443 based requirements of ElaadNL and ENCS and the EN 18031 standards, in procurement and acceptance tests.
* Treat everything received over the charging cable as untrusted input, fuzz the charge controller and separate it from the main controller.
* Apply remote stop and deauthorization commands atomically and test the session state machine for race conditions.
* Sign meter readings used for billing and let customers verify them.
* Publish security advisories, firmware versions and the support period, and deliver updates remotely.

## Tools

* [EVerest](https://github.com/EVerest/EVerest), an open source charging stack that can simulate a vehicle to start sessions on the charging point.
* [SteVe](https://github.com/steve-community/steve), an open source OCPP 1.6 server for laboratory tests.
* [CitrineOS](https://github.com/citrineos/citrineos-core), an open source charging station management system for OCPP 2.0.1.
* [testssl.sh](https://github.com/testssl/testssl.sh), which checks the TLS configuration of a service.
* [mitmproxy](https://www.mitmproxy.org/), an open source intercepting proxy for HTTP and WebSocket traffic, useful to check certificate validation.
* [Nmap](https://nmap.org/), for host discovery and service enumeration.
* [OpenOCD](https://openocd.org/), for on chip debugging of the controller boards in the laboratory.

## References

* ["Open Charge Point Protocol". Open Charge Alliance](https://openchargealliance.org/protocols/open-charge-point-protocol/)
* ["OCPP 1.6 Security Whitepaper, 4th edition". Open Charge Alliance. 2025](https://openchargealliance.org/ocpp-info-whitepapers/ocpp-1-6-security-whitepaper-4th-edition/)
* ["EV-211 Security requirements from IEC 62443 for EV charging infrastructure". ElaadNL and ENCS. 2025](https://elaad.nl/wp-content/uploads/downloads/EV-211-IEC-62443-requirements-for-EV-CI-2025v1.1.pdf)
* ["EV-401-2019 Security test plan for EV charging stations". ElaadNL and ENCS. 2019](https://elaad.nl/wp-content/uploads/2022/05/security-test-plan-for-ev-charging-stations.pdf)
* ["Pwn2Own Automotive 2025. Day Three and Final Results". Zero Day Initiative. 2025](https://www.zerodayinitiative.com/blog/2025/1/23/pwn2own-automotive-2025-day-three-and-final-results)
* ["Pwn2Own Automotive 2025. Day Two Results". Zero Day Initiative. 2025](https://www.zerodayinitiative.com/blog/2025/1/22/pwn2own-automotive-2025-day-two-results)
* ["Pwn2Own Automotive 2026. Day One Results". Zero Day Initiative. 2026](https://www.zerodayinitiative.com/blog/2026/1/21/pwn2own-automotive-2026-day-one-results)
* ["ICSA-24-130-02. alpitronic Hypercharger EV Charger". CISA. 2024](https://www.cisa.gov/news-events/ics-advisories/icsa-24-130-02)
* ["ICSA-25-135-08. Siemens VersiCharge AC Series EV Chargers". CISA. 2025](https://www.cisa.gov/news-events/ics-advisories/icsa-25-135-08)
* ["DIVD-2024-00035. 17 vulnerabilities in Iocharger devices". DIVD CSIRT. 2025](https://csirt.divd.nl/cases/DIVD-2024-00035/)
* ["Race to Charge. Concurrency Bugs and State Integrity Violations in EV Charging Infrastructure". Jaeyeong Lee and Seonhyeong Lee. USENIX VehicleSec. 2026](https://www.usenix.org/conference/vehiclesec26/presentation/lee)
* ["Open Charge Metering Format (OCMF)". S.A.F.E. e.V.](https://github.com/SAFE-eV/OCMF-Open-Charge-Metering-Format)
* ["Charging infrastructure for electric cars. Expansion instead of security". Mathias Dalheimer. 34C3. 2017](https://www.youtube.com/watch?v=szYeqOIQ9Bw)
* ["The Electric Vehicles (Smart Charge Points) Regulations 2021". UK Government. 2021](https://www.legislation.gov.uk/uksi/2021/1467/contents/made)
* "IEC 62443-4-2:2019 Security for industrial automation and control systems. Part 4-2, Technical security requirements for IACS components". IEC.
