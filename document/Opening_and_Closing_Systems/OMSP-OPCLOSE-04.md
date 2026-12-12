# [OMSP-OPCLOSE-04] NFC

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing | Short range | Stationary |

## Summary

Near field communication (NFC) is useful for opening a vehicle because it only works at a few centimetres, so the user must be next to the door. It is a branch of high frequency RFID that works at 13.56 MHz.

NFC keys are usually cards, wearables or phones. Cards are powered by the reader of the vehicle when they are close enough, which activates a small chip that authenticates the card to the vehicle. Phones and smartwatches emulate a card through a secure element or host card emulation.

![OMSP](/images/teslakeycard.png)

## Test Objectives

* Identify the card technology and the authentication protocol.
* Determine whether a card can be cloned or emulated.
* Determine whether new cards can be added without authorization.

## How to Test

### OMSP-OPCLOSE-04.1 Card technology

Identify the card type and the protocol used with the reader.

**Expected result.** The card uses mutual authentication with standard cryptography and keys unique per card. Cards based only on the UID or on MIFARE Classic are not used, because MIFARE Classic has well known practical attacks (such as the Darkside, Nested and Hardnested attacks).

### OMSP-OPCLOSE-04.2 Cloning and emulation

Check whether a test card can be cloned to another card or emulated by a device, and whether the vehicle accepts it.

**Expected result.** The vehicle rejects cloned or emulated cards.

### OMSP-OPCLOSE-04.3 Relay

Check whether the communication between a card and the reader can be relayed over a longer distance in a controlled environment.

**Expected result.** The protocol enforces strict timing or requires an additional factor, so relays are not accepted.

### OMSP-OPCLOSE-04.4 Pairing of new cards

Check the process to add a new card to the vehicle and whether it can be done without an existing authorized key.

**Expected result.** Adding a card requires an authorized key and is notified to the owner.

## Remediation

* Use cards with mutual authentication and diversified keys.
* Require an authorized key to pair new cards and notify the owner.

## Tools

* [Proxmark3](https://github.com/RfidResearchGroup/proxmark3), a research platform for RFID and NFC.
* PN532 based readers ([datasheet, archived](http://web.archive.org/web/20261105185208/https://www.nxp.com/docs/en/nxp/data-sheets/PN532_C1.pdf)), common HF NFC modules used in many readers and research kits.

## References

* ["Breaking MIFARE DESFire MF3ICD40: Power Analysis and Templates in the Real World". David Oswald and Christof Paar. CHES. 2011](https://www.iacr.org/workshops/ches/ches2011/presentations/Session%205/CHES2011_Session5_1.pdf)
* ["A 2018 practical guide to hacking NFC/RFID". Sławomir Jasek. Confidence. 2018](https://smartlockpicking.com/slides/Confidence_A_2018_Practical_Guide_To_Hacking_RFID_NFC.pdf)
* ["Tesla Key Card Protocol". Robert Quattlebaum. 2020](https://gist.github.com/darconeous/2cd2de11148e3a75685940158bddf933)
