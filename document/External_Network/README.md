# [OMSP-EXTNET] External Network

## Summary

Connected vehicles contain one or more systems that connect them to the Internet, to the manufacturer's back end and to other road users, to provide services such as emergency calls (eCall), remote control from a mobile application, real time traffic information, data sharing with third parties and over the air software updates. In cars, the telematics control unit (TCU) holds a 4G or 5G modem with an embedded SIM, the head unit or the TCU can join Wi-Fi networks, and some models carry a V2X unit that talks directly with other vehicles and road side units. In trains, the on board equipment communicates with the traffic control center and the signalling system through railway radio (GSM-R today and FRMCS, based on 5G, from around 2030), and with depots through cellular and wireless networks.

Every one of these links is an entry point that can be reached without touching the vehicle, and several of them reach every vehicle of a fleet at once. A flaw in a back end API, in the update chain or in the configuration of the cellular connection can affect millions of vehicles, which is why UN Regulations No. 155 and No. 156 pay special attention to back end servers, communication channels and update procedures.

In this category the tester reviews the hardware and software that connect the vehicle to external networks, the back end services the vehicle talks to, the mobile applications that interact with it, the update process that changes its software and the direct communications with other vehicles and the infrastructure.

The figure shows the external links of a connected vehicle and where each control applies.

```mermaid
flowchart LR
    subgraph VEH["Vehicle"]
        TCU["Telematics unit<br/>cellular modem and eSIM<br/>EXTNET-01"]
        WIFI["Wi-Fi client<br/>EXTNET-03"]
        UPD["Update master<br/>EXTNET-05"]
        V2X["V2X unit<br/>EXTNET-06"]
        TCU --- UPD
        WIFI --- UPD
    end
    TCU -- "4G and 5G" --> MNO["Mobile network operator"]
    MNO -- "private APN" --> BE["Telematics back end and APIs<br/>EXTNET-04"]
    WIFI -- "home or depot network" --> BE
    OTA["Update servers<br/>EXTNET-05"] --> BE
    APP["Remote control apps<br/>EXTNET-02"] -- "Internet" --> BE
    V2X -- "ITS-G5 or C-V2X" --> RSU["Other vehicles and<br/>road side units"]
```

## Controls

* [**OMSP-EXTNET-01** Cellular connection](./OMSP-EXTNET-01.md)
* [**OMSP-EXTNET-02** Remote control apps](./OMSP-EXTNET-02.md)
* [**OMSP-EXTNET-03** Wireless](./OMSP-EXTNET-03.md)
* [**OMSP-EXTNET-04** Telematics back end and APIs](./OMSP-EXTNET-04.md)
* [**OMSP-EXTNET-05** Over the air updates](./OMSP-EXTNET-05.md)
* [**OMSP-EXTNET-06** V2X communications](./OMSP-EXTNET-06.md)
