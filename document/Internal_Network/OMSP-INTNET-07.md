# [OMSP-INTNET-07] Automotive Ethernet

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars | Physical | Stationary |

## Summary

Newer vehicles use automotive Ethernet as the backbone between domain or zonal controllers, cameras, the head unit and the central computers. It uses single pair physical layers (such as 100BASE-T1 and 1000BASE-T1) and carries IP traffic, service oriented protocols such as SOME/IP, time synchronization (gPTP) and audio and video streams. Because it is IP based, many attacks known from IT networks apply, but standard network adapters cannot connect directly to the single pair cables.

Links can be protected with MACsec (IEEE 802.1AE) and switches integrated in control units can filter traffic between ports and VLANs.

## Test Objectives

* Identify the Ethernet segments, VLANs and units of the vehicle.
* Determine whether services, especially SOME/IP services, authenticate their clients.
* Determine whether a device connected to a link can join the network.
* Determine whether time synchronization can be manipulated.

## How to Test

### OMSP-INTNET-07.1 Topology

Using a media converter from automotive Ethernet to standard Ethernet, capture traffic on each accessible link and identify hosts, VLANs and protocols.

**Expected result.** The topology matches the documentation, and links carrying sensitive traffic are encrypted with MACsec.

### OMSP-INTNET-07.2 Service discovery

Identify the SOME/IP and other services offered on each segment, and check whether a client can subscribe to events or call methods without authorization.

**Expected result.** Access to services is restricted by the switch configuration and, for sensitive services, by authentication.

### OMSP-INTNET-07.3 Device admission

Insert a device in a link and check whether it can communicate with other units.

**Expected result.** MACsec or switch port configuration prevents unknown devices from communicating.

### OMSP-INTNET-07.4 Time synchronization

On a bench, check whether a device can announce itself as the time master and change the time of other units.

**Expected result.** Only the designated time master is accepted, and time jumps are detected.

## Remediation

* Use MACsec on links that carry safety relevant traffic.
* Filter traffic in switches by port, VLAN and service.
* Authenticate access to sensitive SOME/IP services.

## Tools

* An automotive Ethernet media converter (100BASE-T1 or 1000BASE-T1 to standard Ethernet).
* [Wireshark](https://www.wireshark.org/), which includes SOME/IP and gPTP dissectors.
* [Scapy automotive layers](https://scapy.readthedocs.io/en/latest/layers/automotive.html), which include SOME/IP support.

## References

* ["SOME/IP Protocol Specification". AUTOSAR](https://www.autosar.org/fileadmin/standards/R23-11/FO/AUTOSAR_FO_PRS_SOMEIPProtocol.pdf)
