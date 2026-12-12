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
* Use of a shared or revoked key after its validity has ended.
* Tracking of the vehicle or its owner through fixed BLE identifiers, or reading vehicle data through BLE services that do not require authentication.

## Test Objectives

* Determine whether the opening protocol is encrypted and authenticated at the application level.
* Determine whether captured messages can be replayed.
* Determine whether proximity can be faked with a relay.
* Determine how keys are enrolled, shared and revoked.
* Determine what the vehicle exposes over BLE before authentication.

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

**Expected result.** Proximity is not decided only by signal strength. Distance bounding (ultra wideband or Bluetooth Channel Sounding) or an explicit user action in the application is required for passive entry and start.

### OMSP-OPCLOSE-03.4 Key sharing and revocation

**Level.** L2

Share a key with another test user, revoke it, and check whether the revoked user can still open the vehicle, including when the vehicle or the phone is offline. Check also that the restrictions of a shared key (time window, functions) are enforced.

**Evidence.** Timeline of sharing, revocation and the attempts made with the revoked key.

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

**Expected result.** Advertising data does not allow the vehicle or the owner to be tracked over time, and no characteristic that reveals vehicle data or accepts commands is available before authentication.

## Remediation

* Use application level cryptography with challenge response and keys stored in hardware.
* Use distance bounding (ultra wideband or Bluetooth Channel Sounding) to prevent relays, or require an explicit user action.
* Require an authenticated owner key and a confirmation inside the vehicle to enroll new keys, and notify the owner.
* Limit the validity of shared keys and propagate revocations quickly.
* Use rotating identifiers and require authentication for every service that exposes data or accepts commands.

## Tools

* [Sniffle](https://github.com/nccgroup/Sniffle), an open source sniffer for Bluetooth 5 and 4.x Low Energy.
* [Wireshark](https://www.wireshark.org/), to analyze BLE captures.
* [Frida](https://frida.re/), to analyze the mobile application.

## References

* ["Car Connectivity Consortium Digital Key". Car Connectivity Consortium](https://carconnectivity.org/digital-key/)
* ["Technical Advisory. Tesla BLE Phone-as-a-Key Passive Entry Vulnerable to Relay Attacks". Sultan Qasim Khan. NCC Group. 2022](https://www.nccgroup.com/research/technical-advisory-tesla-ble-phone-as-a-key-passive-entry-vulnerable-to-relay-attacks/)
* ["Tesla Authorization Timer Attack". Martin Herfurt. 2022](https://trifinite.org/stuff/tempa_authorization_timer_attack/)
* ["Guide to Bluetooth Security". NIST SP 800-121 Rev. 2. 2022](https://csrc.nist.gov/pubs/sp/800/121/r2/upd1/final)
* ["Bluetooth Channel Sounding technical overview". Bluetooth SIG](https://www.bluetooth.com/channel-sounding-tech-overview/)
