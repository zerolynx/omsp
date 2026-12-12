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

## Test Objectives

* Determine whether the charging point is protected against physical tampering.
* Determine whether its local and remote management interfaces require authentication.
* Determine whether communication with the back end is encrypted and authenticated.
* Determine whether firmware, configuration and credentials are protected.
* Determine whether electrical safety, payment and energy management functions are protected from the rest of the system.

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

**Expected result.** Opening the enclosure is detected and reported to the back end, debug interfaces are disabled or locked in production, and the SIM card only works on the operator's private network and with the device it was issued for.

### OMSP-CHARGE-02.2 Local management interfaces

**Level.** L2

Review the installer and maintenance interfaces (web page, Bluetooth or Wi-Fi commissioning, USB, serial console) for default or shared credentials, missing authentication, hidden service accounts and functions that change electrical parameters or the address of the back end.

**Evidence.** List of local interfaces with the authentication they require and the functions available from each one.

**Expected result.** Each charging point has unique credentials, local interfaces are disabled when not in use or require physical presence, and changing electrical limits or the back end address requires authenticated and logged access.

### OMSP-CHARGE-02.3 Communication with the back end

**Level.** L2

Identify the OCPP version and the security profile in use and check whether traffic can be read or modified. OCPP 2.0.1 and the security whitepaper for OCPP 1.6 define three security profiles, basic authentication without TLS, TLS with basic authentication, and TLS with client certificates. Check the TLS version and cipher suites, the validation of the back end certificate, how the password or the client certificate is provisioned and renewed, and whether the charging point accepts a lower security profile than the one configured.

**Evidence.** TLS configuration observed, the reaction of the charging point to a back end that presents an untrusted certificate, and the security related configuration variables.

**Expected result.** Security profile 3 (mutual TLS with a certificate unique to each charging point) or, at least, profile 2 with a unique strong password, always with TLS 1.2 or later. The charging point validates the back end certificate, never moves to a lower security profile, and only accepts commands that change charging or configuration from the authenticated back end.

### OMSP-CHARGE-02.4 Internet exposure

**Level.** L1

Check whether management services of the charging point (web interfaces, SSH, Telnet, Modbus, OCPP endpoints in server mode) are reachable from the Internet, from the cellular network or from the local network the charging point is connected to.

**Evidence.** Scan results from each network position in scope.

**Expected result.** No management service is exposed. The charging point only opens outbound connections to its back end, through a private cellular network or a firewall.

### OMSP-CHARGE-02.5 Firmware and updates

**Level.** L3

Check whether firmware updates are signed and verified before installation, whether the bootloader enforces secure boot, whether older vulnerable versions can be installed again, and whether firmware, credentials and keys can be extracted or modified through physical access to the boards.

**Evidence.** Result of installing a modified image and an older image, the configuration of the boot chain, and what could be read from flash memory and debug ports.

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

**Expected result.** Energy management interfaces are only reachable from the local management network, require authentication where the protocol supports it, and cannot raise the current above the configured rating of the installation.

## Remediation

* Use OCPP 2.0.1 or OCPP 2.1 with security profile 3, or the security extensions for OCPP 1.6, with a certificate unique to each charging point.
* Enable secure boot, signed firmware updates with rollback protection and a hardware protected key store.
* Disable debug ports, default credentials and unused services before deployment, and restrict the SIM card to a private cellular network.
* Keep electrical safety protections in hardware and limit software settings to the rating of the installation.
* Separate payment terminals and energy management interfaces from the main controller and from public networks.
* Use a recognized set of requirements, such as the IEC 62443 based requirements of ElaadNL and ENCS and the EN 18031 standards, in procurement and acceptance tests.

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
* ["Charging infrastructure for electric cars. Expansion instead of security". Mathias Dalheimer. 34C3. 2017](https://www.youtube.com/watch?v=szYeqOIQ9Bw)
* ["The Electric Vehicles (Smart Charge Points) Regulations 2021". UK Government. 2021](https://www.legislation.gov.uk/uksi/2021/1467/contents/made)
* "IEC 62443-4-2:2019 Security for industrial automation and control systems. Part 4-2, Technical security requirements for IACS components". IEC.
