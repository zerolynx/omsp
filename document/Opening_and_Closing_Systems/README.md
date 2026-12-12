# [OMSP-OPCLOSE] Opening and Closing Systems

## Summary

The doors are one of the most important physical security elements of a vehicle, because they keep attackers out of it. Doors were traditionally opened with a mechanical key. As electronic components became cheaper, they evolved to infrared remote controls, then to radio frequency key fobs and passive keyless entry, and more recently to NFC cards, Bluetooth phone keys, ultra wideband digital keys and opening through the Internet. Most vehicles combine several of these methods, and the weakest one usually defines the real level of protection.

In most vehicles the same systems also authorize starting the engine or the traction. A body controller or smart key unit decides whether a key is valid and where it is, and the immobilizer only lets the engine or inverter controller start after authenticating a key. A weakness in any of these steps often leads to the theft of the vehicle. Today the most common techniques are relay attacks against passive keyless entry, programming of additional keys through the diagnostic port, injection of messages into wiring that can be reached from outside, and abuse of connected services.

Trains apply the same ideas to cabs, cabinets and passenger doors. Passenger doors are driven by door control units connected to the train control and monitoring system, the driver or the automatic train operation releases them side by side, and a hardwired loop prevents traction unless every door is closed and locked. Staff keys give access to local door controls and cabs, so they must be treated as keys to the train.

The figure shows the main opening paths and where each control applies.

```mermaid
flowchart LR
    MK["Mechanical key<br/>OPCLOSE-01"] --> LOCK
    FOB["Key fob<br/>remote and passive entry<br/>OPCLOSE-02"] -- "LF and UHF" --> BCM
    PHONE["Phone key<br/>OPCLOSE-03, OPCLOSE-06"] -- "BLE and UWB" --> BCM
    CARD["NFC card or phone<br/>OPCLOSE-04"] -- "NFC" --> BCM
    APP["Mobile app and back end<br/>OPCLOSE-05"] -- "Cellular" --> TCU["Telematics unit"]
    TCU --> BCM
    EXT["Exterior wiring<br/>OPCLOSE-01"] -. "Body network" .-> BCM
    BCM{"Body controller or<br/>smart key unit"} --> LOCK["Door, boot and<br/>flap locks"]
    BCM -- "Key authenticated" --> IMMO["Immobilizer"]
    IMMO --> PT["Engine or inverter<br/>controller"]
    STAFF["Train staff keys<br/>OPCLOSE-01"] --> DCU["Train door control<br/>units and cabs"]
```

## Controls

* [**OMSP-OPCLOSE-01** Physical key](./OMSP-OPCLOSE-01.md)
* [**OMSP-OPCLOSE-02** Radio frequency keys and immobilizers](./OMSP-OPCLOSE-02.md)
* [**OMSP-OPCLOSE-03** Bluetooth](./OMSP-OPCLOSE-03.md)
* [**OMSP-OPCLOSE-04** NFC](./OMSP-OPCLOSE-04.md)
* [**OMSP-OPCLOSE-05** Internet](./OMSP-OPCLOSE-05.md)
* [**OMSP-OPCLOSE-06** Digital keys and ultra wideband](./OMSP-OPCLOSE-06.md)
