# [OMSP-INFO] Infotainment

## Summary

Infotainment systems are an increasingly valued feature when buying a car, and trains and other public transport include them to make travelling more pleasant. In cars they usually run Android Automotive OS, Linux or QNX on a powerful system on chip, often shared with the instrument cluster through a hypervisor in a cockpit domain controller, and they integrate with the driver's phone through Apple CarPlay, Android Auto or Bluetooth. They show navigation based on GNSS, run applications from a store, include a web browser in many models, offer voice assistants that increasingly rely on large language models and can act on the vehicle, drive one or more screens for the driver and the passengers, and connect to the Internet through the telematics unit or Wi-Fi.

These systems combine hardware and software from many suppliers and are connected to other networks and systems of the vehicle. They are therefore a potential entry point to the most critical parts of the vehicle if they are not properly hardened, as public research and competitions have shown many times, and they store a large amount of personal data of drivers and passengers. In the following controls each asset must be reviewed individually and as part of the whole, to assess the risk it poses to the rest of the system.

The figure shows a simplified infotainment architecture and where each control applies.

```mermaid
flowchart LR
    subgraph HU["Head unit"]
        APPS["Applications<br/>INFO-01"]
        WEB["Web browser<br/>INFO-05"]
        DATA["Personal data storage<br/>INFO-06"]
        VA["AI and voice assistants<br/>INFO-07"]
    end
    PHONE["Phone<br/>CarPlay and Android Auto"] --> HU
    GNSS["GNSS receiver<br/>INFO-03"] --> HU
    NET["Internet through<br/>telematics or Wi-Fi"] --> HU
    MICS["Cabin microphones"] --> VA
    HU --> SCR["Central and passenger screens<br/>INFO-04"]
    HU --> CL["Instrument cluster and<br/>head up display<br/>INFO-02"]
    GW{"Central gateway"} -- "vehicle signals" --> CL
    HU --> GW
```

## Controls

* [**OMSP-INFO-01** Applications](./OMSP-INFO-01.md)
* [**OMSP-INFO-02** Driving information](./OMSP-INFO-02.md)
* [**OMSP-INFO-03** GNSS navigation](./OMSP-INFO-03.md)
* [**OMSP-INFO-04** Screen](./OMSP-INFO-04.md)
* [**OMSP-INFO-05** Web browser](./OMSP-INFO-05.md)
* [**OMSP-INFO-06** Personal data in the vehicle](./OMSP-INFO-06.md)
* [**OMSP-INFO-07** In-vehicle AI and voice assistants](./OMSP-INFO-07.md)
