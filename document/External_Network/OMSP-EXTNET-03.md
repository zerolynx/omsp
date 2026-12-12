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

## Case Studies

* **Compromise of a head unit through its Wi-Fi module (2020).** Tencent Keen Security Lab found two vulnerabilities in the Wi-Fi firmware and the Wi-Fi driver of the wireless module of the Tesla Model S and combined them to compromise the Linux system of that module from a nearby attacker. Tesla fixed them with a software update. Test cases [OMSP-EXTNET-03.4](#omsp-extnet-034-wireless-stack) and [OMSP-EXTNET-03.8](#omsp-extnet-038-frame-handling-robustness) target the version and the robustness of the wireless stack.
* **Credentials of an internal Wi-Fi link sent in clear on CAN (2021).** In the Mercedes-Benz MBUX platform, the head unit and the telematics unit were connected through a hidden WPA2 network, but the head unit sent its network name and passphrase to the telematics unit in clear over the CAN bus at every start, so anyone with access to that bus could join the link. Test case [OMSP-EXTNET-03.7](#omsp-extnet-037-wi-fi-links-between-vehicle-units) checks how the credentials of these internal links are handled.
* **Enterprise authentication bypass in a common Wi-Fi client (2024).** Mathy Vanhoef and Héloïse Gollier showed that wpa_supplicant, the Wi-Fi client of Android and most Linux systems, let an attacker skip the second phase of PEAP authentication and impersonate a known enterprise network when the client was not configured to validate the server certificate. Test cases [OMSP-EXTNET-03.2](#omsp-extnet-032-network-impersonation) and [OMSP-EXTNET-03.4](#omsp-extnet-034-wireless-stack) would detect the missing validation and the outdated client.
* **SSID confusion (2024).** The same researchers showed that, because the network name is not always authenticated, a client can be tricked into joining a different network that uses the same credentials, for example a second band or another network of the same operator. Test cases [OMSP-EXTNET-03.1](#omsp-extnet-031-saved-networks-and-auto-join) and [OMSP-EXTNET-03.2](#omsp-extnet-032-network-impersonation) cover shared credentials and impersonation of known networks.

## Test Objectives

* Identify the networks the vehicle connects to automatically and the protocols it accepts.
* Determine whether an attacker can impersonate a known network.
* Determine whether the services used over Wi-Fi rely on the network for their security.
* Determine whether the wireless stack is up to date and isolated.
* Determine whether the Wi-Fi client leaks identifiers that allow the vehicle to be tracked.
* Determine whether Wi-Fi links between units of the vehicle are protected with credentials unique per vehicle.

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

**Example.** A table with one row per saved network, with its name, security type, credential type, whether the credential is shared between vehicles and whether the vehicle joins it automatically. A preconfigured dealer service network with a WPA2 passphrase that is identical in every vehicle of the model is a Fail.

**Expected result.** There are no preconfigured networks with shared passwords in production vehicles. Fleet and depot networks use enterprise authentication with a credential per vehicle.

### OMSP-EXTNET-03.2 Network impersonation

**Level.** L2

In a shielded enclosure, set up an access point with the name of a known network and a different security configuration (open, a different security type, an untrusted server certificate), and check whether the vehicle connects to it.

**Evidence.** Behavior of the vehicle for each security configuration offered by the test access point.

**Example.** A result table for a vehicle that has saved an enterprise depot network.

```text
test access point configuration                       vehicle behavior        result
same name, open network                               no connection           PASS
same name, WPA2 Personal                              no connection           PASS
same name, Enterprise, certificate from unknown CA    identity and password   FAIL
                                                      sent to the server
same name, Enterprise, trusted CA, wrong server name  no connection           PASS
```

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

**Example.** A capture over five ignition cycles in which the vehicle sends probe requests containing the names HOME_NET_A and DEPOT_B from the same globally unique MAC address every time. Both the network names and the stable address are findings, because together they let anyone with a receiver recognize the vehicle and learn where it is usually parked.

**Expected result.** The vehicle does not broadcast the names of its saved networks, and it uses randomized MAC addresses for scanning and, where possible, for connections.

### OMSP-EXTNET-03.6 Supported security modes

**Level.** L2

Check which security modes the Wi-Fi client accepts, including WEP, WPA with TKIP, open networks, WPA3 transition mode and the use of Protected Management Frames, and whether sensitive services are used on open or weakly protected networks.

**Evidence.** Matrix of security modes and the behavior of the vehicle with each one.

**Example.** A matrix with one row per security mode offered by the test access point (open, WEP, WPA with TKIP, WPA2 Personal without Protected Management Frames, WPA3 transition mode, WPA3 Personal) and columns for whether the vehicle connects, whether Protected Management Frames are negotiated and which services the vehicle uses on that network.

**Expected result.** WEP and TKIP are refused, Protected Management Frames are used whenever the network supports them, and sensitive services are not used on open networks unless they are protected end to end.

### OMSP-EXTNET-03.7 Wi-Fi links between vehicle units

**Level.** L2

Some vehicles use Wi-Fi between their own units, for example between the head unit and the telematics unit, or for wireless phone projection. Check how the credentials of these links are generated, where they are stored and transmitted (internal buses, logs, diagnostic exports), whether they are unique per vehicle, and which services each unit exposes on the link.

**Evidence.** List of internal Wi-Fi links with their security mode, the origin of their credentials, every place where the credentials were found and the services reachable on each link.

**Example.** A finding recorded as "network name and passphrase of the link between the head unit and the TCU sent in clear in a CAN message at every start, readable by any node of that bus, giving access to the services of both units on the link".

**Expected result.** Credentials are unique per vehicle, generated in the vehicle and kept in protected storage, they never appear in clear on internal buses, in logs or in exported files, the link uses WPA3 or WPA2 with Protected Management Frames, and each unit only exposes the services the link needs.

### OMSP-EXTNET-03.8 Frame handling robustness

**Level.** L3

In a shielded enclosure, run an open source Wi-Fi test suite against the Wi-Fi client of the vehicle to check how it handles malformed, fragmented and aggregated frames, frames sent before the connection is fully established and other cases known from public research on Wi-Fi design and implementation flaws.

**Evidence.** Test suite and version used, the list of tests run, and the reaction of the Wi-Fi client, its firmware and the host unit to each test.

**Example.** A table with one row per test of the suite and the verdict for the vehicle. Any test reported as vulnerable, and any crash or restart of the Wi-Fi firmware or of the head unit during the run, is a finding.

**Expected result.** The Wi-Fi client rejects malformed and unexpected frames, none of the known design and implementation flaws are present, and the tests do not crash or restart the Wi-Fi firmware or the host unit.

## Remediation

* Remove shared preconfigured networks and use enterprise authentication with a credential per vehicle for fleet networks.
* Prefer WPA3, require Protected Management Frames and refuse WEP and TKIP.
* Validate server certificates and server names in enterprise networks.
* Protect every service with TLS instead of trusting the network.
* Keep the wireless firmware and driver updated, and randomize MAC addresses while scanning.
* Generate the credentials of internal Wi-Fi links in each vehicle and never send them in clear over internal buses or write them to logs.
* Use a different credential, or a different server name in enterprise networks, for each network the vehicle trusts.
* Test the Wi-Fi stack against known design and implementation flaws before release and after each update of the firmware or driver.

## Tools

* [Aircrack-ng](https://github.com/aircrack-ng/aircrack-ng), a suite to assess Wi-Fi network security.
* [Bettercap](https://www.bettercap.org/), a framework for network reconnaissance and testing of Wi-Fi and Bluetooth LE.
* [hostapd](https://w1.fi/hostapd/), an access point daemon to build test access points with any security mode.
* [Kismet](https://www.kismetwireless.net/), a passive wireless sniffer and monitor.
* [Wireshark](https://www.wireshark.org/), to analyze captured Wi-Fi traffic.
* [FragAttacks test tool](https://github.com/vanhoefm/fragattacks), an open source tool to test Wi-Fi clients and access points against the FragAttacks flaws.

## References

* ["Exploiting Wi-Fi Stack on Tesla Model S". Tencent Keen Security Lab. 2020](https://keenlab.tencent.com/en/2020/01/02/exploiting-wifi-stack-on-tesla-model-s/)
* ["FragAttacks: Security flaws in all Wi-Fi devices". Mathy Vanhoef. 2021](https://www.fragattacks.com/)
* ["Dragonblood: Analysing WPA3's Dragonfly Handshake". Mathy Vanhoef and Eyal Ronen. 2019](https://wpa3.mathyvanhoef.com/)
* ["Wi-Fi Security". Wi-Fi Alliance](https://www.wi-fi.org/security)
* ["Train Topology Discovery Protocol (TTDP) over Dual-Band WLAN-Based Train Communication Network". Shinkwang Kang and Jaehyun Park. The Journal of Korean Institute of Communications and Information Sciences. 2017](https://koreascience.or.kr/article/JAKO201718836884188.page)
* ["Experimental Security Assessment of Mercedes-Benz Cars". Tencent Keen Security Lab. 2021](https://keenlab.tencent.com/en/2021/05/12/Tencent-Security-Keen-Lab-Experimental-Security-Assessment-on-Mercedes-Benz-Cars/)
* ["New WiFi Authentication Vulnerabilities Discovered". Top10VPN and Mathy Vanhoef. 2024](https://www.top10vpn.com/research/wifi-vulnerabilities/)
* ["SSID Confusion. Making Wi-Fi Clients Connect to the Wrong Network". Héloïse Gollier and Mathy Vanhoef. ACM WiSec. 2024](https://papers.mathyvanhoef.com/wisec2024.pdf)
