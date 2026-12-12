# [OMSP-OPCLOSE-02] Radio frequency

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing | Short range | Stationary |

## Summary

Opening doors with a mechanical key was slow and uncomfortable, so manufacturers moved to radio frequency key fobs. Two systems are common today.

* **Remote keyless entry (RKE).** The user presses a button and the key fob sends a command in a UHF band (usually 315 or 433 MHz, depending on the region).
* **Passive keyless entry and start (PKES).** The vehicle sends a low frequency signal (around 125 kHz) that wakes up the key when it is close, and the key answers in UHF. The user only needs to carry the key to open and start the vehicle.

The first systems had no security, and opening a vehicle was as simple as replaying a recorded signal. Rolling codes and challenge response protocols were added later, but logical attacks still appear that open vehicles. Relay attacks against passive keyless entry are behind a large share of vehicle thefts in Europe. In a relay attack, one device is placed near the key (for example, near the front door of the owner's house) and another near the vehicle, and the signals are forwarded between them so that the vehicle believes the key is close.

![OMSP](/images/relaystationattack.png)

The following video, published by West Midlands Police, shows a real theft using this technique.

[![Example](/images/relaystationattackexample.png)](https://www.youtube.com/watch?v=8pffcngJJq0)

In railways this technology is rarely used to open train doors, because safety prevails over convenience.

## Test Objectives

* Identify the key system, its frequencies and its protocol.
* Determine whether captured signals can be reused.
* Determine whether the passive keyless system can be operated when the key is out of its intended range.
* Determine whether the cryptography of the key is adequate.

## How to Test

Transmitting on these bands is regulated. Run every active test inside a shielded enclosure or a Faraday cage, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

### OMSP-OPCLOSE-02.1 Replay

Capture the signal sent by the key fob and transmit it again, immediately and after the key has been used again.

**Expected result.** The vehicle uses rolling codes or challenge response, and replayed signals are rejected.

### OMSP-OPCLOSE-02.2 Code desynchronization

Check whether a code captured while the vehicle did not receive it (for example, out of range) can be used later, and how many codes ahead the receiver accepts.

**Expected result.** The receiver accepts only a small window of future codes, invalidates older codes when a newer one is received and requires resynchronization after anomalies.

### OMSP-OPCLOSE-02.3 Relay of passive keyless entry

With the key outside its nominal range (for example, in another room), check whether a relay test rig in a controlled environment allows the vehicle to be opened and started.

**Expected result.** The system measures distance in a way that cannot be extended by a relay (for example, ultra wideband time of flight, see [OMSP-OPCLOSE-06](./OMSP-OPCLOSE-06.md)), or the key enters a sleep mode when it is not moving.

### OMSP-OPCLOSE-02.4 Cryptography

Review, with the documentation of the supplier, the cipher and key length used by the key and the immobilizer transponder.

**Expected result.** The system uses a modern cipher (for example AES-128) with keys unique per vehicle. Proprietary ciphers with short keys are not used.

## Remediation

* Use rolling codes with strict windows or challenge response for RKE.
* Protect passive keyless entry against relays with distance bounding (UWB) or motion sensors in the key.
* Use standard ciphers with unique keys.

## Tools

* [RTL-SDR](https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/), receive only (500 kHz to 1.75 GHz).
* [YARD Stick One](https://greatscottgadgets.com/yardstickone/), receive and transmit (300 to 348 MHz, 391 to 464 MHz and 782 to 928 MHz), half duplex.
* [HackRF One](https://greatscottgadgets.com/hackrf/), receive and transmit (1 MHz to 6 GHz), half duplex.
* [Universal Radio Hacker](https://github.com/jopohl/urh), to investigate unknown wireless protocols.
* [GNU Radio](https://www.gnuradio.org/), a free software toolkit that provides signal processing blocks to build software defined radios.

![OMSP](/images/gnuradio.png)

Image from gnuradio.org.

## References

* ["Relay Attacks on Passive Keyless Entry and Start Systems in Modern Cars". Aurélien Francillon, Boris Danev and Srdjan Capkun. NDSS. 2011](https://www.ndss-symposium.org/ndss2011/relay-attacks-on-passive-keyless-entry-and-start-systems-in-modern-cars/)
* ["How To Replay RF Signals Using SDR". Black Hills Information Security. 2020](https://www.blackhillsinfosec.com/how-to-replay-rf-signals-using-sdr/)
* ["What is a relay attack (with examples) and how can you prevent them?". Penny Hoelscher. Comparitech. 2019](https://www.comparitech.com/blog/information-security/what-is-relay-attack/)
* ["Rolljam attack. How to hack a car". Gonçalo Nespral. Hackaday. 2019](https://hackaday.io/project/164566-how-to-hack-a-car/details)
