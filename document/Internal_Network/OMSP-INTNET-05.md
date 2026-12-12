# [OMSP-INTNET-05] Network electronics

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Trains | Physical | Stationary |

## Summary

Like any computer network, vehicle networks need switching devices to connect their elements (control units, sensors, actuators). Depending on the architecture, these can be very similar to those in an IT network, such as Ethernet switches with RJ45 connectors, industrial Ethernet switches with M12 connectors, automotive Ethernet switches integrated in a control unit, or devices that are unusual from an IT point of view, such as CAN gateways or train bus gateways.

## Test Objectives

* Identify the switches, routers and gateways of the vehicle and their management interfaces.
* Determine whether management interfaces require authentication and use secure protocols.
* Determine whether unused ports are disabled.
* Determine whether only legitimate devices can connect to the network.

## How to Test

### OMSP-INTNET-05.1 Management interfaces

Identify the management interfaces of each device (SSH, Telnet, HTTP, SNMP, serial console) and check their authentication and the protocols used.

**Expected result.** Management requires unique strong credentials, uses encrypted protocols, and is only reachable from a dedicated management network or not at all.

### OMSP-INTNET-05.2 Unused ports

Check whether physically accessible ports that are not in use are disabled, both physically and in the configuration.

**Expected result.** Unused ports are disabled.

### OMSP-INTNET-05.3 Device admission

Connect an unknown device to a free or disconnected port and check whether it gets network access.

**Expected result.** Only authorized devices are admitted, for example with static port configuration, 802.1X or MACsec.

### OMSP-INTNET-05.4 Segmentation

Review the VLAN configuration and the filtering between segments of different criticality.

**Expected result.** Segments are separated as documented, and traffic between them is filtered.

## Remediation

* Disable management interfaces or restrict them to a management network.
* Disable unused ports and authenticate devices.
* Segment networks by criticality.

## Tools

* [Nmap](https://nmap.org/), for host discovery and service enumeration.
* M12 to RJ45 adapters for train networks (see [OMSP-INTNET-02](./OMSP-INTNET-02.md)).

## References

* ["CLC/TS 50701 Railway applications. Cybersecurity". CENELEC](https://www.cencenelec.eu/)
