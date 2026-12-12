# [OMSP-CHARGE-03] Identification cards and tokens

| Attribute | Value |
|---|---|
| Applies to | Charging infrastructure |
| Attack vector | Physical, Short range |
| Vehicle state | Charging |
| Typical impact | Financial, Privacy |
| UN R155 Annex 5 | 4.3.1, 4.3.4, 4.3.7 |

## Summary

Public charging points must know who pays for the energy. The most common identification is still an RFID card or key fob issued by a mobility service provider (eMSP). The charging point reads an identifier from the card and sends it to the operator back end in an OCPP authorization request or at the start of the transaction. The back end checks it against its own customers or asks the card issuer through a roaming platform, and the charging point starts the session if the answer is positive. When the back end cannot be reached, the charging point decides on its own with a local authorization list or a cache of identifiers accepted recently.

Many cards in circulation only provide a fixed identifier, either the UID of an ISO 14443 card or a number stored on a MIFARE Classic card, whose cryptography has been broken for years. Better schemes use cards with mutual authentication and diversified keys, such as MIFARE DESFire EV2 or EV3, authorization from a mobile app, or Plug and Charge, where the vehicle proves the contract with a certificate. Other identification methods have their own weaknesses. Autocharge identifies the vehicle by the MAC address of its communication controller, which is sent in clear text and can be spoofed, and QR codes printed on the charging point can be covered with fraudulent stickers that lead users to a phishing payment page.

Since 13 April 2024, AFIR requires that new public charging points in the EU also allow ad hoc charging without a contract, with a payment card reader, a contactless device or, below 50 kW, a secure online payment such as one started from a QR code generated for that charging point. Identification is therefore no longer only a card issue, and the tester should cover every method offered at the charging point.

The figure shows how a card is authorized when the charging point is online and when it is offline.

```mermaid
sequenceDiagram
    participant U as User card
    participant CP as Charging point
    participant CSMS as Operator back end
    participant HUB as Roaming hub
    participant EMSP as Card issuer eMSP
    U->>CP: Card presented and identifier read
    CP->>CSMS: OCPP authorization request with the identifier
    CSMS->>HUB: Real time authorization request
    HUB->>EMSP: Token check
    EMSP-->>CSMS: Accepted or blocked
    CSMS-->>CP: Authorization result
    CP->>CP: Without connection, local list or cache decides
    CP->>CSMS: Transaction events and meter values
    CSMS->>EMSP: Charge detail record for billing
```

![OMSP](../../images/evbox.jpg)

Image from evbox.com.

## Threats

* Cloning or emulation of a customer card to charge at the customer's expense.
* Guessing or enumeration of card identifiers that the back end accepts.
* Abuse of offline authorization to charge with unknown or blocked cards.
* Spoofing of the vehicle identifier used by Autocharge.
* Fraudulent QR code stickers that send users to a phishing payment page.
* Tracking of users through fixed card or vehicle identifiers.

## Test Objectives

* Identify the identification methods supported and what the charging point reads from each one.
* Determine whether a card, a vehicle identifier or a payment can be cloned, emulated or spoofed to charge at someone else's expense.
* Determine how the charging point authorizes users when it is offline.
* Determine whether ad hoc payment pages and QR codes are protected against fraud.

## Before You Start

* **Access.** A charging point in the laboratory connected to a test back end, test cards issued by the client for each supported technology, and a vehicle or vehicle emulator if Autocharge or Plug and Charge are in scope.
* **Information.** The card technologies and the key management scheme of the card issuer, the OCPP configuration for authorization (local list, cache and offline behavior) and the roaming agreements in place.
* **Equipment.** An RFID and NFC research tool and a reader for ISO 14443 and ISO 15693 cards.
* **Safety.** Only use cards issued for the assessment. Never read the cards of other customers, and never test public charging points without the written permission of the operator and of the card issuer.

## How to Test

### OMSP-CHARGE-03.1 Card technology

**Level.** L1

Identify the card type, for example an ISO 14443 card used only through its UID, MIFARE Classic, MIFARE DESFire or an ISO 15693 card, and what the charging point reads from it and sends to the back end.

**Evidence.** Card type, the data read by the charging point and the identifier sent in the OCPP messages.

**Expected result.** The charging point performs cryptographic authentication of the card with diversified keys and does not rely only on a UID or on data that can be copied.

### OMSP-CHARGE-03.2 Cloning and emulation

**Level.** L2

With test cards provided by the client, check whether the identifier or the content of a card can be copied to another card or emulated with a research tool, and whether the charging point accepts the copy.

**Evidence.** Result of presenting the copied or emulated test card, and the response of the back end.

**Expected result.** A cloned or emulated card is rejected, and the back end detects the same identifier used at the same time at different charging points.

### OMSP-CHARGE-03.3 Offline authorization

**Level.** L2

Disconnect the charging point from the back end in the laboratory and check whether it accepts unknown or blocked cards, how the local authorization list and the authorization cache are managed, how long their entries stay valid, and whether sessions are reported and reconciled when the connection returns. In OCPP 1.6, review settings such as `LocalAuthorizeOffline` and `AllowOfflineTxForUnknownId`, and their equivalents in OCPP 2.0.1.

**Evidence.** OCPP configuration related to offline authorization, results with known, unknown and blocked cards while offline, and the transactions reported after reconnection.

**Expected result.** Offline authorization is limited to cards in the local list or cache, blocked cards are rejected, and every offline session is reported once the connection is restored.

### OMSP-CHARGE-03.4 Vehicle identifier based authorization

**Level.** L2

If the operator offers Autocharge or a similar service that identifies the vehicle by its EVCC identifier or MAC address, check whether the identifier is sent in clear text, whether an emulator presenting the identifier of a test vehicle is accepted, and whether users are informed of the risk and can disable the service.

**Evidence.** The identifier observed during a session of the test vehicle and the result of a session started from the emulator with that identifier.

**Expected result.** Payment is not authorized only on a vehicle identifier that can be spoofed, or the risk is limited with additional checks, a limit per session and an option for the user to disable the service. Plug and Charge with contract certificates is preferred.

### OMSP-CHARGE-03.5 QR codes and ad hoc payment pages

**Level.** L1

Review the QR codes and links offered on the charging point for ad hoc payment. Check whether the code is shown dynamically on the display or printed, whether the payment page belongs to the operator and uses HTTPS, whether the page identifies the charging point and shows the price before payment, and whether the operator inspects its charging points for stickers placed over the original codes.

**Evidence.** The URLs encoded in the QR codes, the payment page and its certificate, and the inspection procedure of the operator.

**Expected result.** QR codes lead to a domain of the operator over HTTPS, the page shows the identifier of the charging point and the price before payment, dynamic codes on the display are preferred to printed ones, and the operator checks public charging points for fraudulent stickers.

## Remediation

* Use cards with mutual authentication and diversified keys, such as MIFARE DESFire EV2 or EV3, and retire UID based and MIFARE Classic cards.
* Detect the same identifier used at the same time at different charging points, and block it.
* Prefer Plug and Charge or authorization from an app, and do not rely on Autocharge identifiers alone.
* Limit offline authorization to known cards and reconcile every offline session.
* Show dynamic QR codes with the identifier of the charging point and the price, and inspect public charging points for fraudulent stickers.

## Tools

* [Proxmark3](https://github.com/RfidResearchGroup/proxmark3), a research platform for RFID and NFC.
* [ChameleonUltra](https://github.com/RfidResearchGroup/ChameleonUltra), an open hardware tool for card reading and emulation tests.
* [libnfc](https://github.com/nfc-tools/libnfc), a library and tools to read NFC cards with common readers.

## References

* ["Algebraic Attacks on the Crypto-1 Stream Cipher in MiFare Classic and Oyster Cards". Nicolas T. Courtois, Karsten Nohl and Sean O'Neil. 2008](https://eprint.iacr.org/2008/166)
* ["MIFARE Classic. Exposing the static encrypted nonce variant". Philippe Teuwen. 2024](https://eprint.iacr.org/2024/1275)
* ["Regulation (EU) 2023/1804 on the deployment of alternative fuels infrastructure (AFIR)". European Union. 2023](https://eur-lex.europa.eu/eli/reg/2023/1804/oj)
* ["Open Charge Point Protocol". Open Charge Alliance](https://openchargealliance.org/protocols/open-charge-point-protocol/)
* ["Open Charge Point Interface (OCPI)". EVRoaming Foundation](https://evroaming.org/ocpi/)
