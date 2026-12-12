# [OMSP-CHARGE-03] ID card and physical token

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Charging infrastructure | Short range | Charging |

## Summary

Public charging points must identify who pays for the energy. Identification is usually done with an RFID card or key fob that the user presents before starting the session, and the card identifier is checked against the operator's back end or a local authorization list.

![OMSP](/images/evbox.jpg)

Image from evbox.com.

## Test Objectives

* Identify the card technology and whether the charging point relies only on its identifier.
* Determine whether a card can be cloned or emulated to charge at someone else's expense.
* Determine how the charging point authorizes cards when it is offline.

## How to Test

### OMSP-CHARGE-03.1 Card technology

Identify the card type (for example MIFARE Classic, MIFARE DESFire or ISO 14443 cards with only a UID) and what the charging point reads from it.

**Expected result.** The charging point performs cryptographic authentication of the card and does not rely only on the UID.

### OMSP-CHARGE-03.2 Cloning and emulation

Check whether a test card can be cloned or emulated and accepted by the charging point.

**Expected result.** A cloned or emulated card is rejected.

### OMSP-CHARGE-03.3 Offline authorization

Disconnect the charging point from the back end (in the laboratory) and check whether it accepts unknown cards, how long the local authorization cache is valid and whether sessions are reconciled later.

**Expected result.** Offline authorization is limited to known cards and every offline session is reported once the connection is restored.

## Remediation

* Use cards with mutual authentication and diversified keys.
* Replace UID based authorization with Plug and Charge or with application based authorization where possible.
* Limit offline authorization.

## Tools

* [Proxmark3](https://github.com/RfidResearchGroup/proxmark3), a research platform for RFID and NFC.

## References

* ["Hackers clone Tesla Model S key fob in 2 seconds to steal car". CSO Online. 2018](https://www.csoonline.com/article/566293/hackers-clone-tesla-model-s-key-fob-in-2-seconds-to-steal-car.html)
