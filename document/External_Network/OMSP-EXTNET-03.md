# [OMSP-EXTNET-03] Wireless

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing, Trains |
| Attack vector | Short range |
| Vehicle state | Stationary |
| Typical impact | Operational, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

Many connected vehicles connect as clients to Wi-Fi networks, either to reach the Internet through the owner's home network or to reach controlled networks such as a car sharing or logistics base, a dealership, a factory or a train depot. These connections are used to download large software updates and map data, to upload logs and camera recordings, and in trains to offload CCTV footage, update passenger information systems and synchronize maintenance data, which would be slow and expensive over a cellular connection.

Like any computer, the vehicle's Wi-Fi client supports several security protocols. WEP and WPA with TKIP are broken and must not be used. WPA2 Personal uses a pre-shared key, WPA3 Personal replaces it with the Simultaneous Authentication of Equals (SAE) handshake and makes Protected Management Frames mandatory, and WPA2 and WPA3 Enterprise authenticate each client with 802.1X and an EAP method such as EAP-TLS, in which the client must validate the certificate of the authentication server. The way the vehicle stores networks, chooses which one to join and validates it determines whether an attacker can impersonate one of them, and services that trust the network instead of protecting themselves with TLS are exposed to anyone who controls it.

The Wi-Fi chip runs its own firmware and is driven by a kernel driver of the head unit or the telematics unit, so the wireless stack is also attack surface. Public research has shown remote code execution in the Wi-Fi firmware and driver of production vehicles, and design flaws in Wi-Fi itself, such as the FragAttacks, have affected almost every device.

This control covers the vehicle acting as a Wi-Fi client. The vehicle acting as an access point for passengers is covered in [OMSP-INTNET-03](../Internal_Network/OMSP-INTNET-03.md), and wireless phone projection with CarPlay and Android Auto in [OMSP-INFO-01](../Infotainment/OMSP-INFO-01.md).

The figure shows the networks a vehicle usually joins and the position of an attacker who impersonates one of them.

```mermaid
flowchart LR
    V["Vehicle Wi-Fi client<br/>head unit or TCU"] -- "WPA2 or WPA3 Personal" --> HOME["Owner home network"]
    V -- "WPA2 or WPA3 Enterprise" --> DEPOT["Depot, dealer or<br/>factory network"]
    ROGUE["Rogue access point<br/>with a known network name"] -. "impersonation" .-> V
    HOME --> NET["Internet"]
    DEPOT --> NET
    NET -- "TLS with certificate validation" --> BE["Update and data services"]
```

![OMSP](../../images/wireless.png)

Example of the Wi-Fi settings of a Tesla.

## Threats

* Impersonation of a known network to intercept or manipulate the traffic of the vehicle.
* Shared credentials of preconfigured dealer, factory or depot networks extracted from one vehicle and used against the whole fleet.
* Services that rely on the network being trusted, such as updates or data uploads without TLS.
* Remote code execution through vulnerabilities in the Wi-Fi firmware or driver.
* Tracking of the vehicle through its MAC address or the names of the networks it searches for.

## Test Objectives

* Identify the networks the vehicle connects to automatically and the protocols it accepts.
* Determine whether an attacker can impersonate a known network.
* Determine whether the services used over Wi-Fi rely on the network for their security.
* Determine whether the wireless stack is up to date and isolated.
* Determine whether the Wi-Fi client leaks identifiers that allow the vehicle to be tracked.

## Before You Start

* **Access.** A test vehicle, and the credentials and configuration of the depot or dealer networks that are in scope.
* **Information.** Wi-Fi chipset, driver and firmware versions, the list of preconfigured networks and the services used over Wi-Fi.
* **Equipment.** A Wi-Fi adapter that supports monitor mode, a laboratory access point that can be configured with different security modes, and an intercepting proxy.
* **Safety.** Run impersonation tests inside a shielded enclosure or in a location where no other client can join the test access point, and never impersonate networks of third parties.

## How to Test

### OMSP-EXTNET-03.1 Saved networks and auto join

**Level.** L2

Review the networks preconfigured by the manufacturer or the operator (for example, dealership, factory or depot networks), how their credentials are stored, and whether the vehicle joins them automatically.

**Evidence.** List of preconfigured networks with their security type and whether the credentials are shared between vehicles.

**Expected result.** There are no preconfigured networks with shared passwords in production vehicles. Fleet and depot networks use enterprise authentication with a credential per vehicle.

### OMSP-EXTNET-03.2 Network impersonation

**Level.** L2

In a shielded enclosure, set up an access point with the name of a known network and a different security configuration (open, a different security type, an untrusted server certificate), and check whether the vehicle connects to it.

**Evidence.** Behavior of the vehicle for each security configuration offered by the test access point.

**Expected result.** The vehicle does not join a known network if its security type changes, and with WPA2 or WPA3 Enterprise it validates the server certificate and the server name before sending any credential.

### OMSP-EXTNET-03.3 Services over Wi-Fi

**Level.** L2

Once connected to a network controlled by the tester, check whether the services the vehicle uses over Wi-Fi (updates, map downloads, data and video upload, time synchronization) are protected end to end or rely on the network being trusted.

**Evidence.** Captured traffic for each service and the result of presenting an untrusted certificate.

**Expected result.** All services use TLS with certificate validation, or an equivalent end to end protection, regardless of the network.

### OMSP-EXTNET-03.4 Wireless stack

**Level.** L2

Check the versions of the Wi-Fi driver and firmware against the security bulletins of the chipset vendor and known vulnerabilities, and check whether the wireless stack runs isolated from safety relevant functions.

**Evidence.** Chipset model, driver and firmware versions, applicable vulnerabilities and the architecture of the unit that hosts the Wi-Fi client.

**Expected result.** The wireless stack is up to date, updated through the secure update process, and isolated from safety relevant functions.

### OMSP-EXTNET-03.5 Probe requests and identifiers

**Level.** L1

With a passive capture near the vehicle, check whether the vehicle sends probe requests that include the names of its saved networks, and whether it uses a stable MAC address while scanning or connecting.

**Evidence.** Captured probe requests with the network names and MAC addresses observed over several ignition cycles.

**Expected result.** The vehicle does not broadcast the names of its saved networks, and it uses randomized MAC addresses for scanning and, where possible, for connections.

### OMSP-EXTNET-03.6 Supported security modes

**Level.** L2

Check which security modes the Wi-Fi client accepts, including WEP, WPA with TKIP, open networks, WPA3 transition mode and the use of Protected Management Frames, and whether sensitive services are used on open or weakly protected networks.

**Evidence.** Matrix of security modes and the behavior of the vehicle with each one.

**Expected result.** WEP and TKIP are refused, Protected Management Frames are used whenever the network supports them, and sensitive services are not used on open networks unless they are protected end to end.

## Remediation

* Remove shared preconfigured networks and use enterprise authentication with a credential per vehicle for fleet networks.
* Prefer WPA3, require Protected Management Frames and refuse WEP and TKIP.
* Validate server certificates and server names in enterprise networks.
* Protect every service with TLS instead of trusting the network.
* Keep the wireless firmware and driver updated, and randomize MAC addresses while scanning.

## Tools

* [Aircrack-ng](https://github.com/aircrack-ng/aircrack-ng), a suite to assess Wi-Fi network security.
* [Bettercap](https://www.bettercap.org/), a framework for network reconnaissance and testing of Wi-Fi and Bluetooth LE.
* [hostapd](https://w1.fi/hostapd/), an access point daemon to build test access points with any security mode.
* [Kismet](https://www.kismetwireless.net/), a passive wireless sniffer and monitor.
* [Wireshark](https://www.wireshark.org/), to analyze captured Wi-Fi traffic.

## References

* ["Exploiting Wi-Fi Stack on Tesla Model S". Tencent Keen Security Lab. 2020](https://keenlab.tencent.com/en/2020/01/02/exploiting-wifi-stack-on-tesla-model-s/)
* ["FragAttacks: Security flaws in all Wi-Fi devices". Mathy Vanhoef. 2021](https://www.fragattacks.com/)
* ["Dragonblood: Analysing WPA3's Dragonfly Handshake". Mathy Vanhoef and Eyal Ronen. 2019](https://wpa3.mathyvanhoef.com/)
* ["Wi-Fi Security". Wi-Fi Alliance](https://www.wi-fi.org/security)
* ["Train Topology Discovery Protocol (TTDP) over Dual-Band WLAN-Based Train Communication Network". Shinkwang Kang and Jaehyun Park. The Journal of Korean Institute of Communications and Information Sciences. 2017](https://koreascience.or.kr/article/JAKO201718836884188.page)
