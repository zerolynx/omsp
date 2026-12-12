# [OMSP-EXTNET-01] Cellular connection

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing, Trains | Short range, Remote | Stationary, In motion |

## Summary

Any system that needs connectivity everywhere and at any time uses cellular technologies (4G LTE, 5G and, in older vehicles, 2G and 3G). In cars, the telematics control unit (TCU) contains the cellular modem and connects the vehicle to the manufacturer's back end. In trains, cellular networks are used for passenger services and operational data, while railway radio (GSM-R, to be replaced by FRMCS, which is based on 5G) carries voice and signalling data with the control center.

This connectivity makes vehicles that used to be isolated reachable from the network, which increases their attack surface.

![OMSP](/images/carmodem.PNG)

Example of a car modem. Image from volvocars.com.

## Test Objectives

* Identify the cellular technologies, bands and SIM profiles used by the vehicle.
* Determine whether the vehicle can be forced to use a less secure technology.
* Determine whether services of the vehicle are reachable from the cellular network.
* Determine whether the vehicle accepts commands or configuration received by SMS without authentication.

## How to Test

Every test in this control that involves transmitting on cellular frequencies must be run inside a shielded enclosure or with a cabled setup, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

### OMSP-EXTNET-01.1 Network downgrade

In a shielded enclosure with a test base station, check whether the modem connects to 2G or to a base station that does not authenticate itself.

**Expected result.** 2G is disabled where the region allows it, and the modem only connects using technologies with mutual authentication (4G or 5G).

### OMSP-EXTNET-01.2 Exposure on the cellular network

Check which IP address and APN the TCU uses and whether any service of the vehicle is reachable from the operator's network or from the Internet.

**Expected result.** The vehicle uses a private APN, it is not reachable from the Internet and it does not accept inbound connections on the cellular interface.

### OMSP-EXTNET-01.3 SMS and wake up messages

Many TCUs are woken up by SMS before connecting to the back end. Check which SMS messages the TCU accepts, from which senders, and whether they carry commands or configuration.

**Expected result.** SMS messages are only used as a trigger to connect to the back end, and any command they carry is authenticated.

### OMSP-EXTNET-01.4 Identity and SIM protection

Check whether the SIM or eSIM can be removed or read and used outside the vehicle, and whether the back end detects it.

**Expected result.** The SIM is locked to the TCU, and the back end detects a change of IMEI or SIM.

## Remediation

* Disable 2G and 3G where possible.
* Use a private APN and refuse inbound connections on the cellular interface.
* Authenticate every command, regardless of the channel used to deliver it.

## Tools

* [Osmocom](https://osmocom.org/) projects (OsmoBTS, OsmoBSC, OsmoMSC, OsmoHLR), to build a 2G test network in the laboratory.
* [srsRAN Project](https://www.srsran.com/) and [Open5GS](https://open5gs.org/), to build 4G and 5G test networks in the laboratory.

## References

* ["The European Rail Traffic Management System (ERTMS)". European Union Agency for Railways](https://www.era.europa.eu/domains/infrastructure/european-rail-traffic-management-system-ertms_en)
* ["Modelling and Simulation of ERTMS for Current and Future Mobile Technologies". Christian Pinedo and Marina Aguado. International Journal of Vehicular Technology. 2015](https://www.hindawi.com/journals/ijvt/2015/912417/)
* ["Train Topology Discovery Protocol (TTDP) over Dual-Band WLAN-Based Train Communication Network". Shinkwang Kang and Jaehyun Park. The Journal of Korean Institute of Communications and Information Sciences. 2017](https://koreascience.or.kr/article/JAKO201718836884188.page)
