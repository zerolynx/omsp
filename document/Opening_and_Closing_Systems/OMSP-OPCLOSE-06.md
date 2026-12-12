# [OMSP-OPCLOSE-06] Digital keys and ultra wideband

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing | Short range | Stationary |

## Summary

Digital keys turn the phone or a smartwatch into the key of the vehicle. The Car Connectivity Consortium (CCC) Digital Key specification defines how keys are created, stored in the secure element of the phone, shared and revoked. Release 3 combines Bluetooth Low Energy, used to discover the phone and set up the session, with ultra wideband (UWB, based on IEEE 802.15.4z), which measures the distance between the phone and the vehicle by time of flight. Because the distance is computed from the time it takes the signal to travel, a relay cannot make the phone look closer than it is. Several manufacturers also use UWB in their key fobs.

The security of these systems depends on the correct implementation of the ranging protocol, the protection of keys in the secure element, and the processes to share and revoke keys.

## Test Objectives

* Determine whether the vehicle only opens and starts when a valid key is within the intended distance.
* Determine whether distance measurement can be manipulated.
* Determine whether keys are protected in hardware and whether sharing and revocation work as expected.
* Determine whether the vehicle falls back to less secure methods.

## How to Test

### OMSP-OPCLOSE-06.1 Distance bounding

With the key at different distances, including just outside the unlock and start zones, check whether the vehicle reacts as expected. With the client's agreement, check in a controlled environment whether a relay of the BLE and UWB signals extends the range.

**Expected result.** The vehicle only opens and starts within the specified zones, and relays do not extend them.

### OMSP-OPCLOSE-06.2 Fallback

Disable UWB (for example, by using a phone without UWB or by shielding the antennas) and check whether the vehicle falls back to opening based only on BLE signal strength.

**Expected result.** Passive entry and start are not available without secure ranging, or require an explicit user action.

### OMSP-OPCLOSE-06.3 Key storage

Check where the key is stored in the phone and whether it can be extracted or used from another device.

**Expected result.** Keys are stored in the secure element and cannot be exported.

### OMSP-OPCLOSE-06.4 Sharing and revocation

Share a key with another test user, with restrictions (time, speed, functions), revoke it, and check that the restrictions and the revocation are enforced, including when the vehicle or the phone are offline.

**Expected result.** Restrictions are enforced by the vehicle, and revocation is effective as soon as possible and before the next use of the key.

## Remediation

* Require UWB ranging for passive entry and start.
* Store keys only in secure elements.
* Enforce sharing restrictions on the vehicle and propagate revocations quickly.

## Tools

* A UWB development kit compatible with IEEE 802.15.4z, for laboratory analysis.
* [nRF Sniffer for Bluetooth LE](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE), to analyze the BLE part of the protocol.

## References

* ["Car Connectivity Consortium Digital Key". Car Connectivity Consortium](https://carconnectivity.org/digital-key/)
* ["Relay Attacks on Passive Keyless Entry and Start Systems in Modern Cars". Aurélien Francillon, Boris Danev and Srdjan Capkun. NDSS. 2011](https://www.ndss-symposium.org/ndss2011/relay-attacks-on-passive-keyless-entry-and-start-systems-in-modern-cars/)
