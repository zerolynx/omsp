# [OMSP-OPCLOSE-03] Bluetooth

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing |
| Attack vector | Short range |
| Vehicle state | Stationary |
| Typical impact | Financial, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

With the spread of Bluetooth Low Energy (BLE), many opening systems have moved from proprietary radio protocols to authentication over BLE, using the user's phone as a key ("phone as a key") or dedicated BLE key fobs. The vehicle has a BLE module, often with several antennas around the body, and the phone runs the manufacturer's application or a wallet that holds the key. Phone keys are common in car sharing ([OMSP-SHARE-01](../Car_Sharing_Systems/OMSP-SHARE-01.md)) and are standardized by the Car Connectivity Consortium Digital Key ([OMSP-OPCLOSE-06](./OMSP-OPCLOSE-06.md)), but many manufacturers still use their own protocols.

BLE pairing and bonding protect the radio link, but they do not prove that the phone belongs to someone allowed to drive the vehicle. Well designed systems therefore add their own authentication on top of BLE. The vehicle keeps a list of authorized public keys, sends a random challenge, and the phone answers with a signature made with a private key stored in its secure element or hardware backed keystore. New phone keys are added from an existing key, a key card or the manufacturer back end, and keys can be shared with other users and revoked.

To decide whether the phone is outside next to a door or inside the cabin, most systems compare the received signal strength (RSSI) measured by several antennas. Signal strength is not a secure measure of distance, because a relay can forward the BLE link layer traffic from a phone that is far away while adding only a few milliseconds of delay. Secure distance needs ultra wideband ranging ([OMSP-OPCLOSE-06](./OMSP-OPCLOSE-06.md)) or Bluetooth Channel Sounding, introduced in Bluetooth 6.0 in 2024, which measures distance with phase and round trip time and includes protections against manipulation.

The figure shows a typical phone key exchange.

```mermaid
sequenceDiagram
    participant B as Manufacturer back end
    participant P as Phone app with the key
    participant V as Vehicle BLE module
    B->>P: Key provisioned and bound to the phone
    B->>V: Public key added to the list of authorized keys
    P->>V: BLE connection
    V->>P: Random challenge
    P-->>V: Response signed with the private key of the phone
    V->>V: Verify the signature and the key validity
    V->>V: Estimate the position of the phone from several antennas
    V->>V: Unlock if the phone is in the unlock zone
```

## Threats

* Opening and starting the vehicle with a relay that forwards the BLE traffic of a phone that is far away.
* Replay or forgery of commands when the protocol does not use fresh challenges or strong application level cryptography.
* Enrollment of an attacker's phone as an additional key.
* Installation of modified firmware in a key fob or in the BLE module of the vehicle.
* Use of a phone key copied to another device.
* Use of a shared or revoked key after its validity has ended.
* Tracking of the vehicle or its owner through fixed BLE identifiers, or reading vehicle data through BLE services that do not require authentication.

## Case Studies

* **Link layer relay of a phone key (2022).** NCC Group relayed the Bluetooth Low Energy link layer between a Tesla Model 3 and the owner's phone, which was about 25 metres away on the top floor of a house, adding as little as 8 milliseconds of latency, and unlocked the vehicle. Link layer encryption and latency checks did not reveal the relay, and the manufacturer answered that relay attacks are a known limitation of passive entry. Test cases [OMSP-OPCLOSE-03.3](#omsp-opclose-033-relay) and [OMSP-OPCLOSE-03.9](#omsp-opclose-039-user-controls-against-relays) target this weakness.
* **Firmware update and pairing of a BLE key fob (2021).** KU Leuven researchers found that the Tesla Model X key fob accepted firmware updates over BLE without verifying their signature, and that weaknesses in the pairing protocol of the body control module allowed a modified key fob to be paired through the diagnostic connector, so that the vehicle could be opened and driven away. The manufacturer mitigated both issues with an over the air update. Test cases [OMSP-OPCLOSE-03.5](#omsp-opclose-035-key-enrollment) and [OMSP-OPCLOSE-03.7](#omsp-opclose-037-key-device-firmware) detect these issues.
* **Phone key protocol weaknesses (2023).** A paper presented at NDSS reconstructed the pairing and authentication protocols of the Tesla Model 3 and found that the vehicle did not verify key certificates and that the phone key protocol allowed a Bluetooth man in the middle, so that the vehicle could be unlocked and driven without the owner's knowledge. Test cases [OMSP-OPCLOSE-03.1](#omsp-opclose-031-protocol-analysis) and [OMSP-OPCLOSE-03.3](#omsp-opclose-033-relay) apply.

## Test Objectives

* Determine whether the opening protocol is encrypted and authenticated at the application level.
* Determine whether captured messages can be replayed.
* Determine whether proximity can be faked with a relay.
* Determine how keys are enrolled, shared and revoked.
* Determine what the vehicle exposes over BLE before authentication.
* Determine whether keys are bound to the device and key firmware is protected, and which controls the user has against relays.

## Before You Start

* **Access.** The vehicle, two or more test phones and test user accounts, and permission to analyze the mobile application.
* **Information.** Description of the key protocol, the key lifecycle (enrollment, sharing, revocation) and the positions of the BLE antennas in the vehicle.
* **Equipment.** A BLE sniffer, a rooted or jailbroken test phone for application analysis, and for the relay check a relay test setup approved by the client.
* **Safety.** Run relay checks only on vehicles and phones in scope, in a controlled environment, and keep a working key available in case a test locks the vehicle.

## How to Test

### OMSP-OPCLOSE-03.1 Protocol analysis

**Level.** L2

Capture the BLE traffic between the phone or key fob and the vehicle, and analyze the mobile application to understand the protocol, the keys it uses and where they are stored.

**Evidence.** Description of the protocol messages, the cryptographic algorithms and the storage location of the keys in the phone.

**Example.** A protocol table with one row per message, giving its direction, purpose, fields, cryptographic protection and freshness value, and a note on where each key is stored. Unlock commands protected only by BLE pairing, or signed with a key kept in the private files of the application, are a fail.

**Expected result.** Commands are protected with application level cryptography and keys that are unique per vehicle and per user, independently of BLE pairing, and private keys are stored in the secure element or in a hardware backed keystore.

### OMSP-OPCLOSE-03.2 Replay

**Level.** L2

Check whether captured commands are accepted again by the vehicle, immediately and after a new legitimate exchange.

**Evidence.** Captured messages, retransmission attempts and the reaction of the vehicle.

**Expected result.** Commands include a challenge from the vehicle or a counter, and replayed commands are rejected.

### OMSP-OPCLOSE-03.3 Relay

**Level.** L3

With the phone outside its intended range, check in a controlled environment whether a BLE relay test setup approved by the client allows the vehicle to be opened and started.

**Evidence.** Distance between the phone and the vehicle, configuration of the test setup, and result of the opening and start attempts.

**Example.** A table with the columns phone position, distance to the vehicle, added latency measured, unlock result and start result. Opening the vehicle with the phone 25 metres away and behind walls, as in the research published by NCC Group in 2022, is a fail for a system that relies on signal strength.

**Expected result.** Proximity is not decided only by signal strength. Distance bounding (ultra wideband or Bluetooth Channel Sounding) or an explicit user action in the application is required for passive entry and start.

### OMSP-OPCLOSE-03.4 Key sharing and revocation

**Level.** L2

Share a key with another test user, revoke it, and check whether the revoked user can still open the vehicle, including when the vehicle or the phone is offline. Check also that the restrictions of a shared key (time window, functions) are enforced.

**Evidence.** Timeline of sharing, revocation and the attempts made with the revoked key.

**Example.** A timeline in which a key shared for two hours is revoked in the application, the vehicle stays offline in an underground car park, and the revoked key still opens it 30 minutes later is a finding, unless the shared key had a short offline validity that is documented and accepted by the client.

**Expected result.** Revocation is effective on the vehicle as soon as it is online, shared keys have a limited validity, and restrictions are enforced by the vehicle.

### OMSP-OPCLOSE-03.5 Key enrollment

**Level.** L2

Check the process to add a new phone or BLE key to the vehicle. Check which credentials are needed, whether an authorization window opened by another key (for example, after unlocking with a key card) also allows a new key to be enrolled, and whether the owner is informed.

**Evidence.** Steps required to enroll a test key, the duration of any authorization window and the notifications received.

**Expected result.** Enrolling a key requires an authenticated owner key and an explicit confirmation inside the vehicle, cannot be done from outside during an authorization window opened for driving, and is notified to the owner and shown in the list of keys.

### OMSP-OPCLOSE-03.6 Exposure before authentication

**Level.** L2

Scan the advertising data and the GATT services of the vehicle and of the phone key before authentication. Check whether they expose fixed identifiers, the vehicle identification number or vehicle state, and whether any characteristic can be read or written without authentication.

**Evidence.** Advertising packets captured over time and the list of services and characteristics with their access rights.

**Example.** Advertising packets that carry a fixed address, or a name derived from the vehicle identification number, in captures taken on different days are a finding. A pass shows resolvable private addresses that change periodically and no readable characteristic with vehicle data before authentication.

**Expected result.** Advertising data does not allow the vehicle or the owner to be tracked over time, and no characteristic that reveals vehicle data or accepts commands is available before authentication.

### OMSP-OPCLOSE-03.7 Key device firmware

**Level.** L3

For dedicated BLE key fobs and for the BLE module of the vehicle, check whether firmware updates are signed and verified before installation, whether a key fob accepts an update over the air without an authenticated session, whether older versions are refused and whether debug interfaces are locked.

**Evidence.** Description of the update mechanism, the result of presenting an unsigned image and an older signed image on a bench, and the state of the debug interfaces.

**Example.** A key fob that installs an image with an invalid signature, or that accepts the previous firmware version after an update, is a fail even if the tester cannot yet show an impact on the vehicle.

**Expected result.** Only firmware signed by the manufacturer is installed, older versions are refused, updates over the air need an authenticated session with the vehicle or the back end, and debug interfaces are disabled in production.

### OMSP-OPCLOSE-03.8 Key binding to the device

**Level.** L2

Check whether the key material and the session data of the phone key can be copied to another phone, restored from a backup, or used from an emulator or a rooted device, and whether the vehicle accepts the copied key.

**Evidence.** Storage location of the key, the result of restoring a backup of the test phone on a second test phone, and the reaction of the vehicle.

**Example.** A phone key that opens the vehicle from a second test phone after the application data has been restored from a backup is a fail. A pass shows the key as missing on the second phone and asks for a new enrollment.

**Expected result.** Private keys are generated and kept in the secure element or a hardware backed keystore, cannot be exported or restored on another device, and a new device always needs a new enrollment.

### OMSP-OPCLOSE-03.9 User controls against relays

**Level.** L1

Check whether the user can disable passive entry for the phone key, whether passive entry is suspended when the phone has not moved for some time, and whether the vehicle offers a second factor to drive (for example a PIN) that applies to every key type and cannot be skipped by a command sent from a key.

**Evidence.** Settings available in the vehicle and the application, and the behavior of passive entry and start with each setting.

**Example.** A pass offers a setting that disables passive entry and a PIN that is requested before driving after any unlock, whether with a phone, a card or a key fob. A PIN that is not requested when the drive command comes from an enrolled phone key is a fail.

**Expected result.** The user can disable passive entry, the application suspends it when the phone is stationary, and an optional second factor to drive applies to every key and cannot be bypassed.

## Remediation

* Use application level cryptography with challenge response and keys stored in hardware.
* Use distance bounding (ultra wideband or Bluetooth Channel Sounding) to prevent relays, or require an explicit user action.
* Require an authenticated owner key and a confirmation inside the vehicle to enroll new keys, and notify the owner.
* Limit the validity of shared keys and propagate revocations quickly.
* Use rotating identifiers and require authentication for every service that exposes data or accepts commands.
* Sign and verify the firmware of key fobs and BLE modules, and refuse older versions.
* Keep phone keys in hardware so that they cannot be copied to another device.
* Offer a second factor to drive that applies to every key, and suspend passive entry when the phone is stationary.

## Tools

* [Sniffle](https://github.com/nccgroup/Sniffle), an open source sniffer for Bluetooth 5 and 4.x Low Energy.
* [Wireshark](https://www.wireshark.org/), to analyze BLE captures.
* [Frida](https://frida.re/), to analyze the mobile application.

## References

* ["Car Connectivity Consortium Digital Key". Car Connectivity Consortium](https://carconnectivity.org/digital-key/)
* ["Technical Advisory. Tesla BLE Phone-as-a-Key Passive Entry Vulnerable to Relay Attacks". Sultan Qasim Khan. NCC Group. 2022](https://www.nccgroup.com/research/technical-advisory-tesla-ble-phone-as-a-key-passive-entry-vulnerable-to-relay-attacks/)
* ["Tesla Authorization Timer Attack". Martin Herfurt. 2022](https://trifinite.org/stuff/tempa_authorization_timer_attack/)
* ["My other car is your car: compromising the Tesla Model X keyless entry system". Lennert Wouters, Benedikt Gierlichs and Bart Preneel. IACR TCHES. 2021](https://doi.org/10.46586/tches.v2021.i4.149-172)
* ["Access Your Tesla without Your Awareness: Compromising Keyless Entry System of Model 3". Xinyi Xie, Kun Jiang, Rui Dai, Jun Lu, Lihui Wang, Qing Li and Jun Yu. NDSS. 2023](https://www.ndss-symposium.org/ndss-paper/access-your-tesla-without-your-awareness-compromising-keyless-entry-system-of-model-3/)
* ["Guide to Bluetooth Security". NIST SP 800-121 Rev. 2. 2022](https://csrc.nist.gov/pubs/sp/800/121/r2/upd1/final)
* ["Bluetooth Channel Sounding technical overview". Bluetooth SIG](https://www.bluetooth.com/channel-sounding-tech-overview/)
