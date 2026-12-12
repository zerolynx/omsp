# [OMSP-OPCLOSE-06] Digital keys and ultra wideband

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing |
| Attack vector | Short range |
| Vehicle state | Stationary |
| Typical impact | Financial, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

Digital keys turn the phone or a smartwatch into the key of the vehicle. The Car Connectivity Consortium (CCC) Digital Key specification defines how keys are created, stored in the secure element of the device, used, shared and revoked, and it is the basis of the car keys in the main phone wallets and of many manufacturer implementations. Release 2 relied on NFC, so the user had to tap the phone on the door. Release 3, published in 2021, combines Bluetooth Low Energy, used to discover the phone and set up the session, with ultra wideband (UWB, based on IEEE 802.15.4z), which measures the distance between the phone and the vehicle so that the doors open and the vehicle starts with the phone in a pocket. Later versions of the specification focus on interoperability and keep the same NFC, BLE and UWB building blocks. Several manufacturers also use UWB in their key fobs.

The owner first pairs the phone with the vehicle. The owner proves possession of the vehicle and enters a pairing password obtained from the manufacturer account, the secure element generates a key pair, and the vehicle stores the public key after verifying its certificate chain. In each later use, the vehicle and the phone run an authenticated transaction, either a standard transaction with ephemeral keys and a signature from the secure element or a faster one based on a secret agreed in a previous transaction. The transaction also derives the keys for the UWB ranging session. The owner can share keys with restrictions (time window, access only, driving profile) through the device maker's server, and keys can be terminated from the phone, from the vehicle or through the manufacturer.

UWB measures distance by time of flight. Several anchors in the vehicle exchange short pulses with the phone and compute how long the signal takes to travel, and a relay can only add delay, so it cannot make the phone look closer than it is. The ranging frames carry a scrambled timestamp sequence (STS), generated with AES from the session key, so that an attacker cannot predict the pulses. The security of these systems depends on the correct implementation of the ranging protocol (research has shown practical distance reduction attacks against some implementations), on the protection of keys in the secure element, on the absence of insecure fallbacks, and on the processes to pair, share and revoke keys.

The figure shows a simplified passive entry with a digital key.

```mermaid
sequenceDiagram
    participant P as Phone with secure element
    participant V as Vehicle BLE and UWB anchors
    P->>V: BLE advertising and connection
    V->>P: Authentication request with an ephemeral key
    P-->>V: Response signed by the digital key in the secure element
    V->>V: Verify the key and derive session and ranging keys
    V->>P: Start a UWB ranging session with STS
    P-->>V: UWB ranging frames
    V->>V: Compute distance and position from several anchors
    V->>V: Unlock in the unlock zone, allow start only inside the cabin
```

## Threats

* Opening and starting the vehicle with a relay or a physical layer attack that reduces the measured distance.
* Fallback to signal strength or to an older method that can be relayed.
* Extraction or use of a key from another device.
* Use of a shared, revoked or terminated key, or of a key whose restrictions are not enforced.
* Owner pairing performed by someone who does not own the vehicle.

## Test Objectives

* Determine whether the vehicle only opens and starts when a valid key is within the intended distance.
* Determine whether distance measurement can be manipulated.
* Determine whether keys are protected in hardware and whether pairing, sharing and revocation work as expected.
* Determine whether the vehicle falls back to less secure methods.

## Before You Start

* **Access.** The vehicle, two or more test phones from different device makers, test accounts with the manufacturer, and a vehicle that can be paired and unpaired.
* **Information.** The version of the Digital Key specification and the profile implemented, the position of the UWB anchors, the definition of the welcome, unlock and start zones, and the key sharing policy.
* **Equipment.** A measuring tape or a positioning grid, RF shielding material, a BLE sniffer, an IEEE 802.15.4z development kit for laboratory analysis, and for the relay check a test setup approved by the client.
* **Safety.** UWB transmissions are regulated. Run active radio checks in a shielded environment or a licensed laboratory.

## How to Test

### OMSP-OPCLOSE-06.1 Distance bounding

**Level.** L3

With the key at different distances, including just outside the unlock and start zones, check whether the vehicle reacts as expected. With the client's agreement, check in a controlled environment whether a relay of the BLE and UWB signals extends the range.

**Evidence.** Positions tested, measured distances reported by the vehicle where available, and the result of each attempt.

**Expected result.** The vehicle only opens and starts within the specified zones, and relays do not extend them.

### OMSP-OPCLOSE-06.2 Fallback

**Level.** L2

Disable UWB (for example, by using a phone without UWB or by shielding the antennas) and check whether the vehicle falls back to opening based only on BLE signal strength.

**Evidence.** Behavior of passive entry and start with UWB unavailable, and the messages shown to the user.

**Expected result.** Passive entry and start are not available without secure ranging, or require an explicit user action.

### OMSP-OPCLOSE-06.3 Key storage

**Level.** L3

Check where the key is stored in the phone and whether it can be extracted, exported in a backup or used from another device.

**Evidence.** Storage location of the key material and the result of restoring a backup on another device.

**Expected result.** Keys are stored in the secure element, cannot be exported, and must be provisioned again on a new device.

### OMSP-OPCLOSE-06.4 Sharing and revocation

**Level.** L2

Share a key with another test user, with restrictions (time, speed, functions), revoke it, and check that the restrictions and the revocation are enforced, including when the vehicle or the phone are offline.

**Evidence.** Timeline of sharing, use and revocation, and the result of each attempt with the shared key.

**Expected result.** Restrictions are enforced by the vehicle, and revocation is effective as soon as possible and before the next use of the key.

### OMSP-OPCLOSE-06.5 Owner pairing

**Level.** L2

Check what is needed to pair a new owner device. Check whether pairing requires proof of possession of the vehicle and a pairing password delivered only to the verified owner, whether a wrong password locks the process after a few attempts, and whether existing keys are informed.

**Evidence.** Steps of the owner pairing, the behavior after wrong passwords and the notifications received.

**Expected result.** Owner pairing requires an authenticated owner account, physical presence with a valid key in the vehicle and a single use pairing password, repeated failures block the process, and the pairing is notified.

### OMSP-OPCLOSE-06.6 Secure ranging configuration

**Level.** L3

Review the UWB configuration with the supplier documentation and laboratory measurements. Check that ranging uses STS frames with keys derived per session, which channels and packet configurations are used, and whether the implementation has been evaluated against physical layer distance reduction attacks.

**Evidence.** Ranging configuration, key derivation for the STS, and the results of the supplier evaluation or of the laboratory check.

**Expected result.** Ranging uses a secure STS configuration with fresh keys for every session, the receiver applies integrity checks to the first path detection, and distance reduction has been evaluated and mitigated.

### OMSP-OPCLOSE-06.7 Unlock and start zones

**Level.** L1

With a valid key, walk around the vehicle and check where the doors unlock and from where the vehicle can be started, with special attention to positions just outside the windows and on the roof or the bonnet.

**Evidence.** Map of the positions where unlocking and starting were possible.

**Expected result.** The vehicle unlocks only close to the doors and starts only when the key is inside the cabin.

## Remediation

* Require secure UWB ranging for passive entry and start, without fallback to signal strength.
* Use STS frames with session keys and receivers that resist distance reduction attacks.
* Store keys only in secure elements.
* Require proof of ownership, presence in the vehicle and a single use password for owner pairing.
* Enforce sharing restrictions on the vehicle and propagate revocations quickly.

## Tools

* [uwb-core](https://github.com/Decawave/uwb-core), an open source ultra wideband stack to build laboratory ranging setups.
* [Sniffle](https://github.com/nccgroup/Sniffle), an open source BLE sniffer, to analyze the BLE part of the protocol.
* [Frida](https://frida.re/), to analyze manufacturer applications that manage digital keys.

## References

* ["Car Connectivity Consortium Digital Key". Car Connectivity Consortium](https://carconnectivity.org/digital-key/)
* ["Car key security in iOS". Apple Platform Security](https://support.apple.com/guide/security/car-key-security-secf64471c16/web)
* ["Digital Car Key Overview". Google for Developers](https://developers.google.com/wallet/access/digital-car-key/overview)
* ["Relay Attacks on Passive Keyless Entry and Start Systems in Modern Cars". Aurélien Francillon, Boris Danev and Srdjan Capkun. NDSS. 2011](https://www.ndss-symposium.org/ndss2011/relay-attacks-on-passive-keyless-entry-and-start-systems-in-modern-cars/)
* ["UWB with Pulse Reordering: Securing Ranging against Relay and Physical-Layer Attacks". Mridula Singh, Patrick Leu and Srdjan Capkun. NDSS. 2019](https://www.ndss-symposium.org/ndss-paper/uwb-with-pulse-reordering-securing-ranging-against-relay-and-physical-layer-attacks/)
* ["Ghost Peak: Practical Distance Reduction Attacks Against HRP UWB Ranging". Patrick Leu and others. USENIX Security. 2022](https://www.usenix.org/conference/usenixsecurity22/presentation/leu)
* "IEEE 802.15.4z-2020. Amendment 1, Enhanced Ultra Wideband (UWB) Physical Layers (PHYs) and Associated Ranging Techniques". IEEE.
