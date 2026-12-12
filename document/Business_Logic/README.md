# [OMSP-BUSLOGIC] Business Logic

## Summary

Business logic vulnerabilities appear when a legitimate function of the car, the train or its services is used in a way its designers did not expect, for example in another order, in another vehicle state, from another channel or by another user. They can be more dangerous than memory corruption bugs, because they rely on the normal operation of the system and usually go unnoticed. Typical examples are remote commands accepted while the vehicle is moving, limits enforced only by the mobile application, rentals that can be ended outside the allowed area, and paid features that can be enabled without paying or kept after a subscription ends.

These weaknesses can rarely be found with automated tools, so the tester needs to understand how the vehicle and the service are supposed to work. The abuse cases identified during the threat analysis and risk assessment of ISO/SAE 21434, and the sensitive business flows described in the OWASP API Security Top 10 2023, are good starting points.

The figure shows where business logic is usually enforced and where each test case applies.

```mermaid
flowchart LR
    USER["Driver, user<br/>or operator"] --> APP["Mobile app and web"]
    USER --> HMI["Vehicle interfaces<br/>USB, screen, buttons, key<br/>BUSLOGIC-01.1"]
    APP --> BE["Back end<br/>rules, purchases, limits<br/>BUSLOGIC-01.3, 01.4, 02.4, 02.9"]
    BE -- "Remote commands and<br/>signed entitlements<br/>BUSLOGIC-01.5, 02.1" --> VEH["Vehicle functions"]
    HMI --> VEH
    STATE{"Vehicle state<br/>parked, moving, charging<br/>BUSLOGIC-01.2, 02.6"} --> VEH
```

## Controls

* [**OMSP-BUSLOGIC-01** Unexpected behavior](./OMSP-BUSLOGIC-01.md)
* [**OMSP-BUSLOGIC-02** Features on demand and subscriptions](./OMSP-BUSLOGIC-02.md)
