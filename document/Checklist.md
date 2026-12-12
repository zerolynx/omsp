# OMSP Checklist

This checklist lists every OMSP control and test case. Copy it into your working notes, mark the test cases that are in scope and record the result of each one with the same identifier used in the report.

Result values are **Pass**, **Fail**, **N/A** (not applicable) and **NT** (not tested).

## [OMSP-BUSLOGIC] Business Logic

### [OMSP-BUSLOGIC-01] Unexpected behavior

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Short range, Remote. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-BUSLOGIC-01.1](./Business_Logic/OMSP-BUSLOGIC-01.md) | Unexpected device classes | | | |
| [OMSP-BUSLOGIC-01.2](./Business_Logic/OMSP-BUSLOGIC-01.md) | State dependent functions | | | |
| [OMSP-BUSLOGIC-01.3](./Business_Logic/OMSP-BUSLOGIC-01.md) | Order and timing of operations | | | |
| [OMSP-BUSLOGIC-01.4](./Business_Logic/OMSP-BUSLOGIC-01.md) | Limits and safety thresholds | | | |

### [OMSP-BUSLOGIC-02] Features on demand and subscriptions

Applies to Connected cars, Car sharing. Attack vector Physical, Remote. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-BUSLOGIC-02.1](./Business_Logic/OMSP-BUSLOGIC-02.md) | Entitlement storage | | | |
| [OMSP-BUSLOGIC-02.2](./Business_Logic/OMSP-BUSLOGIC-02.md) | Subscription lifecycle | | | |
| [OMSP-BUSLOGIC-02.3](./Business_Logic/OMSP-BUSLOGIC-02.md) | Transfer and change of ownership | | | |
| [OMSP-BUSLOGIC-02.4](./Business_Logic/OMSP-BUSLOGIC-02.md) | Purchase flow | | | |

## [OMSP-SHARE] Car Sharing Systems

### [OMSP-SHARE-01] Attacks to expansion kits

Applies to Car sharing. Attack vector Physical, Short range. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-SHARE-01.1](./Car_Sharing_Systems/OMSP-SHARE-01.md) | Physical key and immobilizer | | | |
| [OMSP-SHARE-01.2](./Car_Sharing_Systems/OMSP-SHARE-01.md) | User card and NFC reader | | | |
| [OMSP-SHARE-01.3](./Car_Sharing_Systems/OMSP-SHARE-01.md) | Bluetooth channel between the phone and the kit | | | |
| [OMSP-SHARE-01.4](./Car_Sharing_Systems/OMSP-SHARE-01.md) | Interface between the kit and the vehicle | | | |
| [OMSP-SHARE-01.5](./Car_Sharing_Systems/OMSP-SHARE-01.md) | Loss of connectivity | | | |

### [OMSP-SHARE-02] Fleet management platform

Applies to Car sharing. Attack vector Remote. Vehicle state Not applicable.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-SHARE-02.1](./Car_Sharing_Systems/OMSP-SHARE-02.md) | User API authorization | | | |
| [OMSP-SHARE-02.2](./Car_Sharing_Systems/OMSP-SHARE-02.md) | Operator panel | | | |
| [OMSP-SHARE-02.3](./Car_Sharing_Systems/OMSP-SHARE-02.md) | Platform to vehicle channel | | | |
| [OMSP-SHARE-02.4](./Car_Sharing_Systems/OMSP-SHARE-02.md) | Rental business rules | | | |

## [OMSP-CHARGE] Chargers

### [OMSP-CHARGE-01] Car

Applies to Connected cars, Car sharing. Attack vector Physical. Vehicle state Charging.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-CHARGE-01.1](./Chargers/OMSP-CHARGE-01.md) | Protocol negotiation | | | |
| [OMSP-CHARGE-01.2](./Chargers/OMSP-CHARGE-01.md) | Certificate handling | | | |
| [OMSP-CHARGE-01.3](./Chargers/OMSP-CHARGE-01.md) | Input validation | | | |
| [OMSP-CHARGE-01.4](./Chargers/OMSP-CHARGE-01.md) | Segregation from other networks | | | |

### [OMSP-CHARGE-02] Charger points

Applies to Charging infrastructure. Attack vector Physical, Short range, Remote. Vehicle state Charging, Not applicable.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-CHARGE-02.1](./Chargers/OMSP-CHARGE-02.md) | Physical security | | | |
| [OMSP-CHARGE-02.2](./Chargers/OMSP-CHARGE-02.md) | Local management interfaces | | | |
| [OMSP-CHARGE-02.3](./Chargers/OMSP-CHARGE-02.md) | Communication with the back end | | | |
| [OMSP-CHARGE-02.4](./Chargers/OMSP-CHARGE-02.md) | Internet exposure | | | |
| [OMSP-CHARGE-02.5](./Chargers/OMSP-CHARGE-02.md) | Firmware and updates | | | |
| [OMSP-CHARGE-02.6](./Chargers/OMSP-CHARGE-02.md) | Electrical safety functions | | | |

### [OMSP-CHARGE-03] ID card and physical token

Applies to Charging infrastructure. Attack vector Short range. Vehicle state Charging.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-CHARGE-03.1](./Chargers/OMSP-CHARGE-03.md) | Card technology | | | |
| [OMSP-CHARGE-03.2](./Chargers/OMSP-CHARGE-03.md) | Cloning and emulation | | | |
| [OMSP-CHARGE-03.3](./Chargers/OMSP-CHARGE-03.md) | Offline authorization | | | |

### [OMSP-CHARGE-04] Mobile charging apps

Applies to Charging infrastructure. Attack vector Short range, Remote. Vehicle state Charging, Not applicable.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-CHARGE-04.1](./Chargers/OMSP-CHARGE-04.md) | Mobile application | | | |
| [OMSP-CHARGE-04.2](./Chargers/OMSP-CHARGE-04.md) | API authorization | | | |
| [OMSP-CHARGE-04.3](./Chargers/OMSP-CHARGE-04.md) | Local pairing of home chargers | | | |

### [OMSP-CHARGE-05] Charging back end and roaming

Applies to Charging infrastructure. Attack vector Remote. Vehicle state Not applicable.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-CHARGE-05.1](./Chargers/OMSP-CHARGE-05.md) | Charging point authentication | | | |
| [OMSP-CHARGE-05.2](./Chargers/OMSP-CHARGE-05.md) | Mass operations | | | |
| [OMSP-CHARGE-05.3](./Chargers/OMSP-CHARGE-05.md) | Roaming interfaces | | | |
| [OMSP-CHARGE-05.4](./Chargers/OMSP-CHARGE-05.md) | Plug and Charge certificates | | | |

## [OMSP-CONTROL] Control Core

### [OMSP-CONTROL-01] Distributed control core

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Remote. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-CONTROL-01.1](./Control_Center/OMSP-CONTROL-01.md) | Inventory | | | |
| [OMSP-CONTROL-01.2](./Control_Center/OMSP-CONTROL-01.md) | Exposed services | | | |
| [OMSP-CONTROL-01.3](./Control_Center/OMSP-CONTROL-01.md) | Privilege separation inside the unit | | | |
| [OMSP-CONTROL-01.4](./Control_Center/OMSP-CONTROL-01.md) | Lateral movement | | | |

### [OMSP-CONTROL-02] Centralized control core

Applies to Connected cars, Car sharing. Attack vector Physical, Remote. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-CONTROL-02.1](./Control_Center/OMSP-CONTROL-02.md) | Exposed services | | | |
| [OMSP-CONTROL-02.2](./Control_Center/OMSP-CONTROL-02.md) | Workload separation | | | |
| [OMSP-CONTROL-02.3](./Control_Center/OMSP-CONTROL-02.md) | Privilege escalation | | | |

### [OMSP-CONTROL-03] Debug interfaces and firmware protection

Applies to Cars, Connected cars, Car sharing, Trains, Charging infrastructure. Attack vector Physical. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-CONTROL-03.1](./Control_Center/OMSP-CONTROL-03.md) | Debug interfaces | | | |
| [OMSP-CONTROL-03.2](./Control_Center/OMSP-CONTROL-03.md) | Firmware extraction | | | |
| [OMSP-CONTROL-03.3](./Control_Center/OMSP-CONTROL-03.md) | Secure boot | | | |
| [OMSP-CONTROL-03.4](./Control_Center/OMSP-CONTROL-03.md) | Key management | | | |

## [OMSP-IFACE] Driving Interface

### [OMSP-IFACE-01] Physical interfaces

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-IFACE-01.1](./Driving_Interface/OMSP-IFACE-01.md) | Signal path | | | |
| [OMSP-IFACE-01.2](./Driving_Interface/OMSP-IFACE-01.md) | Combinations and sequences | | | |
| [OMSP-IFACE-01.3](./Driving_Interface/OMSP-IFACE-01.md) | Spoofed control messages | | | |
| [OMSP-IFACE-01.4](./Driving_Interface/OMSP-IFACE-01.md) | Replay of control messages | | | |

### [OMSP-IFACE-02] Touchscreens

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-IFACE-02.1](./Driving_Interface/OMSP-IFACE-02.md) | Protection of write operations | | | |
| [OMSP-IFACE-02.2](./Driving_Interface/OMSP-IFACE-02.md) | Protection of critical operations | | | |
| [OMSP-IFACE-02.3](./Driving_Interface/OMSP-IFACE-02.md) | Hidden menus | | | |

## [OMSP-EXTNET] External Network

### [OMSP-EXTNET-01] Cellular connection

Applies to Connected cars, Car sharing, Trains. Attack vector Short range, Remote. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-EXTNET-01.1](./External_Network/OMSP-EXTNET-01.md) | Network downgrade | | | |
| [OMSP-EXTNET-01.2](./External_Network/OMSP-EXTNET-01.md) | Exposure on the cellular network | | | |
| [OMSP-EXTNET-01.3](./External_Network/OMSP-EXTNET-01.md) | SMS and wake up messages | | | |
| [OMSP-EXTNET-01.4](./External_Network/OMSP-EXTNET-01.md) | Identity and SIM protection | | | |

### [OMSP-EXTNET-02] Remote control apps

Applies to Connected cars, Car sharing. Attack vector Remote. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-EXTNET-02.1](./External_Network/OMSP-EXTNET-02.md) | Mobile application | | | |
| [OMSP-EXTNET-02.2](./External_Network/OMSP-EXTNET-02.md) | Vehicle linking | | | |
| [OMSP-EXTNET-02.3](./External_Network/OMSP-EXTNET-02.md) | Command authorization | | | |
| [OMSP-EXTNET-02.4](./External_Network/OMSP-EXTNET-02.md) | Secondary users and change of ownership | | | |

### [OMSP-EXTNET-03] Wireless

Applies to Connected cars, Car sharing, Trains. Attack vector Short range. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-EXTNET-03.1](./External_Network/OMSP-EXTNET-03.md) | Saved networks and auto join | | | |
| [OMSP-EXTNET-03.2](./External_Network/OMSP-EXTNET-03.md) | Network impersonation | | | |
| [OMSP-EXTNET-03.3](./External_Network/OMSP-EXTNET-03.md) | Services over Wi-Fi | | | |
| [OMSP-EXTNET-03.4](./External_Network/OMSP-EXTNET-03.md) | Wireless stack | | | |

### [OMSP-EXTNET-04] Telematics back end and APIs

Applies to Connected cars, Car sharing, Trains. Attack vector Remote. Vehicle state Not applicable.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-EXTNET-04.1](./External_Network/OMSP-EXTNET-04.md) | API inventory | | | |
| [OMSP-EXTNET-04.2](./External_Network/OMSP-EXTNET-04.md) | Object level authorization | | | |
| [OMSP-EXTNET-04.3](./External_Network/OMSP-EXTNET-04.md) | Dealer, fleet and partner portals | | | |
| [OMSP-EXTNET-04.4](./External_Network/OMSP-EXTNET-04.md) | Vehicle to back end authentication | | | |
| [OMSP-EXTNET-04.5](./External_Network/OMSP-EXTNET-04.md) | Data minimization | | | |

### [OMSP-EXTNET-05] Over the air updates

Applies to Connected cars, Car sharing, Trains. Attack vector Remote, Supply chain. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-EXTNET-05.1](./External_Network/OMSP-EXTNET-05.md) | Update channel | | | |
| [OMSP-EXTNET-05.2](./External_Network/OMSP-EXTNET-05.md) | Package signature | | | |
| [OMSP-EXTNET-05.3](./External_Network/OMSP-EXTNET-05.md) | Rollback protection | | | |
| [OMSP-EXTNET-05.4](./External_Network/OMSP-EXTNET-05.md) | Interrupted updates | | | |
| [OMSP-EXTNET-05.5](./External_Network/OMSP-EXTNET-05.md) | Installation conditions | | | |

### [OMSP-EXTNET-06] V2X communications

Applies to Connected cars, Trains. Attack vector Short range. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-EXTNET-06.1](./External_Network/OMSP-EXTNET-06.md) | Signature validation | | | |
| [OMSP-EXTNET-06.2](./External_Network/OMSP-EXTNET-06.md) | Plausibility checks | | | |
| [OMSP-EXTNET-06.3](./External_Network/OMSP-EXTNET-06.md) | Pseudonym change | | | |
| [OMSP-EXTNET-06.4](./External_Network/OMSP-EXTNET-06.md) | Isolation | | | |

## [OMSP-INFO] Infotainment

### [OMSP-INFO-01] Applications

Applies to Connected cars, Car sharing, Trains. Attack vector Physical, Remote. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INFO-01.1](./Infotainment/OMSP-INFO-01.md) | Application sources | | | |
| [OMSP-INFO-01.2](./Infotainment/OMSP-INFO-01.md) | Sandbox | | | |
| [OMSP-INFO-01.3](./Infotainment/OMSP-INFO-01.md) | Least privilege | | | |
| [OMSP-INFO-01.4](./Infotainment/OMSP-INFO-01.md) | Escapes | | | |
| [OMSP-INFO-01.5](./Infotainment/OMSP-INFO-01.md) | Denial of service | | | |

### [OMSP-INFO-02] Driving information

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Short range. Vehicle state In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INFO-02.1](./Infotainment/OMSP-INFO-02.md) | Information sources | | | |
| [OMSP-INFO-02.2](./Infotainment/OMSP-INFO-02.md) | Manipulation of external inputs | | | |
| [OMSP-INFO-02.3](./Infotainment/OMSP-INFO-02.md) | Manipulation of internal messages | | | |

### [OMSP-INFO-03] GNSS navigation

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range, Remote. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INFO-03.1](./Infotainment/OMSP-INFO-03.md) | Dependent functions | | | |
| [OMSP-INFO-03.2](./Infotainment/OMSP-INFO-03.md) | Spoofing detection | | | |
| [OMSP-INFO-03.3](./Infotainment/OMSP-INFO-03.md) | Malformed data | | | |
| [OMSP-INFO-03.4](./Infotainment/OMSP-INFO-03.md) | Dynamic content and destinations | | | |

### [OMSP-INFO-04] Screen

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INFO-04.1](./Infotainment/OMSP-INFO-04.md) | Buttons | | | |
| [OMSP-INFO-04.2](./Infotainment/OMSP-INFO-04.md) | Edges and gestures | | | |
| [OMSP-INFO-04.3](./Infotainment/OMSP-INFO-04.md) | Keyboards | | | |
| [OMSP-INFO-04.4](./Infotainment/OMSP-INFO-04.md) | Connectors and boot | | | |

### [OMSP-INFO-05] Web browser

Applies to Connected cars, Car sharing, Trains. Attack vector Physical, Remote. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INFO-05.1](./Infotainment/OMSP-INFO-05.md) | Browser version | | | |
| [OMSP-INFO-05.2](./Infotainment/OMSP-INFO-05.md) | Internal settings pages | | | |
| [OMSP-INFO-05.3](./Infotainment/OMSP-INFO-05.md) | Access to local resources | | | |
| [OMSP-INFO-05.4](./Infotainment/OMSP-INFO-05.md) | Extensions and downloads | | | |
| [OMSP-INFO-05.5](./Infotainment/OMSP-INFO-05.md) | Process isolation | | | |

### [OMSP-INFO-06] Personal data in the vehicle

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Remote. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INFO-06.1](./Infotainment/OMSP-INFO-06.md) | Data inventory | | | |
| [OMSP-INFO-06.2](./Infotainment/OMSP-INFO-06.md) | Access by later users | | | |
| [OMSP-INFO-06.3](./Infotainment/OMSP-INFO-06.md) | Encryption at rest | | | |
| [OMSP-INFO-06.4](./Infotainment/OMSP-INFO-06.md) | Factory reset | | | |

## [OMSP-INTNET] Internal Network

### [OMSP-INTNET-01] Physical access to network

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INTNET-01.1](./Internal_Network/OMSP-INTNET-01.md) | Access points inventory | | | |
| [OMSP-INTNET-01.2](./Internal_Network/OMSP-INTNET-01.md) | Reachable networks | | | |
| [OMSP-INTNET-01.3](./Internal_Network/OMSP-INTNET-01.md) | Tamper detection | | | |

### [OMSP-INTNET-02] Base network and CAN bus

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INTNET-02.1](./Internal_Network/OMSP-INTNET-02.md) | Passive monitoring | | | |
| [OMSP-INTNET-02.2](./Internal_Network/OMSP-INTNET-02.md) | Replay | | | |
| [OMSP-INTNET-02.3](./Internal_Network/OMSP-INTNET-02.md) | Spoofing | | | |
| [OMSP-INTNET-02.4](./Internal_Network/OMSP-INTNET-02.md) | Gateway filtering | | | |
| [OMSP-INTNET-02.5](./Internal_Network/OMSP-INTNET-02.md) | Denial of service | | | |
| [OMSP-INTNET-02.6](./Internal_Network/OMSP-INTNET-02.md) | Intrusion detection | | | |

### [OMSP-INTNET-03] Guest Wi-Fi network

Applies to Connected cars, Car sharing, Trains. Attack vector Short range. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INTNET-03.1](./Internal_Network/OMSP-INTNET-03.md) | Password and protocol | | | |
| [OMSP-INTNET-03.2](./Internal_Network/OMSP-INTNET-03.md) | Segmentation | | | |
| [OMSP-INTNET-03.3](./Internal_Network/OMSP-INTNET-03.md) | Client isolation | | | |
| [OMSP-INTNET-03.4](./Internal_Network/OMSP-INTNET-03.md) | Access point services | | | |

### [OMSP-INTNET-04] Bluetooth

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INTNET-04.1](./Internal_Network/OMSP-INTNET-04.md) | Discoverability and pairing | | | |
| [OMSP-INTNET-04.2](./Internal_Network/OMSP-INTNET-04.md) | Profiles and services | | | |
| [OMSP-INTNET-04.3](./Internal_Network/OMSP-INTNET-04.md) | Stack version and robustness | | | |
| [OMSP-INTNET-04.4](./Internal_Network/OMSP-INTNET-04.md) | Wireless sensors | | | |

### [OMSP-INTNET-05] Network electronics

Applies to Connected cars, Trains. Attack vector Physical. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INTNET-05.1](./Internal_Network/OMSP-INTNET-05.md) | Management interfaces | | | |
| [OMSP-INTNET-05.2](./Internal_Network/OMSP-INTNET-05.md) | Unused ports | | | |
| [OMSP-INTNET-05.3](./Internal_Network/OMSP-INTNET-05.md) | Device admission | | | |
| [OMSP-INTNET-05.4](./Internal_Network/OMSP-INTNET-05.md) | Segmentation | | | |

### [OMSP-INTNET-06] Diagnostic protocols

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical, Remote. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INTNET-06.1](./Internal_Network/OMSP-INTNET-06.md) | Discovery | | | |
| [OMSP-INTNET-06.2](./Internal_Network/OMSP-INTNET-06.md) | Security access | | | |
| [OMSP-INTNET-06.3](./Internal_Network/OMSP-INTNET-06.md) | Sensitive services | | | |
| [OMSP-INTNET-06.4](./Internal_Network/OMSP-INTNET-06.md) | Vehicle state | | | |
| [OMSP-INTNET-06.5](./Internal_Network/OMSP-INTNET-06.md) | Remote diagnostics | | | |

### [OMSP-INTNET-07] Automotive Ethernet

Applies to Connected cars. Attack vector Physical. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-INTNET-07.1](./Internal_Network/OMSP-INTNET-07.md) | Topology | | | |
| [OMSP-INTNET-07.2](./Internal_Network/OMSP-INTNET-07.md) | Service discovery | | | |
| [OMSP-INTNET-07.3](./Internal_Network/OMSP-INTNET-07.md) | Device admission | | | |
| [OMSP-INTNET-07.4](./Internal_Network/OMSP-INTNET-07.md) | Time synchronization | | | |

## [OMSP-OPCLOSE] Opening and Closing Systems

### [OMSP-OPCLOSE-01] Physical key

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-OPCLOSE-01.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-01.md) | Lock inventory | | | |
| [OMSP-OPCLOSE-01.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-01.md) | Non destructive opening | | | |
| [OMSP-OPCLOSE-01.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-01.md) | Alarm behavior | | | |

### [OMSP-OPCLOSE-02] Radio frequency

Applies to Cars, Connected cars, Car sharing. Attack vector Short range. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-OPCLOSE-02.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-02.md) | Replay | | | |
| [OMSP-OPCLOSE-02.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-02.md) | Code desynchronization | | | |
| [OMSP-OPCLOSE-02.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-02.md) | Relay of passive keyless entry | | | |
| [OMSP-OPCLOSE-02.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-02.md) | Cryptography | | | |

### [OMSP-OPCLOSE-03] Bluetooth

Applies to Connected cars, Car sharing. Attack vector Short range. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-OPCLOSE-03.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | Protocol analysis | | | |
| [OMSP-OPCLOSE-03.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | Replay | | | |
| [OMSP-OPCLOSE-03.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | Relay | | | |
| [OMSP-OPCLOSE-03.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-03.md) | Key sharing and revocation | | | |

### [OMSP-OPCLOSE-04] NFC

Applies to Connected cars, Car sharing. Attack vector Short range. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-OPCLOSE-04.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md) | Card technology | | | |
| [OMSP-OPCLOSE-04.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md) | Cloning and emulation | | | |
| [OMSP-OPCLOSE-04.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md) | Relay | | | |
| [OMSP-OPCLOSE-04.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-04.md) | Pairing of new cards | | | |

### [OMSP-OPCLOSE-05] Internet

Applies to Connected cars, Car sharing. Attack vector Remote. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-OPCLOSE-05.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-05.md) | Authorization of the command | | | |
| [OMSP-OPCLOSE-05.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-05.md) | Command integrity to the vehicle | | | |
| [OMSP-OPCLOSE-05.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-05.md) | Notification and logging | | | |

### [OMSP-OPCLOSE-06] Digital keys and ultra wideband

Applies to Connected cars, Car sharing. Attack vector Short range. Vehicle state Stationary.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-OPCLOSE-06.1](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | Distance bounding | | | |
| [OMSP-OPCLOSE-06.2](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | Fallback | | | |
| [OMSP-OPCLOSE-06.3](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | Key storage | | | |
| [OMSP-OPCLOSE-06.4](./Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md) | Sharing and revocation | | | |

## [OMSP-SENSOR] Sensors

### [OMSP-SENSOR-01] Tire pressure monitoring system (TPMS)

Applies to Cars, Connected cars, Car sharing. Attack vector Short range. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-SENSOR-01.1](./Sensors/OMSP-SENSOR-01.md) | Message analysis | | | |
| [OMSP-SENSOR-01.2](./Sensors/OMSP-SENSOR-01.md) | Spoofing | | | |
| [OMSP-SENSOR-01.3](./Sensors/OMSP-SENSOR-01.md) | Loss of signal | | | |
| [OMSP-SENSOR-01.4](./Sensors/OMSP-SENSOR-01.md) | Tracking | | | |

### [OMSP-SENSOR-02] Proximity sensors

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-SENSOR-02.1](./Sensors/OMSP-SENSOR-02.md) | Jamming | | | |
| [OMSP-SENSOR-02.2](./Sensors/OMSP-SENSOR-02.md) | Spoofing | | | |
| [OMSP-SENSOR-02.3](./Sensors/OMSP-SENSOR-02.md) | Concealment | | | |

### [OMSP-SENSOR-03] Driving cameras

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Short range. Vehicle state In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-SENSOR-03.1](./Sensors/OMSP-SENSOR-03.md) | Traffic signs and markings | | | |
| [OMSP-SENSOR-03.2](./Sensors/OMSP-SENSOR-03.md) | Phantom objects | | | |
| [OMSP-SENSOR-03.3](./Sensors/OMSP-SENSOR-03.md) | Blinding and obstruction | | | |

### [OMSP-SENSOR-04] Security cameras

Applies to Connected cars, Car sharing, Trains. Attack vector Short range, Remote. Vehicle state Stationary, In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-SENSOR-04.1](./Sensors/OMSP-SENSOR-04.md) | Wireless cameras | | | |
| [OMSP-SENSOR-04.2](./Sensors/OMSP-SENSOR-04.md) | Alerts | | | |
| [OMSP-SENSOR-04.3](./Sensors/OMSP-SENSOR-04.md) | Recordings | | | |

### [OMSP-SENSOR-05] External beacons

Applies to Connected cars, Trains. Attack vector Short range. Vehicle state In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-SENSOR-05.1](./Sensors/OMSP-SENSOR-05.md) | Data integrity | | | |
| [OMSP-SENSOR-05.2](./Sensors/OMSP-SENSOR-05.md) | Plausibility | | | |
| [OMSP-SENSOR-05.3](./Sensors/OMSP-SENSOR-05.md) | Malformed data | | | |

### [OMSP-SENSOR-06] Cabin safety sensors

Applies to Cars, Connected cars, Car sharing, Trains. Attack vector Physical. Vehicle state In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-SENSOR-06.1](./Sensors/OMSP-SENSOR-06.md) | Hands on detection | | | |
| [OMSP-SENSOR-06.2](./Sensors/OMSP-SENSOR-06.md) | Driver monitoring camera | | | |
| [OMSP-SENSOR-06.3](./Sensors/OMSP-SENSOR-06.md) | Train vigilance device | | | |

### [OMSP-SENSOR-07] Remote detection systems

Applies to Connected cars, Trains. Attack vector Short range. Vehicle state In motion.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-SENSOR-07.1](./Sensors/OMSP-SENSOR-07.md) | Jamming and saturation | | | |
| [OMSP-SENSOR-07.2](./Sensors/OMSP-SENSOR-07.md) | Spoofing | | | |

## [OMSP-TESTENV] Testing Environments

### [OMSP-TESTENV-01] Hardening review

Applies to Development environment. Attack vector Remote, Supply chain. Vehicle state Not applicable.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-TESTENV-01.1](./Testing_Environments/OMSP-TESTENV-01.md) | External exposure | | | |
| [OMSP-TESTENV-01.2](./Testing_Environments/OMSP-TESTENV-01.md) | Internal hardening | | | |
| [OMSP-TESTENV-01.3](./Testing_Environments/OMSP-TESTENV-01.md) | Test benches and prototype vehicles | | | |
| [OMSP-TESTENV-01.4](./Testing_Environments/OMSP-TESTENV-01.md) | Supplier access | | | |

### [OMSP-TESTENV-02] SSDLC

Applies to Development environment. Attack vector Supply chain. Vehicle state Not applicable.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-TESTENV-02.1](./Testing_Environments/OMSP-TESTENV-02.md) | Requirements and threat analysis | | | |
| [OMSP-TESTENV-02.2](./Testing_Environments/OMSP-TESTENV-02.md) | Code review and analysis | | | |
| [OMSP-TESTENV-02.3](./Testing_Environments/OMSP-TESTENV-02.md) | Security testing | | | |
| [OMSP-TESTENV-02.4](./Testing_Environments/OMSP-TESTENV-02.md) | Vulnerability management | | | |

### [OMSP-TESTENV-03] Software supply chain

Applies to Development environment. Attack vector Supply chain. Vehicle state Not applicable.

| Test case | Description | In scope | Result | Evidence |
|---|---|---|---|---|
| [OMSP-TESTENV-03.1](./Testing_Environments/OMSP-TESTENV-03.md) | SBOM | | | |
| [OMSP-TESTENV-03.2](./Testing_Environments/OMSP-TESTENV-03.md) | Build pipeline | | | |
| [OMSP-TESTENV-03.3](./Testing_Environments/OMSP-TESTENV-03.md) | Signing keys | | | |
| [OMSP-TESTENV-03.4](./Testing_Environments/OMSP-TESTENV-03.md) | Third party components | | | |
