# [OMSP-INTNET-06] Diagnostic protocols

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical, Remote | Stationary |

## Summary

Diagnostic protocols let workshops and manufacturers read faults, change configuration, run routines and reprogram control units. In cars, the most common protocol is Unified Diagnostic Services (UDS, ISO 14229), carried over CAN (ISO-TP, ISO 15765-2) or over Ethernet with Diagnostics over IP (DoIP, ISO 13400). Some vehicles also accept remote diagnostics through the telematics unit.

Diagnostic services are among the most powerful functions of a vehicle, so access to the sensitive ones is protected by the SecurityAccess service (a seed and key challenge) or by the Authentication service introduced in ISO 14229-1:2020, which uses certificates. Weak protection of these services lets an attacker reprogram units, change their configuration or program new keys.

## Test Objectives

* Identify which units answer diagnostic requests and which services and sessions they support.
* Determine whether sensitive services are protected and whether that protection can be bypassed.
* Determine whether diagnostics can be used remotely or while driving.

## How to Test

Diagnostic services can change the configuration of units or make them unusable. Agree with the client which services and routines can be executed and keep a backup of the configuration.

### OMSP-INTNET-06.1 Discovery

Discover the units that answer diagnostic requests on each reachable bus and over DoIP, and the sessions and services they support.

**Expected result.** Only the documented units and services answer, and engineering or development sessions are disabled in production.

### OMSP-INTNET-06.2 Security access

For services protected by SecurityAccess, check the quality of the seed (randomness, repetition), whether the key algorithm or secret is shared between units or models, and whether there is a delay or lockout after failed attempts.

**Expected result.** Seeds are random and long, secrets are unique per unit, and repeated failures cause a lockout. Where available, the Authentication service with certificates is used instead.

### OMSP-INTNET-06.3 Sensitive services

Check which services are reachable without authentication, with special attention to writing data, running routines, reading or writing memory, and requesting a download or upload of software.

**Expected result.** Every service that writes data, runs routines or transfers memory requires successful authentication.

### OMSP-INTNET-06.4 Vehicle state

Check whether diagnostic sessions and sensitive services are accepted while the vehicle is moving.

**Expected result.** Sessions that affect vehicle behavior are refused while the vehicle is moving.

### OMSP-INTNET-06.5 Remote diagnostics

If the vehicle supports remote diagnostics, check who can start them, how they are authorized and which services are available remotely.

**Expected result.** Remote diagnostics require strong authentication of the operator, are logged and only allow a restricted set of services.

## Remediation

* Use the UDS Authentication service with certificates or unique per unit secrets.
* Disable development sessions in production.
* Restrict diagnostics according to the vehicle state and log remote sessions.

## Tools

* [Caring Caribou](https://github.com/CaringCaribou/caringcaribou), a car security exploration tool that discovers diagnostic services.
* [Scapy automotive layers](https://scapy.readthedocs.io/en/latest/layers/automotive.html), which include UDS, ISO-TP and DoIP support.
* [can-utils](https://github.com/linux-can/can-utils), which includes ISO-TP tools.

## References

* "ISO 14229-1:2020 Road vehicles. Unified diagnostic services (UDS). Part 1, Application layer". ISO.
* "ISO 13400-2:2019 Road vehicles. Diagnostic communication over Internet Protocol (DoIP). Part 2, Transport protocol and network layer services". ISO.
* ["Car Hacker's Handbook". Craig Smith. No Starch Press. 2016](https://opengarages.org/handbook/ebook/)
