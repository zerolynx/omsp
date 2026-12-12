# [OMSP-CONTROL] Control Core

## Summary

The control core of a vehicle is the set of computers in its internal network that take the decisions and run the automatic actions of the vehicle. Its design depends largely on the manufacturer and the type of vehicle.

Traditionally, control has been distributed among many specialized ECUs connected to one or more buses. Newer vehicles are moving to zonal and centralized architectures, in which a few high performance computers run most of the functions as software, and zonal controllers connect the sensors and actuators of each area of the vehicle. In trains, the control core is the Train Control and Management System (TCMS) together with the on board signalling equipment.

Whatever the architecture, the control units must be protected against physical extraction of their firmware and keys, which is the subject of the third control in this category.

## Controls

* [**OMSP-CONTROL-01** Distributed control core](./OMSP-CONTROL-01.md)
* [**OMSP-CONTROL-02** Centralized control core](./OMSP-CONTROL-02.md)
* [**OMSP-CONTROL-03** Debug interfaces and firmware protection](./OMSP-CONTROL-03.md)
