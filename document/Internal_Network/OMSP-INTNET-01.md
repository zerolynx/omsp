# [OMSP-INTNET-01] Physical access to network

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Cars, Connected cars, Car sharing, Trains | Physical | Stationary |

## Summary

The logical security of a network ultimately depends on the physical security of the place where its devices are installed. In buildings, network switches are protected inside cabinets or rooms, with anything from a simple lock to an armored door with multi factor authentication.

In trains, this must be considered when designing the internal layout. Network equipment should be installed in locked racks or cabinets, out of the reach of passengers, and the connectors in passenger areas should not give access to operational networks.

In cars there are several entry points to the internal network. Some are inside the cabin, such as the OBD-II port under the dashboard, while others are outside, such as the wiring that reaches the headlights, the side mirrors, the bumpers or the radar sensors. Researchers have shown that cars can be stolen by connecting to the CAN bus through the wiring of a headlight, without opening the vehicle.

## Test Objectives

* Identify every point where the internal network can be physically reached, from inside and outside the vehicle.
* Determine which networks and units are reachable from each point.
* Determine whether connecting a device to these points is detected.

## How to Test

### OMSP-INTNET-01.1 Access points inventory

With the wiring diagrams and a physical inspection, list every connector and cable through which a network can be reached, such as diagnostic ports, connectors behind panels, wiring of exterior lights, mirrors, sensors and charging inlets, and in trains, network sockets and cabinets.

**Expected result.** The inventory matches the documentation, and no point outside the cabin gives access to networks with safety relevant traffic.

### OMSP-INTNET-01.2 Reachable networks

At each point, connect a passive monitoring device and identify the network and the traffic visible from it.

**Expected result.** Exterior points only reach networks with their own local traffic, and the gateway does not forward messages from these networks to critical domains.

### OMSP-INTNET-01.3 Tamper detection

Check whether disconnecting a unit, connecting an extra device or opening a cabinet is detected and logged.

**Expected result.** The vehicle detects the disappearance of expected units and the presence of unexpected traffic, and in trains, cabinets have intrusion detection.

## Remediation

* Do not route networks with safety relevant traffic to exterior components.
* Authenticate messages between units so that physical access to a cable is not enough to control the vehicle.
* Protect cabinets and connectors in trains with locks and intrusion detection.

## Tools

* [can-utils](https://github.com/linux-can/can-utils), Linux tools to capture CAN traffic.
* CAN interfaces such as CANable, PCAN-USB or PiCAN boards.

## References

* ["CAN Injection: keyless car theft". Ken Tindell, Canis Automotive Labs. 2023](https://kentindell.github.io/2023/04/03/can-injection/)
