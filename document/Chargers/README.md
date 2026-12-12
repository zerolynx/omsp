# [OMSP-CHARGE] Chargers

## Summary

Electric vehicles are charged either with alternating current (AC), where the charger inside the vehicle converts the energy, or with direct current (DC), where the charging point converts it and the vehicle only controls the process. In both cases the vehicle, the charging point and several back ends exchange data about the identity of the user, the price, the energy requested and the power that can be delivered. With Plug and Charge the vehicle itself identifies the contract that pays for the session, and with bidirectional charging the vehicle can also return energy to a building or to the grid.

Charging involves several parties and protocols, and each link must be tested.

| Link | Main protocols |
|---|---|
| Vehicle to charging point | IEC 61851-1 basic signalling over the control pilot, then DIN SPEC 70121, ISO 15118-2 or ISO 15118-20 over power line communication, including Plug and Charge and bidirectional power transfer. The Megawatt Charging System for heavy vehicles carries ISO 15118-20 over Ethernet, and the North American SAE J3400 connector (NACS) uses the same communication stack as CCS. |
| Charging point to operator back end | OCPP 1.6, OCPP 2.0.1 (also published as IEC 63584) and OCPP 2.1, published by the [Open Charge Alliance](https://openchargealliance.org/protocols/open-charge-point-protocol/). |
| Operator to mobility service providers | [OCPI](https://evroaming.org/ocpi/) 2.2.1 and 2.3.0, OICP and other roaming protocols, directly or through a roaming hub. |
| Plug and Charge trust | The ISO 15118 public key infrastructure, with V2G, vehicle manufacturer, mobility operator and charging point operator certificates. |
| User to charging point | RFID cards, mobile applications, payment card terminals and QR codes for ad hoc payment. |
| Grid to operator back end | Smart charging limits from grid operators, aggregators or energy management systems, for example through OpenADR, IEEE 2030.5 or EEBus. |

Regulation is shaping these systems. In the European Union, the Alternative Fuels Infrastructure Regulation (AFIR, Regulation (EU) 2023/1804) requires that public charging points deployed since 13 April 2024 accept ad hoc payment with a widely used payment instrument, that all public charging points are digitally connected, and that new or renovated ones support smart charging. A delegated regulation adopted in 2025 requires ISO 15118-20 at public charging points installed or renovated from 1 January 2027, and operators of charging points are in the scope of the NIS2 Directive as a sector of high criticality.

Many charging points are installed in public places and are therefore physically exposed, and home chargers sit on networks that their manufacturer does not control. In addition, a single back end can control thousands of charging points, so a vulnerability in that back end can change the power drawn from the grid at a large scale.

The figure shows the charging ecosystem and where each control applies.

```mermaid
flowchart LR
    EV["Electric vehicle<br/>CHARGE-01"] -- "IEC 61851 and ISO 15118<br/>over the charging cable" --> CP["Charging point<br/>CHARGE-02"]
    CARD["RFID card, QR code<br/>or payment card<br/>CHARGE-03"] --> CP
    APP["User app and<br/>home charger app<br/>CHARGE-04"] -- "Bluetooth or local network" --> CP
    CP -- "OCPP over TLS<br/>CHARGE-02, CHARGE-05" --> CSMS["Charging station<br/>management system<br/>CHARGE-05"]
    APP -- "HTTPS API<br/>CHARGE-04" --> EMSP["Mobility service<br/>provider<br/>CHARGE-05"]
    CSMS -- "OCPI" --> HUB["Roaming hub<br/>CHARGE-05"]
    HUB -- "OCPI" --> EMSP
    PKI["Plug and Charge PKI<br/>CHARGE-01, CHARGE-05"] -.-> EV
    PKI -.-> CSMS
    GRID["Grid operator or<br/>energy management"] -- "Smart charging limits<br/>CHARGE-05" --> CSMS
```

## Controls

* [**OMSP-CHARGE-01** Vehicle charging interface](./OMSP-CHARGE-01.md)
* [**OMSP-CHARGE-02** Charging points](./OMSP-CHARGE-02.md)
* [**OMSP-CHARGE-03** Identification cards and tokens](./OMSP-CHARGE-03.md)
* [**OMSP-CHARGE-04** Mobile charging apps](./OMSP-CHARGE-04.md)
* [**OMSP-CHARGE-05** Charging back end and roaming](./OMSP-CHARGE-05.md)
