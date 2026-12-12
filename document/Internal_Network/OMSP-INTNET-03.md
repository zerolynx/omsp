# [OMSP-INTNET-03] Guest Wi-Fi network

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing, Trains | Short range | Stationary, In motion |

## Summary

Many trains and cars offer a Wi-Fi network for passengers. Internet access is provided through a SIM or eSIM in the vehicle or through a connected smartphone. In cars, the same access point is often used by wireless Android Auto and Apple CarPlay.

The manufacturer or the operator is responsible for protecting these networks. Unlike corporate networks, they rarely have firewalls with traffic inspection, proxies or other traditional measures. Trains usually isolate the passenger network in its own segment, while in cars, for reasons of space and cost, the access point is often part of a unit that is also connected to the vehicle's internal network.

## Test Objectives

* Determine whether the network uses strong authentication and encryption.
* Determine whether a passenger can reach other networks or units of the vehicle.
* Determine whether passengers are isolated from each other.
* Determine whether the services of the access point itself are exposed.

## How to Test

### OMSP-INTNET-03.1 Password and protocol

Check the security protocol (WPA2 or WPA3), whether the password is unique per vehicle and strong, and whether it can be changed. In trains, check whether open networks use a captive portal and whether it can be bypassed.

**Expected result.** WPA3, or WPA2 with a strong password unique per vehicle. Default passwords do not follow a predictable pattern (for example, derived from the VIN or the MAC address).

### OMSP-INTNET-03.2 Segmentation

From a client connected to the network, discover the reachable hosts and services, and check whether units of the vehicle (head unit, telematics unit, cameras, train control systems) can be reached.

**Expected result.** The passenger network only gives access to the Internet. No service of the vehicle's internal networks is reachable.

### OMSP-INTNET-03.3 Client isolation

With two test clients, check whether one can reach the other.

**Expected result.** Client isolation is enabled, so passengers cannot reach each other's devices.

### OMSP-INTNET-03.4 Access point services

Check the services exposed by the access point itself (DNS, DHCP, web administration, media servers, CarPlay or Android Auto services) and their configuration.

**Expected result.** Only the required services are exposed to passengers, and administration interfaces are not reachable.

## Remediation

* Use WPA3 or WPA2 with unique strong passwords.
* Isolate the passenger network from the vehicle networks and enable client isolation.
* Expose only the services that passengers need.

## Tools

* [Bettercap](https://www.bettercap.org/), a framework for network reconnaissance and testing of Wi-Fi networks.
* [Nmap](https://nmap.org/), for host discovery and service enumeration.

## References

* ["A Secure Approach to Deploying Wireless Networks". Joseph Matthews. SANS Institute. 2016](https://www.sans.org/white-papers/37342)
