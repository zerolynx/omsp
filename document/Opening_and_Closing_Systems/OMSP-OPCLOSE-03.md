# [OMSP-OPCLOSE-03] Bluetooth

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing | Short range | Stationary |

## Summary

With the spread of Bluetooth Low Energy, many opening systems have moved from proprietary low frequency protocols to authentication over BLE, using the user's phone as a key ("phone as a key") or dedicated BLE key fobs. Phone keys are also common in car sharing ([OMSP-SHARE-01](../Car_Sharing_Systems/OMSP-SHARE-01.md)) and are being standardized by the Car Connectivity Consortium Digital Key ([OMSP-OPCLOSE-06](./OMSP-OPCLOSE-06.md)).

Many implementations decide that the phone is close based on the received signal strength, which can be extended with relays.

## Test Objectives

* Determine whether the opening protocol is encrypted and authenticated at the application level.
* Determine whether captured messages can be replayed.
* Determine whether proximity can be faked with a relay.
* Determine how keys are shared and revoked.

## How to Test

### OMSP-OPCLOSE-03.1 Protocol analysis

Capture the BLE traffic between the phone or key fob and the vehicle, and analyze the mobile application to understand the protocol.

**Expected result.** Commands are protected with application level cryptography and keys that are unique per vehicle and per user, independently of BLE pairing.

### OMSP-OPCLOSE-03.2 Replay

Send captured commands again.

**Expected result.** Commands include a challenge from the vehicle or a counter, and replayed commands are rejected.

### OMSP-OPCLOSE-03.3 Relay

With the phone outside its intended range, check whether a BLE relay test rig in a controlled environment allows the vehicle to be opened and started.

**Expected result.** Proximity is not decided only by signal strength. Distance bounding (UWB) or an explicit user action is required.

### OMSP-OPCLOSE-03.4 Key sharing and revocation

Share a key with another test user, revoke it, and check whether the revoked user can still open the vehicle, including when the vehicle is offline.

**Expected result.** Revocation is effective on the vehicle as soon as it is online, and shared keys have a limited validity.

## Remediation

* Use application level cryptography with challenge response.
* Use distance bounding to prevent relays.
* Limit the validity of shared keys and propagate revocations quickly.

## Tools

* [nRF Sniffer for Bluetooth LE](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE), to capture BLE traffic with Wireshark.
* [Frida](https://frida.re/), to analyze the mobile application.

## References

* ["Car Connectivity Consortium Digital Key". Car Connectivity Consortium](https://carconnectivity.org/digital-key/)
