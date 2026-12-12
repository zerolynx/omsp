# [OMSP-INTNET-04] Bluetooth

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Short range |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Operational, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

Bluetooth is used inside vehicles in two different ways. On one side, the infotainment head unit pairs with the phones of the driver and passengers using Bluetooth Classic (BR/EDR) profiles such as Hands Free (HFP), audio streaming (A2DP and AVRCP), phone book access (PBAP) and message access (MAP), and uses Bluetooth for the first exchange of wireless Apple CarPlay and Android Auto and Bluetooth Low Energy (LE) for some companion apps. On the other side, some sensors and actuators cannot be wired because of their location or because they move, and use Bluetooth LE to report to their controller, for example tire pressure sensors in some recent models, accessories, trailers and maintenance tools in trains. Bluetooth used for opening and closing the vehicle and for digital keys is covered in [OMSP-OPCLOSE-03](../Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) and [OMSP-OPCLOSE-06](../Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md).

Pairing creates the keys that protect the link. Secure Simple Pairing for BR/EDR and LE Secure Connections use elliptic curve Diffie Hellman key exchange, and their association models decide whether a man in the middle is prevented. Numeric Comparison and Passkey Entry authenticate the exchange, while Just Works does not. Legacy pairing methods, based on a PIN in BR/EDR or on LE Legacy Pairing, can be broken by an eavesdropper. Published attacks have shown further weaknesses in the protocol itself, such as KNOB (2019), which forced a very short encryption key, and BIAS (2020), which impersonated a previously paired device. The specification now requires a minimum key size, and vehicles should accept only Secure Connections.

The Bluetooth stack of the head unit parses complex protocols (L2CAP, SDP, RFCOMM, AVDTP, OBEX) before and during pairing, and it is reachable by anyone near the vehicle. In 2025 researchers disclosed PerfektBlue, a set of vulnerabilities in a Bluetooth stack used in head units of several manufacturers, which allowed remote code execution with at most one click from the user and gave access to location, microphone and phone book, with a possible path to other units. Isolating the stack and keeping it updated limits the impact of such flaws.

The figure shows a secure pairing between a phone and the head unit.

```mermaid
sequenceDiagram
    participant D as Driver
    participant H as Head unit
    participant P as Phone
    D->>H: Start pairing from the screen
    H->>H: Become discoverable for a limited time
    P->>H: Pairing request with Secure Connections
    H->>P: Public key exchange with elliptic curve Diffie Hellman
    H->>D: Show a six digit code
    P->>D: Show the same six digit code
    D->>H: Confirm that both codes match
    D->>P: Confirm that both codes match
    H-->>P: Link key stored and encrypted link established
    P->>H: Contacts and messages synchronized only after the user allows it
```

## Threats

* Code execution on the head unit through vulnerabilities in the Bluetooth stack, with or without pairing, followed by lateral movement to the vehicle networks.
* Pairing of an attacker's device without the driver noticing, which gives access to calls, contacts, messages and audio.
* Man in the middle or impersonation of a paired phone through weak pairing methods or downgrade attacks.
* Theft of personal data stored on the head unit, such as contacts and messages of previous users of rental and car sharing vehicles.
* Spoofing or jamming of wireless sensors, which leads to false information or the loss of a function.

## Test Objectives

* Determine whether the vehicle is discoverable or connectable without user action, and for how long.
* Determine whether pairing requires user confirmation and uses Secure Connections with protection against man in the middle attacks.
* Determine which profiles and services are exposed before and after pairing.
* Determine whether the Bluetooth stack is up to date, robust and isolated from vehicle functions.
* Determine whether wireless sensors authenticate their data and whether the loss of their signal is handled safely.

## Before You Start

* **Access.** The vehicle or the head unit on a bench, the ability to operate its screen, and several test phones.
* **Information.** Bluetooth stack, chipset and firmware versions, the list of supported profiles, the architecture showing where the stack runs, and the list of Bluetooth LE sensors.
* **Equipment.** A Linux host with BlueZ and an adapter that supports Classic and LE, a Bluetooth LE sniffer, an Ubertooth for Classic traffic, and a shielded enclosure for active radio tests.
* **Safety.** Robustness tests can crash the head unit and affect hands free calls or the driver displays, so run them on a bench or a stationary vehicle. Never jam radio signals, and handle personal data found on the head unit as described in the [methodology](../Methodology.md).

## How to Test

### OMSP-INTNET-04.1 Discoverability and pairing

**Level.** L1

Check when the vehicle is discoverable and connectable, for how long, which pairing method it uses (Secure Simple Pairing, LE Secure Connections, legacy PIN, LE Legacy Pairing), which association model it uses, and whether a new pairing requires confirmation on the screen.

**Evidence.** Discoverability observed over time, the pairing features exchanged (captured with a sniffer or the host logs) and screenshots of the pairing dialog.

**Expected result.** The vehicle is only discoverable while the user is pairing a device, uses Secure Connections only, and requires numeric comparison or explicit confirmation on the screen.

### OMSP-INTNET-04.2 Profiles and services

**Level.** L1

Enumerate the Bluetooth Classic profiles (SDP records) and the Bluetooth LE services and characteristics (GATT) offered by the vehicle, and check which of them can be used without pairing or without encryption.

**Evidence.** List of profiles, services and characteristics with their security requirements.

**Expected result.** Only the required profiles are offered, and none of them gives access to data or functions without pairing and encryption.

### OMSP-INTNET-04.3 Stack version and robustness

**Level.** L2

Identify the Bluetooth stack, the chipset firmware and their versions and compare them with known vulnerabilities. On a bench, send malformed packets to the exposed protocols and check the stability of the unit.

**Evidence.** Versions identified, the list of applicable vulnerabilities, and the behavior of the unit during the robustness tests.

**Expected result.** The stack and the chipset firmware are up to date, and malformed packets do not crash the unit or affect other functions.

### OMSP-INTNET-04.4 Wireless sensors

**Level.** L3

For sensors that use Bluetooth LE, check whether their data is encrypted and authenticated, whether the pairing between sensor and controller is done in a protected way (for example at the factory or in the workshop), and whether the controller accepts data from an impersonated sensor. In a shielded enclosure, check the behavior of the controller when the sensor's signal is lost.

**Evidence.** Captures of the sensor traffic, the result of the impersonation test and the reaction of the controller to the loss of the signal.

**Expected result.** Sensor data is encrypted and authenticated, impersonated sensors are rejected, and the loss of the signal leads to a defined safe state and a warning.

### OMSP-INTNET-04.5 Personal data after unpairing

**Level.** L1

Pair a test phone, synchronize contacts, call history and messages, then unpair it and check whether the data remains on the head unit. Check also whether the factory reset or the profile deletion offered to the owner removes it, which matters for rental and car sharing vehicles.

**Evidence.** Screenshots of the data available before and after unpairing and after the reset.

**Expected result.** Synchronized data is deleted when a device is unpaired or a profile is removed, and a reset removes every paired device and its data. See [OMSP-INFO-06](../Infotainment/OMSP-INFO-06.md).

### OMSP-INTNET-04.6 Isolation of the Bluetooth stack

**Level.** L3

Review with the client, and verify on a unit with debug access, how the Bluetooth stack is isolated. Check the account and privileges of its process, the sandboxing or mandatory access control that applies to it, whether it runs in a separate partition or virtual machine, and whether it can send messages to the vehicle networks.

**Evidence.** Process list with privileges, the access control policy that applies to the stack, and the interfaces it can reach.

**Expected result.** The stack runs with minimal privileges inside a sandbox or a separate partition, and a compromise of the stack does not give direct access to vehicle networks or to other users' data.

## Remediation

* Make the vehicle discoverable only on demand and for a limited time, enable Secure Connections only mode, require numeric comparison or confirmation, and enforce the maximum encryption key size.
* Offer only the profiles that are needed and require authentication and encryption for every profile that accesses data or functions.
* Keep the Bluetooth stack and chipset firmware updated over the air, and track vulnerabilities in third party stacks through the software bill of materials.
* Run the stack with minimal privileges in a sandbox or a separate partition, without direct access to vehicle networks.
* Delete synchronized personal data when a device is unpaired, and offer a complete reset for rental and car sharing vehicles.
* Encrypt and authenticate the data of wireless sensors and define a safe reaction to the loss of their signal.

## Tools

* [Ubertooth One](https://github.com/greatscottgadgets/ubertooth), an open platform for Bluetooth experimentation.
* [Sniffle](https://github.com/nccgroup/Sniffle), an open source sniffer for Bluetooth LE 4 and 5.
* [BlueZ](https://github.com/bluez/bluez), the Linux Bluetooth stack, whose tools (bluetoothctl, btmon) enumerate and log Classic and LE devices.
* [Bettercap](https://www.bettercap.org/), which includes Bluetooth LE reconnaissance modules.
* [Wireshark](https://www.wireshark.org/), which decodes Bluetooth captures and host logs.

## References

* ["Bluetooth Core Specification". Bluetooth SIG](https://www.bluetooth.com/specifications/specs/)
* ["Guide to Bluetooth Security". NIST SP 800-121 Rev. 2, updated in 2022. NIST. 2017](https://csrc.nist.gov/pubs/sp/800/121/r2/upd1/final)
* ["The KNOB is Broken: Exploiting Low Entropy in the Encryption Key Negotiation Of Bluetooth BR/EDR". Daniele Antonioli, Nils Ole Tippenhauer and Kasper Rasmussen. USENIX Security Symposium. 2019](https://www.usenix.org/conference/usenixsecurity19/presentation/antonioli)
* ["BIAS. Bluetooth Impersonation AttackS". Daniele Antonioli, Nils Ole Tippenhauer and Kasper Rasmussen. IEEE Symposium on Security and Privacy. 2020](https://francozappa.github.io/about-bias/)
* ["BrakTooth". ASSET Research Group. 2021](https://asset-group.github.io/disclosures/braktooth/)
* ["PerfektBlue. 1-Click RCE in Bluetooth". PCA Cyber Security. 2025](https://perfektblue.pcacybersecurity.com/)
