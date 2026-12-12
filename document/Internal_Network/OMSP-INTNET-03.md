# [OMSP-INTNET-03] Guest Wi-Fi network

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing, Trains |
| Attack vector | Short range |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Operational, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

Many cars and trains offer a Wi-Fi network to their occupants. In cars, the access point is usually built into the telematics control unit or the infotainment head unit and shares its cellular modem and embedded SIM or eSIM. The same radio is used by wireless Apple CarPlay and Android Auto, in which the phone joins the car's access point after a first exchange over Bluetooth, and sometimes by mobile applications that control the vehicle directly over Wi-Fi. Many vehicles also act as Wi-Fi clients, joining the owner's home network or a workshop network to download updates. In trains, the passenger Wi-Fi is a separate system of access points in each car, connected through the train backbone to a mobile communication gateway with several cellular links, usually with a captive portal and an on board entertainment portal. It often shares switches and cabling with CCTV, passenger information and sometimes the Train Control and Management System (TCMS), separated by VLANs.

The manufacturer or the operator is responsible for protecting these networks, and they rarely have the firewalls with traffic inspection, proxies and monitoring of corporate networks. In cars, for reasons of space and cost, the access point runs on a unit that is also connected to the internal networks of the vehicle, so any service reachable from Wi-Fi is a possible path from the passenger seat, or from a parking lot, to the vehicle internals. Published research shows the risk. The Mitsubishi Outlander PHEV protected the Wi-Fi network through which its app controlled the car with a pre-shared key that was too short and simple, and researchers recovered it in a few days. Tencent Keen Security Lab reached the CAN bus of a Tesla Model S in 2016 by imitating a Wi-Fi network preconfigured in the car, which the car joined automatically, and exploiting a browser vulnerability.

WPA3-Personal replaces the pre-shared key handshake of WPA2 with Simultaneous Authentication of Equals (SAE), which resists offline dictionary attacks against captured handshakes, and makes Protected Management Frames mandatory. Open passenger networks can use Wi-Fi Enhanced Open (OWE), which encrypts traffic without a password. The figure shows the expected separation in a car.

```mermaid
flowchart LR
    P["Passenger devices"] -- "WPA3 or WPA2" --> AP["Access point in the<br/>telematics unit or head unit"]
    PH["Phone with wireless<br/>CarPlay or Android Auto"] --> AP
    AP --> FW["Firewall and NAT"]
    FW --> MODEM["Cellular modem<br/>and eSIM"]
    MODEM --> NET["Internet"]
    AP -. "must be blocked" .-> INT["Vehicle services<br/>diagnostics, SOME/IP, CAN"]
    AP -. "must be blocked" .-> OTHER["Other passengers"]
```

## Threats

* Access from the Wi-Fi network to services of the head unit or the telematics unit, and from there to the internal networks of the vehicle.
* Recovery of a weak or predictable pre-shared key, which gives access to the network from outside the vehicle.
* Attacks between passengers, such as scanning, interception or exploitation of their devices.
* Interception or manipulation of the traffic of the vehicle itself when it joins a network as a client.
* In trains, bypass of the captive portal, or access to CCTV, passenger information or train control networks from the passenger network.

## Test Objectives

* Determine whether the network uses strong authentication and encryption, and whether its credentials are unique and unpredictable.
* Determine whether a client can reach other networks or units of the vehicle.
* Determine whether clients are isolated from each other.
* Determine whether the services of the access point itself are exposed and hardened.
* Determine whether the vehicle joins networks as a client in a secure way.

## Before You Start

* **Access.** A vehicle or train with the Wi-Fi active, at least two test clients, and permission to connect. For trains in commercial service, agree a test window in the depot.
* **Information.** Which unit hosts the access point, the VLAN plan, the firewall rules, the list of expected services, and the networks the vehicle joins as a client.
* **Equipment.** A laptop with a Wi-Fi adapter that supports monitor mode in the 2.4, 5 and 6 GHz bands, network scanning tools, and an access point under the control of the tester for client tests.
* **Safety.** Only test the networks in scope. Do not send deauthentication frames or interfere with devices of other people, and run active radio tests in a shielded enclosure where local regulations require it.

## How to Test

### OMSP-INTNET-03.1 Password and protocol

**Level.** L1

Check the security protocol advertised by the network (WPA2-Personal, WPA3-Personal or transition mode), whether Protected Management Frames are used, whether the passphrase is unique per vehicle, long and random, whether the owner can change it and turn the network off, and whether default passphrases follow a pattern derived from the VIN, the MAC address, the serial number or the model. In trains with open networks, check whether Wi-Fi Enhanced Open is used and whether the captive portal can be bypassed.

**Evidence.** Capture of the beacons with the advertised security settings, screenshots of the network settings, and the default passphrases observed in several vehicles when available.

**Expected result.** WPA3-Personal, or WPA2 and WPA3 transition mode with Protected Management Frames, with a random passphrase of at least 12 characters unique per vehicle and not derived from any identifier. Open passenger networks use Wi-Fi Enhanced Open where the devices support it, and the captive portal cannot be bypassed.

### OMSP-INTNET-03.2 Segmentation

**Level.** L1

From a client connected to the network, discover the reachable hosts and services over IPv4 and IPv6, including multicast discovery protocols such as mDNS, SSDP and SOME/IP service discovery, and check whether units of the vehicle (head unit, telematics unit, cameras, diagnostic services, train control systems, CCTV) can be reached.

**Evidence.** Scan results per address range and protocol, and the list of discovery announcements received.

**Expected result.** The passenger network only gives access to the Internet and to the services intended for passengers. No service of the internal networks of the vehicle is reachable.

### OMSP-INTNET-03.3 Client isolation

**Level.** L1

With two test clients, check whether one can reach the other over unicast, broadcast and multicast traffic.

**Evidence.** Results of connection attempts between the two clients.

**Expected result.** Client isolation is enabled, so passengers cannot reach each other's devices.

### OMSP-INTNET-03.4 Access point services

**Level.** L1

Check the services exposed by the access point itself (DNS, DHCP, web administration, media servers, wireless CarPlay or Android Auto services) and their configuration, version and authentication.

**Evidence.** List of services with port, version and the result of the authentication and configuration checks.

**Expected result.** Only the services required by passengers are exposed, they are up to date, and administration interfaces are not reachable from the passenger network.

### OMSP-INTNET-03.5 Vehicle as a Wi-Fi client

**Level.** L2

Check which networks the vehicle joins as a client, whether any network is preconfigured by the manufacturer (for example for workshops or factories), whether the vehicle joins a network with the same name but another key or no key, whether services listen on the client interface, and whether traffic to the back end over Wi-Fi is protected in the same way as over the cellular link.

**Evidence.** List of saved networks, the behavior observed with an access point under the control of the tester, and captures of the vehicle traffic.

**Expected result.** The vehicle only joins networks configured by the user, no open or shared service network is preconfigured, no service listens on the client interface, and all back end traffic uses TLS with certificate validation.

## Remediation

* Use WPA3-Personal with Protected Management Frames, or transition mode during migration, and Wi-Fi Enhanced Open for open passenger networks.
* Generate a random passphrase per vehicle, not derived from any identifier, let the owner change it, and keep the access point off when it is not needed.
* Isolate the Wi-Fi network from the vehicle networks with a firewall in the hosting unit, enable client isolation and filter multicast discovery.
* Expose only the services that passengers need, and bind internal services to internal interfaces.
* Do not preconfigure service networks in production vehicles, and protect all back end traffic with TLS regardless of the link.

## Tools

* [Bettercap](https://www.bettercap.org/), a framework for network reconnaissance and testing of Wi-Fi networks.
* [Nmap](https://nmap.org/), for host discovery and service enumeration.
* [Kismet](https://www.kismetwireless.net/), a wireless monitor that shows the security settings advertised by access points.
* [Aircrack-ng](https://github.com/aircrack-ng/aircrack-ng), a suite to monitor Wi-Fi traffic and audit the strength of pre-shared keys.
* [hostapd](https://w1.fi/hostapd/), to run a test access point for the client tests.
* [Wireshark](https://www.wireshark.org/), to analyze the captured traffic.

## References

* ["A Secure Approach to Deploying Wireless Networks". Joseph Matthews. SANS Institute. 2016](https://www.sans.org/white-papers/37342)
* ["Guidelines for Securing Wireless Local Area Networks (WLANs)". NIST SP 800-153. 2012](https://csrc.nist.gov/pubs/sp/800/153/final)
* ["Security". Wi-Fi Alliance](https://www.wi-fi.org/security)
* ["Dragonblood. Analysing WPA3's Dragonfly Handshake". Mathy Vanhoef and Eyal Ronen. 2019](https://wpa3.mathyvanhoef.com/)
* ["FragAttacks. Security flaws in all Wi-Fi devices". Mathy Vanhoef. USENIX Security Symposium. 2021](https://www.fragattacks.com/)
* ["Hacking the Mitsubishi Outlander PHEV hybrid". Pen Test Partners. 2016](https://www.pentestpartners.com/security-blog/hacking-the-mitsubishi-outlander-phev-hybrid-suv/)
* ["Free-Fall: Hacking Tesla from Wireless to CAN Bus". Sen Nie, Ling Liu and Yuefeng Du, Tencent Keen Security Lab. Black Hat USA. 2017](https://www.blackhat.com/docs/us-17/thursday/us-17-Nie-Free-Fall-Hacking-Tesla-From-Wireless-To-CAN-Bus-wp.pdf)
* ["Railway Cybersecurity". ENISA. 2020](https://www.enisa.europa.eu/publications/railway-cybersecurity)
