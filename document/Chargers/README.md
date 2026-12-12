# [OMSP-CHARGE] Chargers

## Summary

A charging station supplies energy to the batteries of battery electric vehicles (BEV) and plug in hybrids (PHEV). Some only provide a socket, while others exchange information with the vehicle and with a back end about the session, the price and the identity of the user.

Charging involves several parties and protocols, and each link must be tested.

| Link | Main protocols |
|---|---|
| Vehicle to charging point | IEC 61851 (basic signalling), DIN SPEC 70121, ISO 15118-2 and ISO 15118-20 (high level communication over power line, including Plug and Charge) |
| Charging point to operator back end | OCPP 1.6 and OCPP 2.0.1, published by the [Open Charge Alliance](https://openchargealliance.org/protocols/open-charge-point-protocol/) |
| Operator to roaming partners | [OCPI](https://evroaming.org/ocpi/), OICP |
| User to charging point | RFID cards, mobile applications, payment terminals |

Many charging points are installed in public places and are therefore physically exposed. In addition, the large number of charging points managed from a single back end means that a vulnerability in that back end can affect the power drawn from the grid at a large scale.

## Controls

* [**OMSP-CHARGE-01** Car](./OMSP-CHARGE-01.md)
* [**OMSP-CHARGE-02** Charger points](./OMSP-CHARGE-02.md)
* [**OMSP-CHARGE-03** ID card and physical token](./OMSP-CHARGE-03.md)
* [**OMSP-CHARGE-04** Mobile charging apps](./OMSP-CHARGE-04.md)
* [**OMSP-CHARGE-05** Charging back end and roaming](./OMSP-CHARGE-05.md)
