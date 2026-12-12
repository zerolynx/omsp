# [OMSP-SHARE] Car Sharing Systems

## Summary

Car sharing is a rental model in which users rent a vehicle for short periods without meeting any staff. It comes in several forms, such as free floating services in cities, station based services, peer to peer platforms where owners rent out their own cars, and corporate or subscription fleets. Rental companies and delivery fleets use the same technology to hand over vehicles without keys.

To make it work, vehicles carry an on board unit that lets users book, open, drive and return the vehicle with a mobile application. The unit is either a kit installed after manufacturing and wired into the vehicle network, or the factory telematics unit of the manufacturer, controlled through its connected car API. It connects to the operator platform through a cellular link and to the user through Bluetooth Low Energy or NFC, so that the vehicle can be opened even without coverage. The platform keeps a remote control over every vehicle of the fleet, which makes it both the heart of the service and its most valuable target.

This category groups the tests that only apply to this kind of vehicle and to the platforms that manage the fleet. Tests of the factory locks, keys and digital keys are in [OMSP-OPCLOSE](../Opening_and_Closing_Systems/), and tests of the telematics unit and its back end are in [OMSP-EXTNET](../External_Network/).

The figure shows a typical car sharing architecture and where each control applies.

```mermaid
flowchart LR
    USER["User app"] -- "HTTPS API<br/>SHARE-02.1, SHARE-02.4" --> PLAT["Car sharing platform"]
    OPER["Operator panel and<br/>field staff app<br/>SHARE-02.2"] --> PLAT
    PLAT -- "Cellular link<br/>SHARE-02.3" --> OBU["On board unit<br/>SHARE-01"]
    PLAT -. "Connected car API<br/>SHARE-02.8" .-> OEM["Manufacturer back end"]
    OEM -.-> TCU["Factory telematics unit"]
    USER -- "Bluetooth virtual key<br/>SHARE-01.3" --> OBU
    CARD["NFC card<br/>SHARE-01.2"] --> OBU
    KEY["Physical key holder<br/>SHARE-01.1"] --> OBU
    OBU -- "CAN bus and relays<br/>SHARE-01.4" --> VEH["Vehicle network<br/>locks and immobilizer"]
```

## Controls

* [**OMSP-SHARE-01** Car sharing kits and on board units](./OMSP-SHARE-01.md)
* [**OMSP-SHARE-02** Fleet management platform](./OMSP-SHARE-02.md)
