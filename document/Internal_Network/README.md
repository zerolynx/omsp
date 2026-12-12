# [OMSP-INTNET] Internal Network

## Summary

Reviewing the internal network of a vehicle is one of the hardest tasks a tester faces, because of the great variety of architectures and their dependence on the type of vehicle and the manufacturer. A vehicle can be controlled over CAN and CAN FD buses (most cars), LIN and FlexRay buses, automotive Ethernet with IP or service oriented protocols (newer connected cars), industrial Ethernet and train buses such as MVB, WTB and ECN (trains), or a combination of all of them. The tester's experience is key to adapt the tests to each environment.

Recent vehicles group their control units by domain (powertrain, chassis, body, infotainment) or by zone, and connect the domains through a central gateway that filters traffic and enforces the diagnostic policy. Internal networks are also connected to the outside through the diagnostic port, the telematics unit, the infotainment system and wireless technologies such as Bluetooth or Wi-Fi, which an attacker could use to reach them.

The figure shows a simplified domain architecture and where each control applies.

```mermaid
flowchart LR
    OBD["OBD connector<br/>INTNET-01, INTNET-06"] --> GW
    TCU["Telematics unit"] --> GW
    IVI["Infotainment<br/>Wi-Fi and Bluetooth<br/>INTNET-03, INTNET-04"] --> GW
    GW{"Central gateway<br/>INTNET-05, INTNET-06"}
    GW -- "CAN FD<br/>INTNET-02" --> PT["Powertrain domain"]
    GW -- "CAN FD<br/>INTNET-02" --> CH["Chassis domain"]
    GW -- "CAN and LIN<br/>INTNET-02" --> BODY["Body domain"]
    GW -- "Automotive Ethernet<br/>INTNET-07" --> ADAS["ADAS domain"]
```

## Controls

* [**OMSP-INTNET-01** Physical access to network](./OMSP-INTNET-01.md)
* [**OMSP-INTNET-02** Base network and CAN bus](./OMSP-INTNET-02.md)
* [**OMSP-INTNET-03** Guest Wi-Fi network](./OMSP-INTNET-03.md)
* [**OMSP-INTNET-04** Bluetooth](./OMSP-INTNET-04.md)
* [**OMSP-INTNET-05** Network electronics](./OMSP-INTNET-05.md)
* [**OMSP-INTNET-06** Diagnostic protocols](./OMSP-INTNET-06.md)
* [**OMSP-INTNET-07** Automotive Ethernet](./OMSP-INTNET-07.md)
