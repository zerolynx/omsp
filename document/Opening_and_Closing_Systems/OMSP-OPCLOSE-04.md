# [OMSP-OPCLOSE-04] NFC

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing |
| Attack vector | Short range, Physical |
| Vehicle state | Stationary |
| Typical impact | Financial |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

Near field communication (NFC) is useful for opening a vehicle because it only works at a few centimetres, so the user must be next to the door. It is a branch of high frequency RFID that works at 13.56 MHz, based on ISO/IEC 14443 and ISO/IEC 18092. Vehicles place an NFC reader in the door handle, the mirror or the B pillar to open the doors, and a second reader in the centre console or the wireless charging pad to authorize the start.

NFC keys are usually cards, wearables or phones. A card has no battery. It is powered by the field of the reader when it is close enough, which activates a small chip that authenticates the card to the vehicle. The security depends on that chip. Cards that only present a fixed identifier (UID) can be copied in seconds, MIFARE Classic cards have well known practical attacks (such as the Darkside, Nested and Hardnested attacks), and early DESFire cards were broken with side channel analysis. Modern keys use AES or elliptic curve cryptography with mutual authentication, often in a Java Card applet, and some card families add a proximity check against relays. Phones and smartwatches emulate a card, ideally from their secure element as in the Car Connectivity Consortium Digital Key, which can keep working for some hours in a power reserve mode after the phone battery runs out. Some car sharing applications use host card emulation instead, which keeps the key in the memory of the application and offers less protection.

Short range is a property of the antennas, not a security guarantee. The timing rules of ISO/IEC 14443 are loose enough for an exchange to be relayed over a long distance, and the reader in the door is outside the vehicle and connected to the body controller by a LIN or CAN link. What the vehicle allows after an NFC unlock also matters. In 2022 a researcher showed that a popular model kept a time window open after an NFC card unlock during which a new phone key could be enrolled from outside.

![OMSP](../../images/teslakeycard.png)

The figure shows a typical card authentication at the door reader.

```mermaid
sequenceDiagram
    participant C as Card or phone
    participant R as Door NFC reader
    participant B as Body controller
    R->>C: RF field powers the card and selects the key application
    R->>C: Random challenge
    C-->>R: Response computed with the secret key of the card
    R->>B: Result or response forwarded over LIN or CAN
    B->>B: Check the card against the list of paired keys
    B->>B: Unlock and open a time window for the start
```

## Threats

* Cloning or emulating a key card whose chip has weak or no cryptography.
* Relaying the exchange between a card in the owner's pocket and the reader of the vehicle.
* Pairing an additional card or phone key during a window opened by a legitimate NFC unlock.
* Removing or bypassing the door reader to send unlock requests directly to the body controller.

## Test Objectives

* Identify the card technology and the authentication protocol.
* Determine whether a card can be cloned or emulated.
* Determine whether the exchange can be relayed.
* Determine whether new cards or keys can be added without authorization.
* Determine whether the link between the reader and the body controller is protected.

## Before You Start

* **Access.** The vehicle, at least two key cards or NFC phone keys, and permission to remove the reader trim for the reader link check.
* **Information.** Card type and supplier, key pairing procedure, and wiring of the NFC readers.
* **Equipment.** An RFID and NFC research platform, a card emulation device, blank cards of several types, and for the relay check a relay test setup approved by the client.
* **Safety.** Do not test cards of people who are not part of the engagement, and keep a valid key available in case pairing tests leave the vehicle without working keys.

## How to Test

### OMSP-OPCLOSE-04.1 Card technology

**Level.** L2

Identify the card type, the applications it contains and the protocol used with the reader.

**Evidence.** Card identification data, the list of applications and the authentication commands observed.

**Expected result.** The card uses mutual authentication with standard cryptography (AES or elliptic curves) and keys unique per card. Cards based only on the UID or on MIFARE Classic are not used.

### OMSP-OPCLOSE-04.2 Cloning and emulation

**Level.** L2

Check whether a test card can be cloned to another card or emulated by a device, and whether the vehicle accepts the copy.

**Evidence.** Data that could be read from the card, the result of the cloning or emulation attempt and the reaction of the vehicle.

**Expected result.** The secret key cannot be read or derived from the card, and the vehicle rejects cloned or emulated cards.

### OMSP-OPCLOSE-04.3 Relay

**Level.** L3

Check in a controlled environment whether the communication between a card and the reader can be relayed over a longer distance with a relay test setup approved by the client.

**Evidence.** Distance and delay introduced by the test setup and the reaction of the vehicle.

**Expected result.** The protocol enforces strict timing or a proximity check, or requires an additional factor, so relays are not accepted.

### OMSP-OPCLOSE-04.4 Pairing of new cards

**Level.** L1

Check the process to add a new card to the vehicle and whether it can be done without an existing authorized key. Check also what else is authorized after an NFC unlock (start, key enrollment), and for how long.

**Evidence.** Steps required to pair a test card, the duration of any authorization window after an NFC unlock and the notifications received.

**Expected result.** Adding a card or any other key requires an authorized key and a confirmation inside the vehicle and is notified to the owner, and an NFC unlock does not allow new keys to be enrolled.

### OMSP-OPCLOSE-04.5 Reader link

**Level.** L3

Check whether the door reader takes the access decision itself or forwards the card response to the body controller, and whether the messages on the link between them are authenticated.

**Evidence.** Description of the reader link, captured messages and the result of a bench check of the body controller with messages that are not authenticated.

**Expected result.** The access decision is taken by the body controller or another unit inside the vehicle, and the reader link is authenticated so that a removed or replaced reader cannot unlock the vehicle.

## Remediation

* Use cards with mutual authentication, standard cryptography and diversified keys, and store phone keys in the secure element.
* Use proximity checks or strict timing to detect relays.
* Require an authorized key and a confirmation inside the vehicle to pair new keys, and notify the owner.
* Take the access decision inside the vehicle and authenticate the link with the reader.

## Tools

* [Proxmark3](https://github.com/RfidResearchGroup/proxmark3), a research platform for RFID and NFC.
* [Chameleon Ultra](https://github.com/RfidResearchGroup/ChameleonUltra), an open source device to emulate and analyze RFID and NFC cards.
* [libnfc](https://github.com/nfc-tools/libnfc), a platform independent NFC library that works with PN532 based readers.
* [PN532 datasheet, archived](http://web.archive.org/web/20261105185208/https://www.nxp.com/docs/en/nxp/data-sheets/PN532_C1.pdf), the NFC controller used in many low cost readers and research kits.

## References

* ["Breaking MIFARE DESFire MF3ICD40: Power Analysis and Templates in the Real World". David Oswald and Christof Paar. CHES. 2011](https://www.iacr.org/workshops/ches/ches2011/presentations/Session%205/CHES2011_Session5_1.pdf)
* ["A 2018 practical guide to hacking NFC/RFID". Sławomir Jasek. Confidence. 2018](https://smartlockpicking.com/slides/Confidence_A_2018_Practical_Guide_To_Hacking_RFID_NFC.pdf)
* ["Tesla Key Card Protocol". Robert Quattlebaum. 2020](https://gist.github.com/darconeous/2cd2de11148e3a75685940158bddf933)
* ["Tesla Authorization Timer Attack". Martin Herfurt. 2022](https://trifinite.org/stuff/tempa_authorization_timer_attack/)
* "ISO/IEC 14443. Cards and security devices for personal identification. Contactless proximity objects". ISO.
