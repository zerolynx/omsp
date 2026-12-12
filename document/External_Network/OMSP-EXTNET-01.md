# [OMSP-EXTNET-01] Cellular connection

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing, Trains |
| Attack vector | Short range, Remote |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.2, 4.3.5, 4.3.7 |

## Summary

Any system that needs connectivity everywhere and at any time uses cellular technologies. In cars, the telematics control unit (TCU) contains an automotive cellular module (4G LTE and, in recent vehicles, 5G), an application processor that runs the telematics software, a GNSS receiver and the emergency call (eCall) function. The subscriber identity is usually an embedded SIM soldered to the board. Most new TCUs use an eUICC, which lets the manufacturer download and switch operator profiles remotely through the GSMA remote SIM provisioning architecture (SGP.02 for machine to machine devices and SGP.32 for IoT devices), and some vehicles carry two profiles, one for the manufacturer's telematics services and one for the passengers' data plan.

The TCU attaches to a mobile network and opens a data connection through an access point name (APN), which is normally a private APN that routes the traffic of the fleet to the manufacturer's back end without passing through the public Internet. When the TCU is in a low power state, the back end often wakes it up with an SMS (a shoulder tap) so that it connects and collects pending commands. The cellular landscape is changing. Many operators have already switched off 3G and are switching off 2G during this decade, and in the EU new vehicle types must support next generation eCall over 4G and 5G packet networks from 1 January 2026. Older vehicles that depend on 2G or 3G lose service, and the protocols they used are also the weakest ones, because 2G does not authenticate the network and uses ciphers that are no longer considered secure. 4G and 5G authenticate the network and 5G conceals the permanent subscriber identity, but some messages exchanged before security is activated are still unprotected, so a fake base station can still interfere with a modem.

In trains, cellular networks carry passenger Wi-Fi backhaul, CCTV and maintenance data, while railway radio carries voice and signalling with the control center. GSM-R, based on 2G, is used today by the European Train Control System (ETCS) Level 2, and it will be replaced progressively from around 2030 by the Future Railway Mobile Communication System (FRMCS), based on 5G.

The figure shows the main elements of a vehicle cellular connection and where an attacker can interact with it.

```mermaid
flowchart LR
    subgraph VEH["Vehicle"]
        AP["TCU application processor"] --- MOD["Cellular modem<br/>4G and 5G"]
        MOD --- SIM["eUICC<br/>operator profiles"]
    end
    MOD -- "radio" --> BTS["Operator base station"]
    BTS --> CORE["Operator core network"]
    CORE -- "private APN" --> BE["Manufacturer back end"]
    SMSC["SMS center"] -- "wake up SMS" --> CORE
    RSP["Remote SIM provisioning<br/>SM-DP+ and eIM"] -. "profile management" .-> SIM
    FAKE["Fake base station<br/>in the laboratory"] -. "downgrade and<br/>pre-authentication messages" .-> MOD
```

This connectivity makes vehicles that used to be isolated reachable from the network, which increases their attack surface. Public research has shown remote compromise of vehicles through the telematics unit and the cellular network, from services exposed on the operator network to vulnerabilities in the modem software.

![OMSP](../../images/carmodem.PNG)

Example of a car modem. Image from volvocars.com.

## Threats

* Remote access to services of the TCU or the head unit that are reachable from the operator network or from other devices in the same APN.
* Commands or configuration injected through SMS messages that are not authenticated.
* Downgrade of the connection to 2G with a fake base station, to intercept or manipulate traffic or to track the vehicle.
* Exploitation of vulnerabilities in the cellular modem software through malformed radio or SMS messages.
* Theft of the SIM or of the eSIM profile to use the private APN from another device, or fraudulent use of the data plan.
* Unauthorized download, switch or deletion of eSIM profiles, which can disconnect the vehicle from the manufacturer's services and from eCall.

## Test Objectives

* Identify the cellular technologies, bands, modem firmware and SIM or eSIM profiles used by the vehicle.
* Determine whether the vehicle can be forced to use a less secure technology.
* Determine whether services of the vehicle are reachable from the cellular network.
* Determine whether the vehicle accepts commands or configuration received by SMS without authentication.
* Determine whether the subscriber identity and the eSIM profiles are bound to the vehicle and protected.

## Before You Start

* **Access.** A test vehicle or a TCU on a bench, test SIM cards or test eSIM profiles provided by the client, and the cooperation of the client's connectivity provider for tests on the live network.
* **Information.** TCU architecture, modem model and firmware version, APN configuration, SMS formats used for wake up, and the eSIM provisioning architecture.
* **Equipment.** A shielded enclosure or a cabled radio setup with a laboratory 4G and 5G network, a software defined radio supported by the test network software, and a modem diagnostic interface where available.
* **Safety.** Every test in this control that transmits on cellular frequencies must be run inside a shielded enclosure or with a cabled setup, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety). Make sure that a disabled TCU does not leave a test vehicle without eCall on public roads.

## How to Test

### OMSP-EXTNET-01.1 Network downgrade

**Level.** L3

In a shielded enclosure with a laboratory network, check whether the modem connects to 2G or 3G when only those technologies are offered, whether it connects to a base station that does not authenticate itself, and whether reject or redirection messages sent before security activation can force it to a weaker technology or keep it off the network.

**Evidence.** Radio access technologies supported by the modem configuration, and the behavior of the modem with each technology offered by the laboratory network.

**Expected result.** 2G and 3G are disabled where the region and the eCall requirements allow it, and the modem only exchanges data over technologies with mutual authentication. If 2G must remain enabled, the risk is documented and no security function relies on the protection of the cellular link.

### OMSP-EXTNET-01.2 Exposure on the cellular network

**Level.** L2

Check which IP address and APN the TCU uses, whether the address is public or private, and whether any service of the vehicle is reachable from the operator network, from other devices in the same APN or from the Internet. Check also which ports the TCU and any unit behind it listen on through the cellular interface.

**Evidence.** APN settings, IP addressing, the list of listening services on the cellular interface and the results of reachability tests from another device in the same APN.

**Expected result.** The vehicle uses a private APN with isolation between devices, it is not reachable from the Internet, and it does not accept inbound connections on the cellular interface. All sessions are opened by the vehicle towards authenticated back end endpoints.

### OMSP-EXTNET-01.3 SMS and wake up messages

**Level.** L2

Many TCUs are woken up by SMS before connecting to the back end. Check which SMS messages the TCU accepts (text, binary, class 2 and SIM toolkit messages), from which senders, whether they carry commands or configuration, and how the TCU handles malformed or unexpected messages.

**Evidence.** List of accepted SMS types and senders, the reaction of the TCU to each one, and the result of sending messages from an unknown sender.

**Expected result.** SMS messages are only used as a trigger to connect to the back end, any command or configuration they carry is authenticated and protected against replay, messages from unknown senders are ignored, and malformed messages do not affect the TCU.

### OMSP-EXTNET-01.4 Identity and SIM protection

**Level.** L3

Check whether the SIM or eSIM can be removed or read and used outside the vehicle, for example to reach the private APN from another device, and whether the operator or the back end detects a change of the IMEI or of the subscriber identity.

**Evidence.** Type of SIM (removable, soldered, eUICC), the result of using the subscriber identity in another device, and the alerts raised by the back end.

**Expected result.** The SIM is soldered or locked to the TCU, the subscription is bound to the IMEI of the vehicle, and the back end and the operator detect and block a change of IMEI or SIM.

### OMSP-EXTNET-01.5 eSIM profile management

**Level.** L2

For vehicles with an eUICC, review who can download, enable, disable and delete operator profiles, how these operations are authorized in the remote SIM provisioning architecture, and whether the user interface of the vehicle or a diagnostic service can change profiles locally.

**Evidence.** Description of the profile management flow, the actors and credentials involved, and the results of trying to change profiles from the vehicle interfaces.

**Expected result.** Profile operations are only accepted from the authorized provisioning servers of the manufacturer, local profile management is disabled or restricted to the passengers' data profile, and the telematics and eCall profile cannot be removed by the user or by an attacker.

### OMSP-EXTNET-01.6 Modem software and isolation

**Level.** L2

Identify the cellular module and the version of its firmware, compare it with the security bulletins of the module and chipset vendors, and check how the modem is connected to the application processor and to the vehicle networks (interfaces exposed, commands accepted, access to memory).

**Evidence.** Module model and firmware version, applicable security bulletins, the update path of the modem firmware and the interfaces between the modem and the rest of the TCU.

**Expected result.** The modem firmware is maintained and updated through the secure update process of the vehicle, known vulnerabilities are fixed, and a compromise of the modem does not give direct access to the application processor or to the vehicle networks.

## Remediation

* Disable 2G and 3G where coverage and regulation allow it, and migrate eCall to the next generation packet based service.
* Use a private APN with device isolation, and refuse inbound connections on the cellular interface.
* Authenticate every command, regardless of the channel used to deliver it, and use SMS only as a wake up trigger.
* Bind the subscription to the TCU, and restrict eSIM profile management to the authorized provisioning servers.
* Track the security bulletins of the cellular module and update its firmware over the secure update process.

## Tools

* [Osmocom](https://osmocom.org/), open source projects to build 2G test networks in the laboratory.
* [srsRAN Project](https://www.srsran.com/), an open source 4G and 5G radio access network for laboratory networks.
* [Open5GS](https://open5gs.org/), an open source 4G and 5G core network.
* [pySim](https://github.com/osmocom/pysim), a tool to explore and program SIM, USIM and ISIM cards.
* [QCSuper](https://github.com/P1sec/QCSuper), a tool that captures radio frames from Qualcomm based modems through their diagnostic interface.
* [SCAT](https://github.com/fgsect/scat), a signaling collection and analysis tool for the diagnostic interfaces of cellular modems.

## References

* ["Comprehensive Experimental Analyses of Automotive Attack Surfaces". Stephen Checkoway and others. USENIX Security. 2011](https://www.autosec.org/pubs/cars-usenixsec2011.pdf)
* ["Remote Exploitation of an Unaltered Passenger Vehicle". Charlie Miller and Chris Valasek. Black Hat USA. 2015](https://illmatics.com/Remote%20Car%20Hacking.pdf)
* ["Experimental Security Assessment of BMW Cars. A Summary Report". Tencent Keen Security Lab. 2018](https://keenlab.tencent.com/en/whitepapers/Experimental_Security_Assessment_of_BMW_Cars_by_KeenLab.pdf)
* ["3GPP TS 33.401. 3GPP System Architecture Evolution (SAE). Security architecture". 3GPP](https://portal.3gpp.org/desktopmodules/Specifications/SpecificationDetails.aspx?specificationId=2296)
* ["3GPP TS 33.501. Security architecture and procedures for 5G System". 3GPP](https://portal.3gpp.org/desktopmodules/Specifications/SpecificationDetails.aspx?specificationId=3169)
* ["SGP.32 eSIM IoT Technical Specification". GSMA](https://www.gsma.com/solutions-and-impact/technologies/esim/gsma_resources/sgp-32-v1-2/)
* ["The interoperable EU-wide eCall". European Commission](https://transport.ec.europa.eu/transport-themes/smart-mobility/road/its-directive-and-action-plan/interoperable-eu-wide-ecall_en)
* ["The European Rail Traffic Management System (ERTMS)". European Union Agency for Railways](https://www.era.europa.eu/domains/infrastructure/european-rail-traffic-management-system-ertms_en)
* ["Future Railway Mobile Communication System (FRMCS)". UIC](https://uic.org/frmcs)
* ["Modelling and Simulation of ERTMS for Current and Future Mobile Technologies". Christian Pinedo and others. International Journal of Vehicular Technology. 2015](https://doi.org/10.1155/2015/912417)
