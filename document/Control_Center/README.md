# [OMSP-CONTROL] Control Core

## Summary

The control core of a vehicle is the set of computers in its internal network that take the decisions and run the automatic actions of the vehicle. Its design depends largely on the manufacturer, the type of vehicle and its age.

Traditionally, control has been distributed among many specialized ECUs grouped by domain and connected through buses to a central gateway. Newer vehicles are moving to centralized and zonal architectures, often called software defined vehicles, in which a few high performance computers run most of the functions as software, separated by hypervisors, and zonal controllers connect the sensors and actuators of each area of the vehicle through an automotive Ethernet backbone. In trains, the control core is the Train Control and Management System (TCMS) together with the on board signalling equipment.

Whatever the architecture, every control unit is a circuit board that must be protected against the physical extraction of its firmware and keys, and must only run software signed by the manufacturer, which is the subject of the third control in this category. Because no vehicle can be made immune to every attack, the fourth control checks that attacks on the vehicles in the field are detected, logged and reported to a vehicle security operations center, and that the manufacturer or the operator responds to them, as UN Regulation No. 155 requires.

The figure shows both architectures and where each control applies.

```mermaid
flowchart LR
    subgraph DIST["Distributed architecture<br/>CONTROL-01"]
        GW1["Central gateway"] --- E1["Powertrain ECUs"]
        GW1 --- E2["Chassis ECUs"]
        GW1 --- E3["Body ECUs"]
        GW1 --- E4["Head unit and<br/>telematics unit"]
    end
    subgraph CENT["Centralized and zonal architecture<br/>CONTROL-02"]
        HPC["Central computers<br/>with hypervisor"] --- Z1["Front zonal controller"]
        HPC --- Z2["Rear zonal controller"]
        HPC --- TCU["Telematics unit"]
    end
    BOARD["Every unit board<br/>debug ports, memories,<br/>secure boot and keys<br/>CONTROL-03"] -.-> GW1
    BOARD -.-> HPC
    MON["Security monitoring<br/>intrusion detection, event logs,<br/>VSOC and incident response<br/>CONTROL-04"] -.-> GW1
    MON -.-> HPC
```

## Controls

* [**OMSP-CONTROL-01** Distributed control core](./OMSP-CONTROL-01.md)
* [**OMSP-CONTROL-02** Centralized control core](./OMSP-CONTROL-02.md)
* [**OMSP-CONTROL-03** Debug interfaces and firmware protection](./OMSP-CONTROL-03.md)
* [**OMSP-CONTROL-04** Vehicle security monitoring and incident response](./OMSP-CONTROL-04.md)
