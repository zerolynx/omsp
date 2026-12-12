# [OMSP-INTNET-06] Diagnostic protocols

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical, Remote |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Financial, Operational |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

Diagnostic protocols let workshops, manufacturers and end of line stations read faults, change the configuration of control units, run routines and reprogram firmware. In cars the most common protocol is Unified Diagnostic Services (UDS, ISO 14229), carried over CAN with ISO-TP (ISO 15765-2) or over Ethernet with Diagnostics over IP (DoIP, ISO 13400). Heavy vehicles add SAE J1939 diagnostics, and many connected vehicles also accept remote diagnostics through the telematics unit and the manufacturer back end.

UDS works in sessions. A unit starts in the default session, where only harmless services are available, and moves to the extended or programming session on request. The most sensitive services (writing data identifiers, running routines, reading or writing memory, downloading software) are protected by the SecurityAccess service, a seed and key challenge, or by the Authentication service added in ISO 14229-1:2020, which uses certificates and proof of possession of a private key. In modern architectures the central gateway usually decides which diagnostic requests reach each domain.

The figure shows a typical protected diagnostic exchange.

```mermaid
sequenceDiagram
    participant T as Diagnostic tester
    participant G as Central gateway
    participant E as Target ECU
    T->>G: Diagnostic session control (extended or programming)
    G->>E: Request forwarded if the gateway policy allows it
    E-->>T: Session started
    T->>E: SecurityAccess request seed, or Authentication with certificate
    E-->>T: Seed or challenge
    T->>E: Key or signed proof of possession
    E-->>T: Access granted, or denied with delay and lockout
    T->>E: Protected service (write data, routine, software download)
```

Diagnostics are among the most powerful functions of a vehicle. Weak protection lets an attacker reprogram units, change safety relevant configuration, program new keys or disable functions, and a single shared secret can expose a whole vehicle family.

## Threats

* Reprogramming or reconfiguration of a control unit by someone who is not an authorized workshop.
* Programming of additional keys or disabling of the immobilizer through diagnostic routines.
* Recovery of a SecurityAccess secret that is shared between units, models or manufacturers.
* Sensitive diagnostic services executed while the vehicle is moving.
* Abuse of remote diagnostics through a compromised back end or operator account.

## Test Objectives

* Identify which units answer diagnostic requests, through which interfaces, and which sessions and services they support.
* Determine whether sensitive services are protected and whether that protection is strong enough.
* Determine whether diagnostics are restricted according to the vehicle state.
* Determine whether remote diagnostics are authorized, restricted and logged.

## Before You Start

* **Access.** OBD connector or bench harness for each bus in scope, DoIP access through the Ethernet diagnostic activation line, and an operator account for remote diagnostics if they are in scope.
* **Information.** List of units and their diagnostic addresses, the diagnostic specification if the client can share it, and the gateway routing policy.
* **Equipment.** CAN or CAN FD interface with ISO-TP support, an automotive Ethernet media converter for DoIP, and a stable power supply for the bench.
* **Safety.** Diagnostic routines can change the configuration of units or make them unusable. Agree in writing which services and routines can be executed, back up the configuration of every unit you touch, and run tests that require a moving vehicle only on a test track or a hardware in the loop bench.

## How to Test

### OMSP-INTNET-06.1 Discovery

**Level.** L1

Discover the units that answer diagnostic requests on each reachable bus and over DoIP, and the sessions and services each one supports in the default session.

**Evidence.** Table of diagnostic addresses, supported sessions and supported services per unit.

**Expected result.** Only the documented units and services answer, and engineering or development sessions are disabled in production.

### OMSP-INTNET-06.2 Security access

**Level.** L2

For services protected by SecurityAccess, check the quality of the seed (length, randomness, repetition across resets), whether the key algorithm or secret is shared between units or models, and whether the unit applies a delay or a lockout after failed attempts. Where the Authentication service is used, check that certificates are validated against the manufacturer trust anchor and that revoked or expired certificates are refused.

**Evidence.** Sample of seeds collected across resets, behavior after consecutive failed attempts, and the certificate validation results.

**Expected result.** Seeds are long and unpredictable, secrets are unique per unit or derived per unit, repeated failures cause a delay and a lockout, and the Authentication service with certificates is used where the platform supports it.

### OMSP-INTNET-06.3 Sensitive services

**Level.** L2

Check which services can be reached without successful authentication, with special attention to writing data identifiers, running routines, reading or writing memory by address, and requesting a software download or upload.

**Evidence.** Matrix of services and the authentication state in which each one is accepted.

**Expected result.** Every service that writes data, runs routines, accesses memory or transfers software requires successful authentication with the right privilege level.

### OMSP-INTNET-06.4 Vehicle state

**Level.** L2

Check whether diagnostic sessions and sensitive services are accepted while the vehicle is moving, while the engine or traction is active, and while the vehicle is charging.

**Evidence.** Responses of each unit to session and service requests in each vehicle state.

**Expected result.** Sessions and services that can affect vehicle behavior are refused unless the vehicle is in a safe state, for example stationary with the parking brake applied.

### OMSP-INTNET-06.5 Remote diagnostics

**Level.** L2

If the vehicle supports remote diagnostics, check who can start them, how the operator and the request are authorized, which services are available remotely and whether the driver is informed.

**Evidence.** Description of the remote diagnostic flow, the list of services available remotely and the log entries generated by a test session.

**Expected result.** Remote diagnostics require strong authentication of the operator, are limited to a restricted set of read only or low risk services, are logged, and cannot change safety relevant configuration while the vehicle is in use.

### OMSP-INTNET-06.6 Gateway filtering of diagnostics

**Level.** L2

From each external interface (OBD connector, DoIP, telematics unit, infotainment), check which diagnostic requests the central gateway forwards to each domain, and whether the gateway itself requires authentication before opening diagnostic access to the powertrain, chassis and body domains.

**Evidence.** Gateway forwarding matrix per interface and per target domain.

**Expected result.** The gateway only forwards the diagnostic traffic allowed by its policy, and access to safety relevant domains requires authentication at the gateway.

## Remediation

* Use the UDS Authentication service with certificates, or SecurityAccess with secrets that are unique per unit and stored in a hardware security module.
* Apply delays and lockouts after failed authentication attempts.
* Disable development and engineering sessions in production firmware.
* Restrict diagnostic sessions and services according to the vehicle state.
* Enforce a diagnostic policy at the central gateway and log every remote diagnostic session.

## Tools

* [Caring Caribou](https://github.com/CaringCaribou/caringcaribou), a car security exploration tool that discovers diagnostic services.
* [Scapy automotive layers](https://scapy.readthedocs.io/en/latest/layers/automotive.html), which include UDS, ISO-TP and DoIP support.
* [can-utils](https://github.com/linux-can/can-utils), the Linux CAN utilities, which include ISO-TP tools.

## References

* "ISO 14229-1:2020 Road vehicles. Unified diagnostic services (UDS). Part 1, Application layer". ISO.
* "ISO 13400-2:2019 Road vehicles. Diagnostic communication over Internet Protocol (DoIP). Part 2, Transport protocol and network layer services". ISO.
* ["Car Hacker's Handbook". Craig Smith. No Starch Press. 2016](https://opengarages.org/handbook/ebook/)
* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
