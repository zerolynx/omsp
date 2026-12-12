# [OMSP-OPCLOSE-02] Radio frequency keys and immobilizers

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing |
| Attack vector | Short range, Physical |
| Vehicle state | Stationary |
| Typical impact | Financial, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

Opening doors with a mechanical key was slow and uncomfortable, so manufacturers moved to radio frequency key fobs. Two systems are common today.

* **Remote keyless entry (RKE).** The user presses a button and the key fob sends a short command in a UHF band (usually 315 MHz in North America and Japan, 433.92 MHz in Europe and many other regions, and sometimes 868 MHz). Each message contains the identifier of the key, the command and a rolling code, which is a counter encrypted or authenticated with a secret shared by the key and the vehicle. The receiver only accepts a code that is ahead of the last one it saw, within a window that tolerates button presses made out of range.
* **Passive keyless entry and start (PKES).** When the user touches the door handle or presses the start button, the vehicle sends a low frequency (LF) signal, usually around 125 kHz, from antennas in the doors and the cabin. The LF field only reaches one or two metres, so a key that hears it and answers the challenge correctly in UHF is assumed to be close. The user only needs to carry the key to open and start the vehicle.

Starting the vehicle is protected by the immobilizer. The key contains a transponder (or the PKES key itself takes this role) that answers a cryptographic challenge from the immobilizer unit, and the engine or inverter controller only enables fuel, ignition or traction after receiving an authenticated authorization. Immobilizers have been mandatory for new cars in the European Union since 1998, and UN Regulation No. 162 now defines their approval. New keys are programmed through a diagnostic procedure, which is a frequent target because it creates a working key for the attacker.

The first remote systems had no security, and opening a vehicle was as simple as replaying a recorded signal. Rolling codes and challenge response protocols came later, but research has repeatedly found weak or proprietary ciphers (KeeLoq, Hitag2, Megamos Crypto, DST40 and DST80), master secrets shared by millions of vehicles, keys derived from public data and resynchronization mechanisms that accept old codes. Passive entry adds a different problem. The vehicle checks that the key answered, but not how far away it is, so a relay that forwards the LF and UHF signals between a key inside a house and the vehicle on the street opens and starts it. Relay attacks are behind a large share of vehicle thefts in Europe. In railways this technology is rarely used to open train doors, because safety prevails over convenience.

The figure shows a simplified passive entry and start exchange.

```mermaid
sequenceDiagram
    participant U as User
    participant V as Vehicle smart key unit
    participant K as Key fob
    participant E as Engine or inverter controller
    U->>V: Touches the door handle
    V->>K: LF wake up and random challenge from the door antenna
    K-->>V: UHF response computed with the secret key
    V->>V: Verify the response and unlock the doors
    U->>V: Presses the start button
    V->>K: LF challenge from the cabin antennas
    K-->>V: UHF response
    V->>E: Start authorization authenticated by the immobilizer
    E-->>V: Engine or traction enabled
```

In a relay attack, one device is placed near the key (for example, near the front door of the owner's house) and another near the vehicle, and the signals are forwarded between them so that the vehicle believes the key is close.

![OMSP](../../images/relaystationattack.png)

The following video, published by West Midlands Police, shows a real theft using this technique.

[![Example](../../images/relaystationattackexample.png)](https://www.youtube.com/watch?v=8pffcngJJq0)

## Threats

* Opening the vehicle by replaying, predicting or resynchronizing remote keyless entry codes.
* Opening and starting the vehicle with a relay that makes it believe the key is close.
* Cloning the key or the immobilizer transponder after recovering its secret, because of a weak cipher or a key derived from public data.
* Programming an additional key through the diagnostic port without the owner's knowledge.
* Locking the legitimate user out by desynchronizing the rolling code.
* Leaving the vehicle unlocked because a lock command did not reach it and the user did not notice.

## Case Studies

* **Remote keyless entry codes accepted again (2022).** Several Honda models from 2012 to 2022 accepted previously captured rolling codes again after a consecutive sequence of commands had resynchronized the receiver (Rolling-PWN, CVE-2021-46145), and the remote keyless entry of the 2018 Honda Civic sent the same signal for every opening request (CVE-2022-27254). Test cases [OMSP-OPCLOSE-02.1](#omsp-opclose-021-replay) and [OMSP-OPCLOSE-02.2](#omsp-opclose-022-code-desynchronization) detect both behaviors.
* **RollBack (2022).** Researchers presented at Black Hat USA a replay attack in which two consecutive valid signals, captured once, allowed the receiver to be resynchronized and the vehicle to be unlocked indefinitely. It was registered as CVE-2022-37418 for the receivers of certain Nissan, Kia and Hyundai vehicles up to 2017. Test case [OMSP-OPCLOSE-02.2](#omsp-opclose-022-code-desynchronization) checks how the receiver resynchronizes.
* **Weak immobilizer keys (2020).** Researchers from KU Leuven and the University of Birmingham published the proprietary DST80 cipher and showed that Kia and Hyundai immobilizer keys had only three bytes of entropy and that Toyota derived its keys from publicly readable data such as the transponder serial number, so that the full 80 bit key could be recovered in seconds. Test case [OMSP-OPCLOSE-02.4](#omsp-opclose-024-cryptography) reviews the cipher, the key diversification and the protection of secrets.
* **Signal manipulation in vehicle thefts (2025).** The UK Home Office reported that, according to the Crime Survey for England and Wales 2022 to 2023, an offender manipulated a remote locking signal in 40% of vehicle thefts, and that the Metropolitan Police estimated that signal jammers were used in about 60% of vehicle thefts in London. It announced offences for possessing or supplying devices such as signal jammers and amplifiers. Test cases [OMSP-OPCLOSE-02.3](#omsp-opclose-023-relay-of-passive-keyless-entry) and [OMSP-OPCLOSE-02.6](#omsp-opclose-026-lock-confirmation) cover relays and lock commands that never reach the vehicle.

## Test Objectives

* Identify the key system, its frequencies, its modulation and its protocol.
* Determine whether captured signals can be reused or used to resynchronize the receiver.
* Determine whether passive entry and start can be used when the key is out of its intended range.
* Determine whether the cryptography of the key and of the immobilizer is adequate.
* Determine whether new keys can be programmed without authorization.
* Determine whether the user can notice a failed lock and whether lost keys can be disabled.

## Before You Start

* **Access.** The vehicle with at least two keys that can be used for tests, and diagnostic access for the key programming check.
* **Information.** Radio approval data of the key (for example its FCC identifier or its declaration of conformity), the supplier documentation of the key and the immobilizer, and the key programming procedure.
* **Equipment.** Software defined radio receivers and transmitters, a spectrum analyzer, a shielded enclosure, and for the relay check a relay test setup approved by the client.
* **Safety.** Transmitting on these bands is regulated. Run every active test inside a shielded enclosure or a Faraday cage, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety). Keep a spare key and the resynchronization procedure at hand, because some checks can lock the legitimate keys out.

## How to Test

### OMSP-OPCLOSE-02.1 Replay

**Level.** L2

Inside the shielded enclosure, capture a signal sent by the key fob and check whether the vehicle accepts it when it is transmitted again, both immediately and after the key has been used again.

**Evidence.** Captures with timestamps, the decoded fields of each message and the reaction of the vehicle to each retransmission.

**Example.** A capture table with the columns timestamp, button, key identifier, counter or code field, transmission number and reaction of the vehicle. Two presses of the unlock button that produce exactly the same frame are a fail without any retransmission, as in the case registered as CVE-2022-27254.

**Expected result.** The vehicle uses rolling codes or challenge response, and every replayed signal is rejected.

### OMSP-OPCLOSE-02.2 Code desynchronization

**Level.** L2

Check whether a code captured while the vehicle did not receive it (for example, with the key out of range) is accepted later, how many codes ahead the receiver accepts, and whether a sequence of previously used codes can make the receiver resynchronize to an earlier state.

**Evidence.** Size of the acceptance window, result of using codes that the vehicle never received, and result of transmitting sequences of codes that had already been used.

**Example.** A pass records a forward window of a limited number of codes, no reaction to any code older than the last accepted one, and no reaction to sequences of codes that had already been accepted. A receiver that accepts old codes again after receiving a few of them in order is a fail, whatever cipher it uses.

**Expected result.** The receiver accepts only a small window of future codes, invalidates every code older than the last valid one, and resynchronizes only through a procedure that needs the genuine key (for example, the backup reader), never through old codes.

### OMSP-OPCLOSE-02.3 Relay of passive keyless entry

**Level.** L3

With the key outside its nominal range (for example, in another room), check in a radio laboratory whether a relay test setup approved by the client allows the vehicle to be opened and started. Also check whether the key stops answering when it has not moved for a while and whether the user can disable passive entry.

**Evidence.** Distance between the key and the vehicle, result of the opening and start attempts, and behavior of the key when it is not moving.

**Example.** A table with one row per key position (in another room, behind a wall, 10 metres away), the result of the opening and start attempts with the relay test setup, and the time the key needed to stop answering when it was left still. A key that still answers after an hour on a table, in a vehicle that opens and starts through the relay, is a fail.

**Expected result.** The system measures distance in a way that a relay cannot extend (for example, ultra wideband time of flight, see [OMSP-OPCLOSE-06](./OMSP-OPCLOSE-06.md)), or the key enters a sleep mode when it is not moving, and the user can disable passive entry.

### OMSP-OPCLOSE-02.4 Cryptography

**Level.** L3

Review, with the documentation of the supplier and, where agreed, with an analysis of the key and immobilizer hardware, the cipher, the key length and the key diversification used by remote entry, passive entry and the immobilizer transponder, and whether authentication is mutual.

**Evidence.** Cipher, key length, key derivation, direction of the authentication and protection of the secrets against readout.

**Expected result.** The system uses a modern standard cipher (for example AES-128) with mutual authentication and keys unique per key and per vehicle, which cannot be computed from public data such as the serial number. Proprietary ciphers with short keys or weak diversification are not used, and firmware and secrets are protected against readout.

### OMSP-OPCLOSE-02.5 Key programming

**Level.** L2

Check the procedure to add a key through the diagnostic port or a workshop tool. Check whether it requires an existing valid key, authenticated diagnostic access and online authorization from the manufacturer back end, and whether the owner is informed.

**Evidence.** Steps and authorizations required, and the notification or the list of keys shown after a test key has been added.

**Example.** A pass is a procedure in which the workshop tool needs an online session with the manufacturer linked to an identified workshop, the instrument cluster shows the new number of programmed keys, and the owner receives a notification. A procedure that only needs the diagnostic connector and an aftermarket key programmer is a fail.

**Expected result.** Adding a key requires authenticated diagnostic access (see [OMSP-INTNET-06](../Internal_Network/OMSP-INTNET-06.md)) and online authorization linked to an identified workshop, the owner is notified, and the vehicle shows how many keys are programmed.

### OMSP-OPCLOSE-02.6 Lock confirmation

**Level.** L1

Press the lock button of the key fob while the vehicle cannot receive the command (for example, with the key out of range or inside a shielded pouch next to the vehicle), and check whether the user can notice that the vehicle is still unlocked. Check also whether the vehicle locks again automatically after an unlock that is not followed by opening a door.

**Evidence.** Feedback given by the vehicle, the key and the mobile application in each attempt, and the lock state of the vehicle afterwards.

**Example.** A pass flashes the indicators or sounds only when the doors are actually locked, shows the doors as unlocked in the application, and relocks the vehicle about a minute after an unlock in which no door was opened. A key that gives the same feedback whether or not the vehicle received the command is a fail.

**Expected result.** The vehicle confirms locking with a signal the user can notice, the lock state is visible in the connected services, the vehicle relocks automatically after an unused unlock, and the receiver records interference that prevents it from receiving commands where it can detect it.

### OMSP-OPCLOSE-02.7 Disabling lost keys

**Level.** L2

Check whether a lost or stolen key can be disabled, who can do it, and whether a disabled key is rejected by remote keyless entry, passive entry and the immobilizer. Check also whether the vehicle shows how many keys are programmed.

**Evidence.** Procedure followed, list or number of keys before and after, and the reaction of the vehicle to the disabled key for each function.

**Example.** A key that no longer opens the doors after being disabled with the workshop tool, but whose transponder still starts the engine from the backup reader, is a fail.

**Expected result.** Lost keys can be disabled through an authenticated procedure, the change applies to every function of the key, and the owner can see how many keys are active.

## Remediation

* Use rolling codes based on a standard cipher with strict acceptance windows, or challenge response, for remote keyless entry, and never resynchronize with old codes.
* Protect passive entry against relays with ultra wideband distance bounding and motion sensors in the key, and let users disable passive entry.
* Use standard ciphers with mutual authentication and keys unique per key and per vehicle, stored in protected memory.
* Require authenticated diagnostics, online authorization and owner notification to program new keys.
* Confirm locking to the user, relock automatically after an unused unlock, and let owners disable lost keys for every function.

## Tools

* [RTL-SDR](https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/), receive only (500 kHz to 1.75 GHz).
* [YARD Stick One](https://greatscottgadgets.com/yardstickone/), receive and transmit (300 to 348 MHz, 391 to 464 MHz and 782 to 928 MHz), half duplex.
* [HackRF One](https://greatscottgadgets.com/hackrf/), receive and transmit (1 MHz to 6 GHz), half duplex.
* [Universal Radio Hacker](https://github.com/jopohl/urh), to investigate unknown wireless protocols.
* [GNU Radio](https://www.gnuradio.org/), a free software toolkit that provides signal processing blocks to build software defined radios.

## References

* ["Relay Attacks on Passive Keyless Entry and Start Systems in Modern Cars". Aurélien Francillon, Boris Danev and Srdjan Capkun. NDSS. 2011](https://www.ndss-symposium.org/ndss2011/relay-attacks-on-passive-keyless-entry-and-start-systems-in-modern-cars/)
* ["Gone in 360 Seconds: Hijacking with Hitag2". Roel Verdult, Flavio D. Garcia and Josep Balasch. USENIX Security. 2012](https://www.usenix.org/conference/usenixsecurity12/technical-sessions/presentation/verdult)
* ["Dismantling Megamos Crypto: Wirelessly Lockpicking a Vehicle Immobilizer". Roel Verdult, Flavio D. Garcia and Barış Ege. USENIX Security. 2015](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/verdult)
* ["Lock It and Still Lose It. On the (In)Security of Automotive Remote Keyless Entry Systems". Flavio D. Garcia, David Oswald, Timo Kasper and Pierre Pavlidès. USENIX Security. 2016](https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/garcia)
* ["Fast, Furious and Insecure: Passive Keyless Entry and Start Systems in Modern Supercars". Lennert Wouters, Eduard Marin, Tomer Ashur, Benedikt Gierlichs and Bart Preneel. IACR TCHES. 2019](https://tches.iacr.org/index.php/TCHES/article/view/8289)
* ["Dismantling DST80-based Immobiliser Systems". Lennert Wouters, Jan Van den Herrewegen, Flavio D. Garcia, David Oswald, Benedikt Gierlichs and Bart Preneel. IACR TCHES. 2020](https://tches.iacr.org/index.php/TCHES/article/view/8546)
* ["RollBack: A New Time-Agnostic Replay Attack Against the Automotive Remote Keyless Entry Systems". Levente Csikor, Hoon Wei Lim and others. Black Hat USA. 2022](https://i.blackhat.com/USA-22/Thursday/US-22-Csikor-Rollback-A-New-Time-Agnostic-Replay-wp.pdf)
* ["Rolling PWN". Kevin2600 and Wesley Li. 2022](https://rollingpwn.github.io/rolling-pwn/)
* ["CVE-2022-27254". NIST National Vulnerability Database. 2022](https://nvd.nist.gov/vuln/detail/CVE-2022-27254)
* ["CVE-2022-37418". NIST National Vulnerability Database. 2022](https://nvd.nist.gov/vuln/detail/CVE-2022-37418)
* ["Vehicle theft equipment to be banned under new government law". UK Home Office. 2025](https://www.gov.uk/government/news/vehicle-theft-equipment-to-be-banned-under-new-government-law)
* ["What is a relay attack (with examples) and how can you prevent them?". Penny Hoelscher. Comparitech. 2019](https://www.comparitech.com/blog/information-security/what-is-relay-attack/)
* "UN Regulation No. 162. Uniform technical prescriptions concerning approval of immobilizers and approval of a vehicle with regard to its immobilizer". UNECE.
