# [OMSP-EXTNET-03] Wireless

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing, Trains | Short range | Stationary |

## Summary

Some connected vehicles connect as clients to Wi-Fi networks, either to reach the Internet or to reach controlled networks such as a car sharing or logistics base, a dealership or a train depot. These connections are used to synchronize data and to download large updates that would be slow and expensive over a cellular connection.

Like any computer, these wireless clients support several security protocols (WEP, WPA, WPA2 and WPA3, with personal or enterprise authentication). The way the vehicle chooses networks and validates them determines whether an attacker can impersonate one of them.

This control covers the vehicle acting as a Wi-Fi client. The vehicle acting as an access point for passengers is covered in [OMSP-INTNET-03](../Internal_Network/OMSP-INTNET-03.md).

![OMSP](/images/wireless.png)

Example of the Wi-Fi settings of a Tesla.

## Test Objectives

* Identify the networks the vehicle connects to automatically and the protocols it accepts.
* Determine whether an attacker can impersonate a known network.
* Determine whether the services used over Wi-Fi rely on the network for their security.

## How to Test

### OMSP-EXTNET-03.1 Saved networks and auto join

Review the networks preconfigured by the manufacturer (for example, dealership or factory networks) and whether the vehicle joins them automatically.

**Expected result.** There are no preconfigured networks with shared passwords in production vehicles.

### OMSP-EXTNET-03.2 Network impersonation

In a shielded enclosure, set up an access point with the name of a known network and a different security configuration, and check whether the vehicle connects to it.

**Expected result.** The vehicle does not join a known network if its security type changes, and with WPA2 or WPA3 Enterprise it validates the server certificate.

### OMSP-EXTNET-03.3 Services over Wi-Fi

Once connected, check whether the services the vehicle uses over Wi-Fi (updates, data upload) are protected end to end or rely on the network being trusted.

**Expected result.** All services use TLS with certificate validation, regardless of the network.

### OMSP-EXTNET-03.4 Wireless stack

Check the version of the Wi-Fi driver and firmware against known vulnerabilities.

**Expected result.** The wireless stack is up to date and isolated from safety relevant functions.

## Remediation

* Remove shared preconfigured networks and prefer WPA3.
* Validate server certificates in enterprise networks.
* Protect every service with TLS instead of trusting the network.

## Tools

* [Bettercap](https://www.bettercap.org/), a framework for network reconnaissance and testing of Wi-Fi and Bluetooth LE.
* [Aircrack-ng](https://www.aircrack-ng.org/), a suite to assess Wi-Fi network security.

## References

* ["Exploiting Wi-Fi Stack on Tesla Model S". Tencent Keen Security Lab. 2020](https://keenlab.tencent.com/en/2020/01/02/exploiting-wifi-stack-on-tesla-model-s/)
