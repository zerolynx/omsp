# [OMSP-CHARGE-01] Vehicle charging interface

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing |
| Attack vector | Physical, Short range |
| Vehicle state | Charging |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

When an electric vehicle is plugged in, the vehicle and the charging point first use the analog control pilot signal defined in IEC 61851-1 to detect the connection and to advertise the maximum current. For basic AC charging this is all the communication there is. For DC charging, and for AC charging with Plug and Charge or bidirectional charging, the two sides then build a digital link over the same control pilot wire with HomePlug Green PHY power line communication (PLC). They pair with the SLAC procedure, the vehicle finds the charging point controller with the SECC Discovery Protocol, and both agree on one of the application protocols offered by the vehicle, DIN SPEC 70121, ISO 15118-2 or ISO 15118-20. The Megawatt Charging System for heavy duty vehicles carries ISO 15118-20 over Ethernet instead of PLC, and the North American SAE J3400 connector (NACS) uses the same communication stack as CCS.

Over this link the vehicle and the charging point exchange the energy requested, the voltage and current limits, the departure time, power and tariff schedules and, with Plug and Charge, the contract certificate that identifies who pays. DIN SPEC 70121 has no transport security and identifies the vehicle only by the MAC address of its communication controller. ISO 15118-2 uses TLS 1.2, which is mandatory only for Plug and Charge, and only the charging point presents a certificate. ISO 15118-20 makes TLS 1.3 with mutual authentication mandatory, so the vehicle also presents its own vehicle certificate, and adds bidirectional power transfer, which lets the vehicle supply energy to a building or to the grid. A measurement study published at USENIX Security 2025 found that only a small minority of the CCS charging points analyzed implemented TLS at all, so vehicles must be designed to meet unauthenticated and even malicious charging points.

The charging inlet is therefore a physical interface of the vehicle that is exposed to every charging point it connects to, including a tampered one, and research has shown that the PLC signal radiates enough energy to be received, or disrupted, from a nearby parking bay. This control evaluates the vehicle side of the communication, usually the electric vehicle communication controller (EVCC), and its relation with the battery management system and the rest of the vehicle network.

The figure shows the main steps of a DC charging session with ISO 15118-20.

```mermaid
sequenceDiagram
    participant EV as Vehicle EVCC
    participant CP as Charging point SECC
    EV->>CP: Control pilot state change, vehicle connected
    EV->>CP: SLAC matching over power line communication
    EV->>CP: SECC discovery request
    CP-->>EV: SECC address and security options
    EV->>CP: TLS 1.3 handshake with mutual authentication
    EV->>CP: Supported application protocols
    CP-->>EV: Selected protocol, ISO 15118-20 or older
    EV->>CP: Authorization with external identification or contract certificate
    EV->>CP: Charge parameters, limits and schedules
    CP-->>EV: Accepted limits and tariff
    EV->>CP: Cable check, precharge and power delivery
    CP-->>EV: Energy transfer until the vehicle or the user stops it
```

![OMSP](../../images/carcharger.jpg)

## Threats

* A malicious or compromised charging point exploits a parsing or state machine flaw in the charging communication controller to execute code in the vehicle.
* The session is downgraded to DIN SPEC 70121 or to a protocol without TLS, exposing identifiers and allowing the session to be manipulated.
* Contract certificates or their private keys are extracted from the vehicle and used to charge at the owner's expense.
* Out of range limits or schedules from the charging point push the battery outside its safe operating window, or discharge it against the user's settings during bidirectional charging.
* The charging interface is used as a bridge to reach the powertrain or other safety relevant networks.
* A nearby attacker eavesdrops on the power line signal to collect vehicle identifiers and session data, or interrupts charging sessions wirelessly.

## Test Objectives

* Identify the charging protocols the vehicle supports and whether it falls back to less secure ones.
* Determine whether communication with the charging point is encrypted and authenticated, and how certificates and keys are handled.
* Determine whether the vehicle validates every value it receives from the charging point and keeps its own limits.
* Determine whether the charging interface can be used to reach other vehicle networks.
* Determine whether bidirectional power transfer respects the limits of the vehicle and of the user.

## Before You Start

* **Access.** A vehicle or a bench with the charging communication controller, the battery management system or a simulation of it, and the inlet harness. Agree in advance whether tests run on a real vehicle or on a hardware in the loop bench.
* **Information.** The supported protocols and versions, the Plug and Charge architecture, the test certificates and trust anchors used by the manufacturer, and the network architecture around the communication controller.
* **Equipment.** A charging point emulator or an open source SECC stack, a HomePlug Green PHY modem able to capture power line traffic, a V2G protocol dissector and a test PKI with V2G, vehicle manufacturer and mobility operator test roots.
* **Safety.** DC charging involves high voltage and high current. Run tests that change electrical parameters with a laboratory power stage or an emulator without real power transfer, under the supervision of a qualified electrician, and never on a public charging point. Interruption tests of the power line link must be carried out with cables in a shielded laboratory.

## How to Test

### OMSP-CHARGE-01.1 Protocol negotiation

**Level.** L2

With a charging point emulator, record the application protocols and versions that the vehicle offers in its supported application protocol request and the authorization methods it supports. Then check how the vehicle reacts when the emulator selects an older protocol, does not offer TLS, or offers ISO 15118-2 when the vehicle supports ISO 15118-20.

**Evidence.** Capture of the negotiation for each scenario, with the protocol selected and whether TLS was used.

**Expected result.** When ISO 15118-20 is supported, TLS 1.3 is used. The vehicle never uses Plug and Charge or sends contract data over a connection without TLS, and a fallback to DIN SPEC 70121 is limited to basic charging and recorded in the vehicle logs.

### OMSP-CHARGE-01.2 Certificate handling

**Level.** L2

Check how the vehicle validates the charging point certificate (trust anchors, chain, validity dates, revocation information and the identity of the charging point), and how contract certificates are requested, installed, updated, stored and deleted. With ISO 15118-20, also check how the vehicle certificate is provisioned and protected. Use certificates from a test PKI, including expired, revoked, self signed and wrongly chained ones.

**Evidence.** Reaction of the vehicle to each test certificate, and a description of the key storage and of the contract certificate lifecycle.

**Expected result.** The vehicle validates the full chain against the V2G roots it trusts, rejects invalid certificates and stops the session, can update its trust anchors through a secure process, and stores private keys in a secure element or an equivalent protected storage from which they cannot be exported.

### OMSP-CHARGE-01.3 Input validation

**Level.** L2

From the emulator, send out of range, malformed or inconsistent parameters, such as current and voltage limits, power schedules, tariff tables and timestamps, EXI documents that do not match the schema, and messages in an unexpected order. Observe how the communication controller and the battery management system react.

**Evidence.** List of malformed inputs sent, the reaction of the vehicle to each one, any crash or restart, and the related log entries.

**Expected result.** The vehicle rejects invalid values, stops the session safely and logs the event. The communication controller does not crash or restart, and the battery management system never exceeds its own limits whatever the charging point requests.

### OMSP-CHARGE-01.4 Segregation from other networks

**Level.** L3

Identify which control unit handles charging communication, which networks it is connected to, and whether data received from the charging point can reach other units, either as messages forwarded by a gateway or through a processor shared with other functions.

**Evidence.** Network diagram around the communication controller and the list of messages or services reachable from the charging interface.

**Expected result.** The charging communication controller is isolated from safety relevant networks by a gateway that only forwards the signals needed for charging.

### OMSP-CHARGE-01.5 Power line link and session robustness

**Level.** L3

In a shielded laboratory, check which information can be read from the power line link outside TLS (for example the MAC address, the EVCC identifier and the SLAC parameters), whether the vehicle pairs with the charging point it is connected to when several charging points are close to each other, and how it behaves when the link is interrupted or degraded during a session.

**Evidence.** Captures of the power line traffic, the data observed outside TLS, and the behavior of the vehicle after each interruption.

**Expected result.** No contract or personal data is sent outside TLS, the vehicle pairs only with the charging point connected to its inlet, and an interrupted session ends safely, with the user informed, and can be restarted without resetting the vehicle.

### OMSP-CHARGE-01.6 Bidirectional power transfer

**Level.** L2

If the vehicle supports bidirectional charging (vehicle to home or vehicle to grid), check from the emulator whether discharge is only allowed in an authenticated ISO 15118-20 session, whether the vehicle enforces its own discharge limits and the minimum state of charge chosen by the user, and whether it rejects schedules that would leave the battery below that level at the departure time.

**Evidence.** Discharge requests sent, the limits applied by the vehicle and the final state of charge in each scenario.

**Expected result.** Discharge is only possible in an authenticated session that the user has enabled, and the vehicle never discharges below the limits set by the battery management system or by the user.

## Remediation

* Support ISO 15118-20 with TLS 1.3, and never allow Plug and Charge or send contract data over unencrypted protocols.
* Validate charging point certificates against the V2G roots, keep the trust store updatable and handle revocation.
* Store contract and vehicle private keys in a secure element.
* Validate every value received from the charging point against the limits of the vehicle, and fuzz the EXI decoder and the protocol state machine during development.
* Separate the charging communication controller from safety relevant networks with a filtering gateway.
* Require the consent of the user and enforce a minimum state of charge for bidirectional charging.

## Tools

* [EVerest](https://github.com/EVerest/EVerest), an open source charging stack hosted by LF Energy, with ISO 15118 and OCPP modules and simulation of vehicles and charging points.
* [iso15118](https://github.com/ecog-io/iso15118), an open source Python implementation of DIN SPEC 70121, ISO 15118-2 and ISO 15118-20 for both the vehicle and the charging point side.
* [dsV2Gshark](https://github.com/dspace-group/dsV2Gshark), a free Wireshark plugin that decodes V2G messages.
* [Wireshark](https://www.wireshark.org/), a protocol analyzer that also decodes HomePlug AV management messages.
* [Open PLC Utils](https://github.com/qca/open-plc-utils), tools to configure and monitor HomePlug Green PHY modems.

## References

* "ISO 15118-20:2022 Road vehicles. Vehicle to grid communication interface. Part 20, 2nd generation network layer and application layer requirements". ISO.
* "ISO 15118-2:2014 Road vehicles. Vehicle-to-Grid Communication Interface. Part 2, Network and application protocol requirements". ISO.
* "IEC 61851-1:2017 Electric vehicle conductive charging system. Part 1, General requirements". IEC.
* ["Losing the Car Keys. Wireless PHY-Layer Insecurity in EV Charging". Richard Baker and Ivan Martinovic. USENIX Security. 2019](https://www.usenix.org/conference/usenixsecurity19/presentation/baker)
* ["Brokenwire. Wireless Disruption of CCS Electric Vehicle Charging". Sebastian Köhler, Richard Baker, Martin Strohmeier and Ivan Martinovic. NDSS. 2023](https://www.ndss-symposium.org/ndss-paper/brokenwire-wireless-disruption-of-ccs-electric-vehicle-charging/)
* ["Current Affairs. A Security Measurement Study of CCS EV Charging Deployments". Marcell Szakály, Sebastian Köhler and Ivan Martinovic. USENIX Security. 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/szakaly)
* ["Commission Delegated Regulation (EU) 2025/656 as regards standards for wireless recharging, electric road system, vehicle-to-grid communication and hydrogen supply". European Union. 2025](https://eur-lex.europa.eu/eli/reg_del/2025/656/oj)
