# OMSP 3.0 Checklist

This checklist lists every OMSP control and test case. Copy it into your working notes, mark the test cases that are in scope and record the result of each one with the versioned identifier used in the report, for example `OMSP-v3-INTNET-06.2`.

Level values are **L1** (Essential), **L2** (Standard) and **L3** (Advanced), as defined in the [methodology](./Methodology.md#assessment-levels). Result values are **Pass**, **Fail**, **N/A** (not applicable) and **NT** (not tested).

## [OMSP-BUSLOGIC] Business Logic

### [OMSP-BUSLOGIC-01] Unexpected behavior

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Short range, Remote. Vehicle state Stationary, In motion, Charging. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.4, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-BUSLOGIC-01.1](./Business_Logic/OMSP-BUSLOGIC-01.md) | L1 | Unexpected device classes | | | |
| [OMSP-BUSLOGIC-01.2](./Business_Logic/OMSP-BUSLOGIC-01.md) | L2 | State dependent functions | | | |
| [OMSP-BUSLOGIC-01.3](./Business_Logic/OMSP-BUSLOGIC-01.md) | L2 | Order and timing of operations | | | |
| [OMSP-BUSLOGIC-01.4](./Business_Logic/OMSP-BUSLOGIC-01.md) | L2 | Limits and safety thresholds | | | |
| [OMSP-BUSLOGIC-01.5](./Business_Logic/OMSP-BUSLOGIC-01.md) | L2 | Conflicting commands from several channels | | | |
| [OMSP-BUSLOGIC-01.6](./Business_Logic/OMSP-BUSLOGIC-01.md) | L2 | Behavior after power loss or reset | | | |

### [OMSP-BUSLOGIC-02] Features on demand and subscriptions

Applies to Connected cars, Car sharing. Attack vector Physical, Remote. Vehicle state Stationary, In motion. Typical impact Safety, Financial, Operational, Privacy. UN R155 Annex 5 4.3.1, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-BUSLOGIC-02.1](./Business_Logic/OMSP-BUSLOGIC-02.md) | L3 | Entitlement storage | | | |
| [OMSP-BUSLOGIC-02.2](./Business_Logic/OMSP-BUSLOGIC-02.md) | L1 | Subscription lifecycle | | | |
| [OMSP-BUSLOGIC-02.3](./Business_Logic/OMSP-BUSLOGIC-02.md) | L2 | Transfer and change of ownership | | | |
| [OMSP-BUSLOGIC-02.4](./Business_Logic/OMSP-BUSLOGIC-02.md) | L2 | Purchase flow | | | |
| [OMSP-BUSLOGIC-02.5](./Business_Logic/OMSP-BUSLOGIC-02.md) | L2 | Activation through diagnostics or coding | | | |
| [OMSP-BUSLOGIC-02.6](./Business_Logic/OMSP-BUSLOGIC-02.md) | L2 | Activation and expiry while driving | | | |

## [OMSP-SHARE] Car Sharing Systems

### [OMSP-SHARE-01] Car sharing kits and on board units

Applies to Car sharing. Attack vector Physical, Short range, Remote. Vehicle state Stationary, In motion. Typical impact Safety, Financial, Operational, Privacy. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-SHARE-01.1](./Car_Sharing_Systems/OMSP-SHARE-01.md) | L1 | Physical key and immobilizer | | | |
| [OMSP-SHARE-01.2](./Car_Sharing_Systems/OMSP-SHARE-01.md) | L2 | User card and NFC reader | | | |
| [OMSP-SHARE-01.3](./Car_Sharing_Systems/OMSP-SHARE-01.md) | L2 | Bluetooth channel between the phone and the kit | | | |
| [OMSP-SHARE-01.4](./Car_Sharing_Systems/OMSP-SHARE-01.md) | L3 | Interface between the kit and the vehicle | | | |
| [OMSP-SHARE-01.5](./Car_Sharing_Systems/OMSP-SHARE-01.md) | L2 | Loss of connectivity | | | |
| [OMSP-SHARE-01.6](./Car_Sharing_Systems/OMSP-SHARE-01.md) | L3 | Kit firmware and debug interfaces | | | |
| [OMSP-SHARE-01.7](./Car_Sharing_Systems/OMSP-SHARE-01.md) | L2 | Remote immobilization and vehicle state | | | |

### [OMSP-SHARE-02] Fleet management platform

Applies to Car sharing. Attack vector Remote. Vehicle state Stationary, In motion, Not applicable. Typical impact Safety, Financial, Operational, Privacy. UN R155 Annex 5 4.3.1, 4.3.4, 4.3.5.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-SHARE-02.1](./Car_Sharing_Systems/OMSP-SHARE-02.md) | L1 | User API authorization | | | |
| [OMSP-SHARE-02.2](./Car_Sharing_Systems/OMSP-SHARE-02.md) | L2 | Operator panel | | | |
| [OMSP-SHARE-02.3](./Car_Sharing_Systems/OMSP-SHARE-02.md) | L2 | Platform to vehicle channel | | | |
| [OMSP-SHARE-02.4](./Car_Sharing_Systems/OMSP-SHARE-02.md) | L1 | Rental business rules | | | |
| [OMSP-SHARE-02.5](./Car_Sharing_Systems/OMSP-SHARE-02.md) | L2 | Fleet wide commands | | | |
| [OMSP-SHARE-02.6](./Car_Sharing_Systems/OMSP-SHARE-02.md) | L2 | Location and trip data protection | | | |

## [OMSP-CHARGE] Chargers

### [OMSP-CHARGE-01] Vehicle charging interface

Applies to Cars, Connected cars, Car sharing. Attack vector Physical, Short range. Vehicle state Charging. Typical impact Safety, Financial, Operational, Privacy. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-CHARGE-01.1](./Chargers/OMSP-CHARGE-01.md) | L2 | Protocol negotiation | | | |
| [OMSP-CHARGE-01.2](./Chargers/OMSP-CHARGE-01.md) | L2 | Certificate handling | | | |
| [OMSP-CHARGE-01.3](./Chargers/OMSP-CHARGE-01.md) | L2 | Input validation | | | |
| [OMSP-CHARGE-01.4](./Chargers/OMSP-CHARGE-01.md) | L3 | Segregation from other networks | | | |
| [OMSP-CHARGE-01.5](./Chargers/OMSP-CHARGE-01.md) | L3 | Power line link and session robustness | | | |
| [OMSP-CHARGE-01.6](./Chargers/OMSP-CHARGE-01.md) | L2 | Bidirectional power transfer | | | |

### [OMSP-CHARGE-02] Charging points

Applies to Charging infrastructure. Attack vector Physical, Short range, Remote. Vehicle state Charging, Not applicable. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-CHARGE-02.1](./Chargers/OMSP-CHARGE-02.md) | L2 | Physical security | | | |
| [OMSP-CHARGE-02.2](./Chargers/OMSP-CHARGE-02.md) | L2 | Local management interfaces | | | |
| [OMSP-CHARGE-02.3](./Chargers/OMSP-CHARGE-02.md) | L2 | Communication with the back end | | | |
| [OMSP-CHARGE-02.4](./Chargers/OMSP-CHARGE-02.md) | L1 | Internet exposure | | | |
| [OMSP-CHARGE-02.5](./Chargers/OMSP-CHARGE-02.md) | L3 | Firmware and updates | | | |
| [OMSP-CHARGE-02.6](./Chargers/OMSP-CHARGE-02.md) | L3 | Electrical safety functions | | | |
| [OMSP-CHARGE-02.7](./Chargers/OMSP-CHARGE-02.md) | L2 | Payment terminal and ad hoc charging | | | |
| [OMSP-CHARGE-02.8](./Chargers/OMSP-CHARGE-02.md) | L2 | Local energy management interfaces | | | |

### [OMSP-CHARGE-03] Identification cards and tokens

Applies to Charging infrastructure. Attack vector Physical, Short range. Vehicle state Charging. Typical impact Financial, Privacy. UN R155 Annex 5 4.3.1, 4.3.4, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-CHARGE-03.1](./Chargers/OMSP-CHARGE-03.md) | L1 | Card technology | | | |
| [OMSP-CHARGE-03.2](./Chargers/OMSP-CHARGE-03.md) | L2 | Cloning and emulation | | | |
| [OMSP-CHARGE-03.3](./Chargers/OMSP-CHARGE-03.md) | L2 | Offline authorization | | | |
| [OMSP-CHARGE-03.4](./Chargers/OMSP-CHARGE-03.md) | L2 | Vehicle identifier based authorization | | | |
| [OMSP-CHARGE-03.5](./Chargers/OMSP-CHARGE-03.md) | L1 | QR codes and ad hoc payment pages | | | |

### [OMSP-CHARGE-04] Mobile charging apps

Applies to Charging infrastructure. Attack vector Short range, Remote. Vehicle state Charging, Not applicable. Typical impact Safety, Financial, Operational, Privacy. UN R155 Annex 5 4.3.1, 4.3.4, 4.3.5.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-CHARGE-04.1](./Chargers/OMSP-CHARGE-04.md) | L2 | Mobile application | | | |
| [OMSP-CHARGE-04.2](./Chargers/OMSP-CHARGE-04.md) | L1 | API authorization | | | |
| [OMSP-CHARGE-04.3](./Chargers/OMSP-CHARGE-04.md) | L2 | Local pairing of home chargers | | | |
| [OMSP-CHARGE-04.4](./Chargers/OMSP-CHARGE-04.md) | L2 | Remote control of home chargers | | | |

### [OMSP-CHARGE-05] Charging back end and roaming

Applies to Charging infrastructure. Attack vector Remote. Vehicle state Charging, Not applicable. Typical impact Financial, Operational, Privacy. UN R155 Annex 5 4.3.1, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-CHARGE-05.1](./Chargers/OMSP-CHARGE-05.md) | L2 | Charging point authentication | | | |
| [OMSP-CHARGE-05.2](./Chargers/OMSP-CHARGE-05.md) | L2 | Mass operations | | | |
| [OMSP-CHARGE-05.3](./Chargers/OMSP-CHARGE-05.md) | L2 | Roaming interfaces | | | |
| [OMSP-CHARGE-05.4](./Chargers/OMSP-CHARGE-05.md) | L2 | Plug and Charge certificates | | | |
| [OMSP-CHARGE-05.5](./Chargers/OMSP-CHARGE-05.md) | L2 | OCPP message handling | | | |
| [OMSP-CHARGE-05.6](./Chargers/OMSP-CHARGE-05.md) | L2 | Smart charging and grid signals | | | |

## [OMSP-CONTROL] Control Core

### [OMSP-CONTROL-01] Distributed control core

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Remote. Vehicle state Stationary. Typical impact Safety, Operational, Privacy. UN R155 Annex 5 4.3.2, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-CONTROL-01.1](./Control_Center/OMSP-CONTROL-01.md) | L2 | Inventory | | | |
| [OMSP-CONTROL-01.2](./Control_Center/OMSP-CONTROL-01.md) | L2 | Exposed services | | | |
| [OMSP-CONTROL-01.3](./Control_Center/OMSP-CONTROL-01.md) | L3 | Privilege separation inside the unit | | | |
| [OMSP-CONTROL-01.4](./Control_Center/OMSP-CONTROL-01.md) | L2 | Lateral movement | | | |
| [OMSP-CONTROL-01.5](./Control_Center/OMSP-CONTROL-01.md) | L2 | Known vulnerabilities in software components | | | |
| [OMSP-CONTROL-01.6](./Control_Center/OMSP-CONTROL-01.md) | L3 | Exploit mitigations | | | |

### [OMSP-CONTROL-02] Centralized control core

Applies to Connected cars, Car sharing. Attack vector Physical, Remote. Vehicle state Stationary. Typical impact Safety, Operational, Privacy. UN R155 Annex 5 4.3.5, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-CONTROL-02.1](./Control_Center/OMSP-CONTROL-02.md) | L2 | Exposed services | | | |
| [OMSP-CONTROL-02.2](./Control_Center/OMSP-CONTROL-02.md) | L3 | Workload separation | | | |
| [OMSP-CONTROL-02.3](./Control_Center/OMSP-CONTROL-02.md) | L2 | Privilege escalation | | | |
| [OMSP-CONTROL-02.4](./Control_Center/OMSP-CONTROL-02.md) | L3 | Shared resource exhaustion | | | |
| [OMSP-CONTROL-02.5](./Control_Center/OMSP-CONTROL-02.md) | L2 | Communication between workloads | | | |

### [OMSP-CONTROL-03] Debug interfaces and firmware protection

Applies to Cars, Connected cars, Car sharing, Trains, Charging infrastructure. Attack vector Physical. Vehicle state Stationary. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.3, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-CONTROL-03.1](./Control_Center/OMSP-CONTROL-03.md) | L3 | Debug interfaces | | | |
| [OMSP-CONTROL-03.2](./Control_Center/OMSP-CONTROL-03.md) | L3 | Firmware extraction | | | |
| [OMSP-CONTROL-03.3](./Control_Center/OMSP-CONTROL-03.md) | L3 | Secure boot | | | |
| [OMSP-CONTROL-03.4](./Control_Center/OMSP-CONTROL-03.md) | L3 | Key management | | | |
| [OMSP-CONTROL-03.5](./Control_Center/OMSP-CONTROL-03.md) | L3 | Fault injection resistance | | | |
| [OMSP-CONTROL-03.6](./Control_Center/OMSP-CONTROL-03.md) | L3 | Debug unlock through software | | | |

## [OMSP-IFACE] Driving Interface

### [OMSP-IFACE-01] Physical interfaces

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary, In motion. Typical impact Safety, Operational. UN R155 Annex 5 4.3.2, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-IFACE-01.1](./Driving_Interface/OMSP-IFACE-01.md) | L2 | Signal path | | | |
| [OMSP-IFACE-01.2](./Driving_Interface/OMSP-IFACE-01.md) | L1 | Combinations and sequences | | | |
| [OMSP-IFACE-01.3](./Driving_Interface/OMSP-IFACE-01.md) | L2 | Spoofed control messages | | | |
| [OMSP-IFACE-01.4](./Driving_Interface/OMSP-IFACE-01.md) | L2 | Replay of control messages | | | |
| [OMSP-IFACE-01.5](./Driving_Interface/OMSP-IFACE-01.md) | L2 | Loss and corruption of control signals | | | |
| [OMSP-IFACE-01.6](./Driving_Interface/OMSP-IFACE-01.md) | L1 | Fallback and emergency controls | | | |

### [OMSP-IFACE-02] Touchscreens

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary, In motion. Typical impact Safety, Operational, Privacy. UN R155 Annex 5 4.3.4, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-IFACE-02.1](./Driving_Interface/OMSP-IFACE-02.md) | L1 | Protection of write operations | | | |
| [OMSP-IFACE-02.2](./Driving_Interface/OMSP-IFACE-02.md) | L1 | Protection of critical operations | | | |
| [OMSP-IFACE-02.3](./Driving_Interface/OMSP-IFACE-02.md) | L1 | Hidden menus | | | |
| [OMSP-IFACE-02.4](./Driving_Interface/OMSP-IFACE-02.md) | L2 | Enforcement outside the HMI | | | |
| [OMSP-IFACE-02.5](./Driving_Interface/OMSP-IFACE-02.md) | L1 | Profiles and restricted modes | | | |

## [OMSP-EXTNET] External Network

### [OMSP-EXTNET-01] Cellular connection

Applies to Connected cars, Car sharing, Trains. Attack vector Short range, Remote. Vehicle state Stationary, In motion. Typical impact Safety, Financial, Operational, Privacy. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-EXTNET-01.1](./External_Network/OMSP-EXTNET-01.md) | L3 | Network downgrade | | | |
| [OMSP-EXTNET-01.2](./External_Network/OMSP-EXTNET-01.md) | L2 | Exposure on the cellular network | | | |
| [OMSP-EXTNET-01.3](./External_Network/OMSP-EXTNET-01.md) | L2 | SMS and wake up messages | | | |
| [OMSP-EXTNET-01.4](./External_Network/OMSP-EXTNET-01.md) | L3 | Identity and SIM protection | | | |
| [OMSP-EXTNET-01.5](./External_Network/OMSP-EXTNET-01.md) | L2 | eSIM profile management | | | |
| [OMSP-EXTNET-01.6](./External_Network/OMSP-EXTNET-01.md) | L2 | Modem software and isolation | | | |

### [OMSP-EXTNET-02] Remote control apps

Applies to Connected cars, Car sharing. Attack vector Remote. Vehicle state Stationary. Typical impact Financial, Operational, Privacy. UN R155 Annex 5 4.3.1, 4.3.4, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-EXTNET-02.1](./External_Network/OMSP-EXTNET-02.md) | L1 | Mobile application | | | |
| [OMSP-EXTNET-02.2](./External_Network/OMSP-EXTNET-02.md) | L2 | Vehicle linking | | | |
| [OMSP-EXTNET-02.3](./External_Network/OMSP-EXTNET-02.md) | L2 | Command authorization | | | |
| [OMSP-EXTNET-02.4](./External_Network/OMSP-EXTNET-02.md) | L2 | Secondary users and change of ownership | | | |
| [OMSP-EXTNET-02.5](./External_Network/OMSP-EXTNET-02.md) | L1 | Authentication and session management | | | |
| [OMSP-EXTNET-02.6](./External_Network/OMSP-EXTNET-02.md) | L2 | Third party integrations | | | |

### [OMSP-EXTNET-03] Wireless

Applies to Connected cars, Car sharing, Trains. Attack vector Short range. Vehicle state Stationary. Typical impact Operational, Privacy. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-EXTNET-03.1](./External_Network/OMSP-EXTNET-03.md) | L2 | Saved networks and auto join | | | |
| [OMSP-EXTNET-03.2](./External_Network/OMSP-EXTNET-03.md) | L2 | Network impersonation | | | |
| [OMSP-EXTNET-03.3](./External_Network/OMSP-EXTNET-03.md) | L2 | Services over Wi-Fi | | | |
| [OMSP-EXTNET-03.4](./External_Network/OMSP-EXTNET-03.md) | L2 | Wireless stack | | | |
| [OMSP-EXTNET-03.5](./External_Network/OMSP-EXTNET-03.md) | L1 | Probe requests and identifiers | | | |
| [OMSP-EXTNET-03.6](./External_Network/OMSP-EXTNET-03.md) | L2 | Supported security modes | | | |

### [OMSP-EXTNET-04] Telematics back end and APIs

Applies to Connected cars, Car sharing, Trains. Attack vector Remote. Vehicle state Not applicable. Typical impact Safety, Financial, Operational, Privacy. UN R155 Annex 5 4.3.1, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-EXTNET-04.1](./External_Network/OMSP-EXTNET-04.md) | L2 | API inventory | | | |
| [OMSP-EXTNET-04.2](./External_Network/OMSP-EXTNET-04.md) | L2 | Object level authorization | | | |
| [OMSP-EXTNET-04.3](./External_Network/OMSP-EXTNET-04.md) | L2 | Dealer, fleet and partner portals | | | |
| [OMSP-EXTNET-04.4](./External_Network/OMSP-EXTNET-04.md) | L2 | Vehicle to back end authentication | | | |
| [OMSP-EXTNET-04.5](./External_Network/OMSP-EXTNET-04.md) | L2 | Data minimization | | | |
| [OMSP-EXTNET-04.6](./External_Network/OMSP-EXTNET-04.md) | L2 | Vehicle message broker authorization | | | |
| [OMSP-EXTNET-04.7](./External_Network/OMSP-EXTNET-04.md) | L2 | Rate limiting and abuse detection | | | |
| [OMSP-EXTNET-04.8](./External_Network/OMSP-EXTNET-04.md) | L2 | Third party data sharing | | | |

### [OMSP-EXTNET-05] Over the air updates

Applies to Connected cars, Car sharing, Trains. Attack vector Physical, Remote, Supply chain. Vehicle state Stationary. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.1, 4.3.3, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-EXTNET-05.1](./External_Network/OMSP-EXTNET-05.md) | L2 | Update channel | | | |
| [OMSP-EXTNET-05.2](./External_Network/OMSP-EXTNET-05.md) | L2 | Package signature | | | |
| [OMSP-EXTNET-05.3](./External_Network/OMSP-EXTNET-05.md) | L2 | Rollback protection | | | |
| [OMSP-EXTNET-05.4](./External_Network/OMSP-EXTNET-05.md) | L2 | Interrupted updates | | | |
| [OMSP-EXTNET-05.5](./External_Network/OMSP-EXTNET-05.md) | L2 | Installation conditions | | | |
| [OMSP-EXTNET-05.6](./External_Network/OMSP-EXTNET-05.md) | L2 | Software version reporting | | | |
| [OMSP-EXTNET-05.7](./External_Network/OMSP-EXTNET-05.md) | L3 | Update key management | | | |
| [OMSP-EXTNET-05.8](./External_Network/OMSP-EXTNET-05.md) | L2 | Alternative update paths | | | |

### [OMSP-EXTNET-06] V2X communications

Applies to Connected cars, Trains. Attack vector Short range. Vehicle state Stationary, In motion. Typical impact Safety, Operational, Privacy. UN R155 Annex 5 4.3.2, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-EXTNET-06.1](./External_Network/OMSP-EXTNET-06.md) | L3 | Signature validation | | | |
| [OMSP-EXTNET-06.2](./External_Network/OMSP-EXTNET-06.md) | L3 | Plausibility checks | | | |
| [OMSP-EXTNET-06.3](./External_Network/OMSP-EXTNET-06.md) | L2 | Pseudonym change | | | |
| [OMSP-EXTNET-06.4](./External_Network/OMSP-EXTNET-06.md) | L2 | Isolation | | | |
| [OMSP-EXTNET-06.5](./External_Network/OMSP-EXTNET-06.md) | L2 | Credential and trust list management | | | |
| [OMSP-EXTNET-06.6](./External_Network/OMSP-EXTNET-06.md) | L3 | Message flooding | | | |

## [OMSP-INFO] Infotainment

### [OMSP-INFO-01] Applications

Applies to Connected cars, Car sharing, Trains. Attack vector Physical, Short range, Remote. Vehicle state Stationary, In motion. Typical impact Safety, Operational, Privacy. UN R155 Annex 5 4.3.4, 4.3.5, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INFO-01.1](./Infotainment/OMSP-INFO-01.md) | L1 | Application sources | | | |
| [OMSP-INFO-01.2](./Infotainment/OMSP-INFO-01.md) | L2 | Sandbox | | | |
| [OMSP-INFO-01.3](./Infotainment/OMSP-INFO-01.md) | L2 | Least privilege | | | |
| [OMSP-INFO-01.4](./Infotainment/OMSP-INFO-01.md) | L1 | Escapes | | | |
| [OMSP-INFO-01.5](./Infotainment/OMSP-INFO-01.md) | L1 | Denial of service | | | |
| [OMSP-INFO-01.6](./Infotainment/OMSP-INFO-01.md) | L2 | Phone projection | | | |
| [OMSP-INFO-01.7](./Infotainment/OMSP-INFO-01.md) | L2 | Exposed system interfaces | | | |

### [OMSP-INFO-02] Driving information

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Short range. Vehicle state In motion. Typical impact Safety, Operational. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INFO-02.1](./Infotainment/OMSP-INFO-02.md) | L2 | Information sources | | | |
| [OMSP-INFO-02.2](./Infotainment/OMSP-INFO-02.md) | L3 | Manipulation of external inputs | | | |
| [OMSP-INFO-02.3](./Infotainment/OMSP-INFO-02.md) | L2 | Manipulation of internal messages | | | |
| [OMSP-INFO-02.4](./Infotainment/OMSP-INFO-02.md) | L2 | Degraded and unavailable information | | | |
| [OMSP-INFO-02.5](./Infotainment/OMSP-INFO-02.md) | L3 | Separation of cluster and infotainment | | | |

### [OMSP-INFO-03] GNSS navigation

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range, Remote. Vehicle state Stationary, In motion. Typical impact Safety, Financial, Operational, Privacy. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INFO-03.1](./Infotainment/OMSP-INFO-03.md) | L2 | Dependent functions | | | |
| [OMSP-INFO-03.2](./Infotainment/OMSP-INFO-03.md) | L3 | Spoofing detection | | | |
| [OMSP-INFO-03.3](./Infotainment/OMSP-INFO-03.md) | L3 | Malformed data | | | |
| [OMSP-INFO-03.4](./Infotainment/OMSP-INFO-03.md) | L2 | Dynamic content and destinations | | | |
| [OMSP-INFO-03.5](./Infotainment/OMSP-INFO-03.md) | L3 | Time integrity | | | |
| [OMSP-INFO-03.6](./Infotainment/OMSP-INFO-03.md) | L2 | Loss of signal | | | |

### [OMSP-INFO-04] Screen

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary. Typical impact Operational, Privacy. UN R155 Annex 5 4.3.5, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INFO-04.1](./Infotainment/OMSP-INFO-04.md) | L1 | Buttons | | | |
| [OMSP-INFO-04.2](./Infotainment/OMSP-INFO-04.md) | L1 | Edges and gestures | | | |
| [OMSP-INFO-04.3](./Infotainment/OMSP-INFO-04.md) | L1 | Keyboards | | | |
| [OMSP-INFO-04.4](./Infotainment/OMSP-INFO-04.md) | L2 | Connectors and boot | | | |
| [OMSP-INFO-04.5](./Infotainment/OMSP-INFO-04.md) | L2 | Passenger screen isolation | | | |
| [OMSP-INFO-04.6](./Infotainment/OMSP-INFO-04.md) | L1 | Recovery after errors and updates | | | |

### [OMSP-INFO-05] Web browser

Applies to Connected cars, Car sharing, Trains. Attack vector Physical, Remote. Vehicle state Stationary. Typical impact Operational, Privacy. UN R155 Annex 5 4.3.4, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INFO-05.1](./Infotainment/OMSP-INFO-05.md) | L1 | Browser version | | | |
| [OMSP-INFO-05.2](./Infotainment/OMSP-INFO-05.md) | L1 | Internal settings pages | | | |
| [OMSP-INFO-05.3](./Infotainment/OMSP-INFO-05.md) | L1 | Access to local resources | | | |
| [OMSP-INFO-05.4](./Infotainment/OMSP-INFO-05.md) | L1 | Extensions and downloads | | | |
| [OMSP-INFO-05.5](./Infotainment/OMSP-INFO-05.md) | L2 | Process isolation | | | |
| [OMSP-INFO-05.6](./Infotainment/OMSP-INFO-05.md) | L2 | Embedded web views | | | |
| [OMSP-INFO-05.7](./Infotainment/OMSP-INFO-05.md) | L1 | Browsing data of previous users | | | |

### [OMSP-INFO-06] Personal data in the vehicle

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Remote. Vehicle state Stationary. Typical impact Privacy. UN R155 Annex 5 4.3.1, 4.3.4, 4.3.6.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INFO-06.1](./Infotainment/OMSP-INFO-06.md) | L2 | Data inventory | | | |
| [OMSP-INFO-06.2](./Infotainment/OMSP-INFO-06.md) | L1 | Access by later users | | | |
| [OMSP-INFO-06.3](./Infotainment/OMSP-INFO-06.md) | L3 | Encryption at rest | | | |
| [OMSP-INFO-06.4](./Infotainment/OMSP-INFO-06.md) | L2 | Factory reset | | | |
| [OMSP-INFO-06.5](./Infotainment/OMSP-INFO-06.md) | L2 | Data sent to the back end | | | |
| [OMSP-INFO-06.6](./Infotainment/OMSP-INFO-06.md) | L2 | Data access and sharing requests | | | |
| [OMSP-INFO-06.7](./Infotainment/OMSP-INFO-06.md) | L2 | In-cabin cameras and microphones | | | |

## [OMSP-INTNET] Internal Network

### [OMSP-INTNET-01] Physical access to network

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INTNET-01.1](./Internal_Network/OMSP-INTNET-01.md) | L2 | Access points inventory | | | |
| [OMSP-INTNET-01.2](./Internal_Network/OMSP-INTNET-01.md) | L2 | Reachable networks | | | |
| [OMSP-INTNET-01.3](./Internal_Network/OMSP-INTNET-01.md) | L2 | Tamper detection | | | |
| [OMSP-INTNET-01.4](./Internal_Network/OMSP-INTNET-01.md) | L1 | Diagnostic connector exposure | | | |
| [OMSP-INTNET-01.5](./Internal_Network/OMSP-INTNET-01.md) | L1 | Physical protection of equipment and connectors | | | |

### [OMSP-INTNET-02] Base network and CAN bus

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary, In motion. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.2, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INTNET-02.1](./Internal_Network/OMSP-INTNET-02.md) | L2 | Passive monitoring | | | |
| [OMSP-INTNET-02.2](./Internal_Network/OMSP-INTNET-02.md) | L2 | Replay | | | |
| [OMSP-INTNET-02.3](./Internal_Network/OMSP-INTNET-02.md) | L2 | Spoofing | | | |
| [OMSP-INTNET-02.4](./Internal_Network/OMSP-INTNET-02.md) | L2 | Gateway filtering | | | |
| [OMSP-INTNET-02.5](./Internal_Network/OMSP-INTNET-02.md) | L2 | Denial of service | | | |
| [OMSP-INTNET-02.6](./Internal_Network/OMSP-INTNET-02.md) | L2 | Intrusion detection | | | |
| [OMSP-INTNET-02.7](./Internal_Network/OMSP-INTNET-02.md) | L3 | Secure onboard communication design | | | |

### [OMSP-INTNET-03] Guest Wi-Fi network

Applies to Connected cars, Car sharing, Trains. Attack vector Short range. Vehicle state Stationary, In motion. Typical impact Safety, Operational, Privacy. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INTNET-03.1](./Internal_Network/OMSP-INTNET-03.md) | L1 | Password and protocol | | | |
| [OMSP-INTNET-03.2](./Internal_Network/OMSP-INTNET-03.md) | L1 | Segmentation | | | |
| [OMSP-INTNET-03.3](./Internal_Network/OMSP-INTNET-03.md) | L1 | Client isolation | | | |
| [OMSP-INTNET-03.4](./Internal_Network/OMSP-INTNET-03.md) | L1 | Access point services | | | |
| [OMSP-INTNET-03.5](./Internal_Network/OMSP-INTNET-03.md) | L2 | Vehicle as a Wi-Fi client | | | |

### [OMSP-INTNET-04] Bluetooth

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range. Vehicle state Stationary, In motion. Typical impact Safety, Operational, Privacy. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INTNET-04.1](./Internal_Network/OMSP-INTNET-04.md) | L1 | Discoverability and pairing | | | |
| [OMSP-INTNET-04.2](./Internal_Network/OMSP-INTNET-04.md) | L1 | Profiles and services | | | |
| [OMSP-INTNET-04.3](./Internal_Network/OMSP-INTNET-04.md) | L2 | Stack version and robustness | | | |
| [OMSP-INTNET-04.4](./Internal_Network/OMSP-INTNET-04.md) | L3 | Wireless sensors | | | |
| [OMSP-INTNET-04.5](./Internal_Network/OMSP-INTNET-04.md) | L1 | Personal data after unpairing | | | |
| [OMSP-INTNET-04.6](./Internal_Network/OMSP-INTNET-04.md) | L3 | Isolation of the Bluetooth stack | | | |

### [OMSP-INTNET-05] Network electronics

Applies to Cars, Connected cars, Trains. Attack vector Physical. Vehicle state Stationary. Typical impact Safety, Operational. UN R155 Annex 5 4.3.2, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INTNET-05.1](./Internal_Network/OMSP-INTNET-05.md) | L2 | Management interfaces | | | |
| [OMSP-INTNET-05.2](./Internal_Network/OMSP-INTNET-05.md) | L1 | Unused ports | | | |
| [OMSP-INTNET-05.3](./Internal_Network/OMSP-INTNET-05.md) | L2 | Device admission | | | |
| [OMSP-INTNET-05.4](./Internal_Network/OMSP-INTNET-05.md) | L2 | Segmentation | | | |
| [OMSP-INTNET-05.5](./Internal_Network/OMSP-INTNET-05.md) | L2 | Firmware and secure update | | | |
| [OMSP-INTNET-05.6](./Internal_Network/OMSP-INTNET-05.md) | L2 | Loop and storm protection | | | |

### [OMSP-INTNET-06] Diagnostic protocols

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Remote. Vehicle state Stationary, In motion. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INTNET-06.1](./Internal_Network/OMSP-INTNET-06.md) | L1 | Discovery | | | |
| [OMSP-INTNET-06.2](./Internal_Network/OMSP-INTNET-06.md) | L2 | Security access | | | |
| [OMSP-INTNET-06.3](./Internal_Network/OMSP-INTNET-06.md) | L2 | Sensitive services | | | |
| [OMSP-INTNET-06.4](./Internal_Network/OMSP-INTNET-06.md) | L2 | Vehicle state | | | |
| [OMSP-INTNET-06.5](./Internal_Network/OMSP-INTNET-06.md) | L2 | Remote diagnostics | | | |
| [OMSP-INTNET-06.6](./Internal_Network/OMSP-INTNET-06.md) | L2 | Gateway filtering of diagnostics | | | |

### [OMSP-INTNET-07] Automotive Ethernet

Applies to Cars, Connected cars. Attack vector Physical. Vehicle state Stationary, In motion. Typical impact Safety, Operational. UN R155 Annex 5 4.3.2, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-INTNET-07.1](./Internal_Network/OMSP-INTNET-07.md) | L2 | Topology | | | |
| [OMSP-INTNET-07.2](./Internal_Network/OMSP-INTNET-07.md) | L2 | Service discovery | | | |
| [OMSP-INTNET-07.3](./Internal_Network/OMSP-INTNET-07.md) | L2 | Device admission | | | |
| [OMSP-INTNET-07.4](./Internal_Network/OMSP-INTNET-07.md) | L2 | Time synchronization | | | |
| [OMSP-INTNET-07.5](./Internal_Network/OMSP-INTNET-07.md) | L2 | Switch filtering and rate limiting | | | |
| [OMSP-INTNET-07.6](./Internal_Network/OMSP-INTNET-07.md) | L3 | MACsec configuration | | | |

## [OMSP-OPCLOSE] Opening and Closing Systems

### [OMSP-OPCLOSE-01] Physical key

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.2, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-OPCLOSE-01.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-01.md) | L1 | Lock inventory | | | |
| [OMSP-OPCLOSE-01.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-01.md) | L2 | Non destructive opening | | | |
| [OMSP-OPCLOSE-01.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-01.md) | L1 | Alarm and immobilizer behavior | | | |
| [OMSP-OPCLOSE-01.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-01.md) | L2 | Exterior access to the vehicle network | | | |
| [OMSP-OPCLOSE-01.5](./Opening_and_Closing_Systems/OMSP-OPCLOSE-01.md) | L2 | Train staff keys and door controls | | | |

### [OMSP-OPCLOSE-02] Radio frequency keys and immobilizers

Applies to Cars, Connected cars, Car sharing. Attack vector Short range, Physical. Vehicle state Stationary. Typical impact Financial, Operational. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-OPCLOSE-02.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-02.md) | L2 | Replay | | | |
| [OMSP-OPCLOSE-02.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-02.md) | L2 | Code desynchronization | | | |
| [OMSP-OPCLOSE-02.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-02.md) | L3 | Relay of passive keyless entry | | | |
| [OMSP-OPCLOSE-02.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-02.md) | L3 | Cryptography | | | |
| [OMSP-OPCLOSE-02.5](./Opening_and_Closing_Systems/OMSP-OPCLOSE-02.md) | L2 | Key programming | | | |

### [OMSP-OPCLOSE-03] Bluetooth

Applies to Connected cars, Car sharing. Attack vector Short range. Vehicle state Stationary. Typical impact Financial, Privacy. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-OPCLOSE-03.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | L2 | Protocol analysis | | | |
| [OMSP-OPCLOSE-03.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | L2 | Replay | | | |
| [OMSP-OPCLOSE-03.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | L3 | Relay | | | |
| [OMSP-OPCLOSE-03.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | L2 | Key sharing and revocation | | | |
| [OMSP-OPCLOSE-03.5](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | L2 | Key enrollment | | | |
| [OMSP-OPCLOSE-03.6](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | L2 | Exposure before authentication | | | |

### [OMSP-OPCLOSE-04] NFC

Applies to Connected cars, Car sharing. Attack vector Short range, Physical. Vehicle state Stationary. Typical impact Financial. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-OPCLOSE-04.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md) | L2 | Card technology | | | |
| [OMSP-OPCLOSE-04.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md) | L2 | Cloning and emulation | | | |
| [OMSP-OPCLOSE-04.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md) | L3 | Relay | | | |
| [OMSP-OPCLOSE-04.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md) | L1 | Pairing of new cards | | | |
| [OMSP-OPCLOSE-04.5](./Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md) | L3 | Reader link | | | |

### [OMSP-OPCLOSE-05] Internet

Applies to Connected cars, Car sharing. Attack vector Remote. Vehicle state Stationary, In motion. Typical impact Financial, Privacy, Safety. UN R155 Annex 5 4.3.1, 4.3.2, 4.3.5.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-OPCLOSE-05.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-05.md) | L2 | Authorization of the command | | | |
| [OMSP-OPCLOSE-05.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-05.md) | L3 | Command integrity to the vehicle | | | |
| [OMSP-OPCLOSE-05.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-05.md) | L1 | Notification and logging | | | |
| [OMSP-OPCLOSE-05.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-05.md) | L2 | Ownership transfer | | | |
| [OMSP-OPCLOSE-05.5](./Opening_and_Closing_Systems/OMSP-OPCLOSE-05.md) | L2 | Vehicle state restrictions | | | |
| [OMSP-OPCLOSE-05.6](./Opening_and_Closing_Systems/OMSP-OPCLOSE-05.md) | L2 | Operator and dealer access | | | |

### [OMSP-OPCLOSE-06] Digital keys and ultra wideband

Applies to Connected cars, Car sharing. Attack vector Short range. Vehicle state Stationary. Typical impact Financial, Privacy. UN R155 Annex 5 4.3.2, 4.3.5, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-OPCLOSE-06.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | L3 | Distance bounding | | | |
| [OMSP-OPCLOSE-06.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | L2 | Fallback | | | |
| [OMSP-OPCLOSE-06.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | L3 | Key storage | | | |
| [OMSP-OPCLOSE-06.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | L2 | Sharing and revocation | | | |
| [OMSP-OPCLOSE-06.5](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | L2 | Owner pairing | | | |
| [OMSP-OPCLOSE-06.6](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | L3 | Secure ranging configuration | | | |
| [OMSP-OPCLOSE-06.7](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | L1 | Unlock and start zones | | | |

## [OMSP-SENSOR] Sensors

### [OMSP-SENSOR-01] Tire pressure monitoring system (TPMS)

Applies to Cars, Connected cars, Car sharing. Attack vector Short range. Vehicle state Stationary, In motion. Typical impact Safety, Privacy, Operational. UN R155 Annex 5 4.3.2, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-SENSOR-01.1](./Sensors/OMSP-SENSOR-01.md) | L2 | Message analysis | | | |
| [OMSP-SENSOR-01.2](./Sensors/OMSP-SENSOR-01.md) | L3 | Spoofing | | | |
| [OMSP-SENSOR-01.3](./Sensors/OMSP-SENSOR-01.md) | L2 | Loss of signal | | | |
| [OMSP-SENSOR-01.4](./Sensors/OMSP-SENSOR-01.md) | L2 | Tracking | | | |
| [OMSP-SENSOR-01.5](./Sensors/OMSP-SENSOR-01.md) | L2 | Sensor learning | | | |
| [OMSP-SENSOR-01.6](./Sensors/OMSP-SENSOR-01.md) | L3 | Malformed messages | | | |

### [OMSP-SENSOR-02] Proximity sensors

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range. Vehicle state Stationary, In motion. Typical impact Safety, Operational. UN R155 Annex 5 4.3.2, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-SENSOR-02.1](./Sensors/OMSP-SENSOR-02.md) | L3 | Jamming | | | |
| [OMSP-SENSOR-02.2](./Sensors/OMSP-SENSOR-02.md) | L3 | Spoofing | | | |
| [OMSP-SENSOR-02.3](./Sensors/OMSP-SENSOR-02.md) | L1 | Concealment | | | |
| [OMSP-SENSOR-02.4](./Sensors/OMSP-SENSOR-02.md) | L2 | Remote parking supervision | | | |

### [OMSP-SENSOR-03] Driving cameras

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range, Physical. Vehicle state In motion. Typical impact Safety. UN R155 Annex 5 4.3.2, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-SENSOR-03.1](./Sensors/OMSP-SENSOR-03.md) | L2 | Traffic signs and markings | | | |
| [OMSP-SENSOR-03.2](./Sensors/OMSP-SENSOR-03.md) | L3 | Phantom objects | | | |
| [OMSP-SENSOR-03.3](./Sensors/OMSP-SENSOR-03.md) | L2 | Blinding and obstruction | | | |
| [OMSP-SENSOR-03.4](./Sensors/OMSP-SENSOR-03.md) | L3 | Camera link integrity | | | |
| [OMSP-SENSOR-03.5](./Sensors/OMSP-SENSOR-03.md) | L2 | Model and calibration integrity | | | |

### [OMSP-SENSOR-04] Security cameras

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range, Remote, Physical. Vehicle state Stationary, In motion. Typical impact Privacy, Financial, Operational. UN R155 Annex 5 4.3.1, 4.3.2, 4.3.5, 4.3.6.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-SENSOR-04.1](./Sensors/OMSP-SENSOR-04.md) | L2 | Wireless cameras | | | |
| [OMSP-SENSOR-04.2](./Sensors/OMSP-SENSOR-04.md) | L1 | Alerts | | | |
| [OMSP-SENSOR-04.3](./Sensors/OMSP-SENSOR-04.md) | L2 | Recordings | | | |
| [OMSP-SENSOR-04.4](./Sensors/OMSP-SENSOR-04.md) | L2 | Remote live view | | | |
| [OMSP-SENSOR-04.5](./Sensors/OMSP-SENSOR-04.md) | L2 | Interior camera data | | | |

### [OMSP-SENSOR-05] External beacons

Applies to Trains. Attack vector Short range, Physical. Vehicle state In motion. Typical impact Safety, Operational. UN R155 Annex 5 4.3.2, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-SENSOR-05.1](./Sensors/OMSP-SENSOR-05.md) | L3 | Data integrity | | | |
| [OMSP-SENSOR-05.2](./Sensors/OMSP-SENSOR-05.md) | L2 | Plausibility | | | |
| [OMSP-SENSOR-05.3](./Sensors/OMSP-SENSOR-05.md) | L3 | Malformed data | | | |
| [OMSP-SENSOR-05.4](./Sensors/OMSP-SENSOR-05.md) | L3 | Radio messages and key management | | | |
| [OMSP-SENSOR-05.5](./Sensors/OMSP-SENSOR-05.md) | L3 | Lineside electronic units | | | |

### [OMSP-SENSOR-06] Cabin safety sensors

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state In motion. Typical impact Safety. UN R155 Annex 5 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-SENSOR-06.1](./Sensors/OMSP-SENSOR-06.md) | L2 | Hands on detection | | | |
| [OMSP-SENSOR-06.2](./Sensors/OMSP-SENSOR-06.md) | L2 | Driver monitoring camera | | | |
| [OMSP-SENSOR-06.3](./Sensors/OMSP-SENSOR-06.md) | L2 | Train vigilance device | | | |
| [OMSP-SENSOR-06.4](./Sensors/OMSP-SENSOR-06.md) | L2 | Escalation and safe stop | | | |
| [OMSP-SENSOR-06.5](./Sensors/OMSP-SENSOR-06.md) | L2 | Configuration of monitoring functions | | | |

### [OMSP-SENSOR-07] Radar and LiDAR

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range, Physical. Vehicle state In motion. Typical impact Safety, Operational. UN R155 Annex 5 4.3.2, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-SENSOR-07.1](./Sensors/OMSP-SENSOR-07.md) | L3 | Jamming and saturation | | | |
| [OMSP-SENSOR-07.2](./Sensors/OMSP-SENSOR-07.md) | L3 | Spoofing | | | |
| [OMSP-SENSOR-07.3](./Sensors/OMSP-SENSOR-07.md) | L3 | Sensor link integrity | | | |
| [OMSP-SENSOR-07.4](./Sensors/OMSP-SENSOR-07.md) | L2 | Fusion and arbitration logic | | | |

## [OMSP-TESTENV] Testing Environments

### [OMSP-TESTENV-01] Development environment hardening

Applies to Development environment. Attack vector Remote, Supply chain. Vehicle state Not applicable. Typical impact Safety, Financial, Operational, Privacy. UN R155 Annex 5 4.3.3, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-TESTENV-01.1](./Testing_Environments/OMSP-TESTENV-01.md) | L1 | External exposure | | | |
| [OMSP-TESTENV-01.2](./Testing_Environments/OMSP-TESTENV-01.md) | L2 | Internal hardening | | | |
| [OMSP-TESTENV-01.3](./Testing_Environments/OMSP-TESTENV-01.md) | L2 | Test benches and prototype vehicles | | | |
| [OMSP-TESTENV-01.4](./Testing_Environments/OMSP-TESTENV-01.md) | L2 | Supplier access | | | |
| [OMSP-TESTENV-01.5](./Testing_Environments/OMSP-TESTENV-01.md) | L2 | Cloud and identity platform | | | |
| [OMSP-TESTENV-01.6](./Testing_Environments/OMSP-TESTENV-01.md) | L2 | Secrets in development tools | | | |

### [OMSP-TESTENV-02] Secure development lifecycle

Applies to Development environment. Attack vector Supply chain. Vehicle state Not applicable. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-TESTENV-02.1](./Testing_Environments/OMSP-TESTENV-02.md) | L2 | Requirements and threat analysis | | | |
| [OMSP-TESTENV-02.2](./Testing_Environments/OMSP-TESTENV-02.md) | L3 | Code review and analysis | | | |
| [OMSP-TESTENV-02.3](./Testing_Environments/OMSP-TESTENV-02.md) | L2 | Security testing | | | |
| [OMSP-TESTENV-02.4](./Testing_Environments/OMSP-TESTENV-02.md) | L2 | Vulnerability management | | | |
| [OMSP-TESTENV-02.5](./Testing_Environments/OMSP-TESTENV-02.md) | L2 | Security gates in CI and CD | | | |
| [OMSP-TESTENV-02.6](./Testing_Environments/OMSP-TESTENV-02.md) | L3 | Release build configuration | | | |

### [OMSP-TESTENV-03] Software supply chain

Applies to Development environment. Attack vector Supply chain. Vehicle state Not applicable. Typical impact Safety, Financial, Operational. UN R155 Annex 5 4.3.3, 4.3.6, 4.3.7.

| Test case | Level | Description | In scope | Result | Evidence |
|---|---|---|---|---|---|
| [OMSP-TESTENV-03.1](./Testing_Environments/OMSP-TESTENV-03.md) | L2 | SBOM | | | |
| [OMSP-TESTENV-03.2](./Testing_Environments/OMSP-TESTENV-03.md) | L2 | Build pipeline | | | |
| [OMSP-TESTENV-03.3](./Testing_Environments/OMSP-TESTENV-03.md) | L2 | Signing keys | | | |
| [OMSP-TESTENV-03.4](./Testing_Environments/OMSP-TESTENV-03.md) | L2 | Third party components | | | |
| [OMSP-TESTENV-03.5](./Testing_Environments/OMSP-TESTENV-03.md) | L2 | Provenance verification before release | | | |
| [OMSP-TESTENV-03.6](./Testing_Environments/OMSP-TESTENV-03.md) | L2 | Vulnerability monitoring and fleet impact | | | |
