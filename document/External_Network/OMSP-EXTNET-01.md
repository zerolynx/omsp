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

## Case Studies

* **Telematics unit downgraded to a laboratory GSM network (2021).** In its assessment of the Mercedes-Benz MBUX platform, Tencent Keen Security Lab forced the telematics unit from LTE to a GSM base station under its control and could then deliver SMS messages to it, but the remote vehicle commands carried by SMS were signed by the manufacturer and verified inside the unit, so they could not be forged. Test cases [OMSP-EXTNET-01.1](#omsp-extnet-011-network-downgrade) and [OMSP-EXTNET-01.3](#omsp-extnet-013-sms-and-wake-up-messages) cover both sides of this result, the weak link and the end to end protection of the commands.
* **Remote code execution in cellular modules through SMS (2024).** Kaspersky ICS CERT reported vulnerabilities in Telit Cinterion cellular modules, which are used among others in the automotive sector, including a heap overflow in the handling of location protocol messages that a remote attacker could trigger by SMS, and flaws that bypassed the signature checks of Java applications running on the module. Test cases [OMSP-EXTNET-01.3](#omsp-extnet-013-sms-and-wake-up-messages), [OMSP-EXTNET-01.6](#omsp-extnet-016-modem-software-and-isolation) and [OMSP-EXTNET-01.7](#omsp-extnet-017-modem-applications-and-debug-interfaces) target these weaknesses.
* **Tesla modem at Pwn2Own Automotive (2024).** At the first Pwn2Own Automotive, a research team compromised the modem of a Tesla vehicle with a chain of three vulnerabilities. Test cases [OMSP-EXTNET-01.6](#omsp-extnet-016-modem-software-and-isolation) and [OMSP-EXTNET-01.7](#omsp-extnet-017-modem-applications-and-debug-interfaces) check that the modem software is maintained, that its interfaces are restricted and that a compromise of the modem is contained.
* **Cellular routers in fleet and emergency vehicles (2023).** Forescout reported 21 vulnerabilities in Sierra Wireless AirLink cellular routers and in open source components they use, routers that are also fitted to police vehicles to connect them to central management systems, and found 86,000 vulnerable routers exposed on the Internet. Test cases [OMSP-EXTNET-01.2](#omsp-extnet-012-exposure-on-the-cellular-network) and [OMSP-EXTNET-01.6](#omsp-extnet-016-modem-software-and-isolation) would detect management services reachable through the cellular interface and outdated router software.

## Test Objectives

* Identify the cellular technologies, bands, modem firmware and SIM or eSIM profiles used by the vehicle.
* Determine whether the vehicle can be forced to use a less secure technology.
* Determine whether services of the vehicle are reachable from the cellular network.
* Determine whether the vehicle accepts commands or configuration received by SMS without authentication.
* Determine whether the subscriber identity and the eSIM profiles are bound to the vehicle and protected.
* Determine whether the interfaces of the cellular module are restricted and whether attacks on the cellular link are detected and reported.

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

**Example.** A result table with one row per laboratory configuration (only 2G offered, only 3G offered, 4G with a reject message sent before security activation, 4G with a redirection to 2G) and columns for whether the modem attached, whether it opened the telematics data session and how long it stayed on the weaker technology once 4G was offered again. A modem that attaches to the 2G cell and opens the telematics data session there is a Fail unless the risk has been documented as described in the expected result.

**Expected result.** 2G and 3G are disabled where the region and the eCall requirements allow it, and the modem only exchanges data over technologies with mutual authentication. If 2G must remain enabled, the risk is documented and no security function relies on the protection of the cellular link.

### OMSP-EXTNET-01.2 Exposure on the cellular network

**Level.** L2

Check which IP address and APN the TCU uses, whether the address is public or private, and whether any service of the vehicle is reachable from the operator network, from other devices in the same APN or from the Internet. Check also which ports the TCU and any unit behind it listen on through the cellular interface.

**Evidence.** APN settings, IP addressing, the list of listening services on the cellular interface and the results of reachability tests from another device in the same APN.

**Example.** A sanitized excerpt of a reachability test from a second test SIM in the same APN. Any open port on the cellular interface of the TCU, such as the remote shell and debug bridge below, is a Fail.

```text
source   test SIM in APN fleet.example, address 10.20.0.15
target   TCU cellular interface, address 10.20.0.31
tcp/22    open     remote shell
tcp/5555  open     debug bridge
udp/161   no reply
result   FAIL, inbound services reachable from another device in the APN
```

**Expected result.** The vehicle uses a private APN with isolation between devices, it is not reachable from the Internet, and it does not accept inbound connections on the cellular interface. All sessions are opened by the vehicle towards authenticated back end endpoints.

### OMSP-EXTNET-01.3 SMS and wake up messages

**Level.** L2

Many TCUs are woken up by SMS before connecting to the back end. Check which SMS messages the TCU accepts (text, binary, class 2 and SIM toolkit messages), from which senders, whether they carry commands or configuration, and how the TCU handles malformed or unexpected messages.

**Evidence.** List of accepted SMS types and senders, the reaction of the TCU to each one, and the result of sending messages from an unknown sender.

**Example.** A passing result. A text SMS with the wake up keyword from an unknown sender makes the TCU open a session to the back end, which has no pending command for it, and nothing else happens. A binary SMS that carries a command signed with a test key unknown to the vehicle is discarded and a security event is logged. A replay of a valid command SMS captured earlier is rejected because its counter is not newer than the last one accepted.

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

**Example.** A table with one row per profile operation (download, enable, disable, delete) and channel (provisioning server, local user interface of the head unit, diagnostic service), with the authorization required and the result. Deleting the telematics profile from a settings menu of the head unit without any authorization is a Fail, because the vehicle loses its connection to the manufacturer's services.

**Expected result.** Profile operations are only accepted from the authorized provisioning servers of the manufacturer, local profile management is disabled or restricted to the passengers' data profile, and the telematics and eCall profile cannot be removed by the user or by an attacker.

### OMSP-EXTNET-01.6 Modem software and isolation

**Level.** L2

Identify the cellular module and the version of its firmware, compare it with the security bulletins of the module and chipset vendors, and check how the modem is connected to the application processor and to the vehicle networks (interfaces exposed, commands accepted, access to memory).

**Evidence.** Module model and firmware version, applicable security bulletins, the update path of the modem firmware and the interfaces between the modem and the rest of the TCU.

**Example.** A finding written as "module MODULE_A, firmware 2.1.0 built in 2021, three later vendor bulletins with fixes for remotely reachable vulnerabilities not applied, firmware only replaceable with a workshop flashing tool", with the bulletin identifiers attached as evidence.

**Expected result.** The modem firmware is maintained and updated through the secure update process of the vehicle, known vulnerabilities are fixed, and a compromise of the modem does not give direct access to the application processor or to the vehicle networks.

### OMSP-EXTNET-01.7 Modem applications and debug interfaces

**Level.** L2

Check whether the cellular module runs applications of its own, such as Java applications or scripts hosted on the module, and whether they must be signed by the manufacturer. Identify which AT command, diagnostic and file system interfaces of the module are exposed to the application processor, to the head unit, to external connectors or to the network, and whether they are disabled or restricted in production.

**Evidence.** List of module interfaces with their state in production and the authentication they require, the applications installed on the module, and the result of trying to install an unsigned application.

**Example.** A table with one row per interface (AT command port, vendor diagnostic port, module file system, application runtime) and columns for reachability from the application processor, from an external connector and from the cellular network. A vendor diagnostic port that is enabled in production and reachable without authentication through the USB connector of the TCU is a finding.

**Expected result.** Only the interfaces needed by the telematics software are enabled, diagnostic and debug ports are disabled or require authentication in production, and only applications signed by the manufacturer can be installed or run on the module.

### OMSP-EXTNET-01.8 Detection and reporting of cellular anomalies

**Level.** L2

Check whether the TCU records and reports to the manufacturer's security monitoring the events that can indicate an attack on the cellular link, such as a fallback to 2G, repeated reject or redirection messages, SMS from unknown senders, malformed SMS, a change of SIM or IMEI, and a loss of network where coverage is expected.

**Evidence.** Events generated in the vehicle during the tests of this control, and the alerts received by the back end or by the vehicle security operations center.

**Example.** A sanitized excerpt of the events forwarded by a test TCU. The missing report of the SIM change is a finding.

```text
2026-03-04T10:12:41Z  TCU_0001  RAT_CHANGE    from=LTE to=GSM cause=redirection  reported=yes
2026-03-04T10:13:05Z  TCU_0001  SMS_REJECTED  sender=unknown type=binary         reported=yes
2026-03-04T10:20:17Z  TCU_0001  SIM_CHANGE    iccid=REDACTED                     reported=no
```

**Expected result.** Security relevant cellular events are logged with timestamps, protected against tampering and forwarded to the back end, where they raise alerts that the manufacturer can act on as part of the monitoring of cyber attacks required by UN Regulation No. 155.

## Remediation

* Disable 2G and 3G where coverage and regulation allow it, and migrate eCall to the next generation packet based service.
* Use a private APN with device isolation, and refuse inbound connections on the cellular interface.
* Authenticate every command, regardless of the channel used to deliver it, and use SMS only as a wake up trigger.
* Bind the subscription to the TCU, and restrict eSIM profile management to the authorized provisioning servers.
* Track the security bulletins of the cellular module and update its firmware over the secure update process.
* Disable modem diagnostic and debug ports in production and allow only signed applications on the module.
* Log cellular anomalies in the TCU and forward them to the security monitoring of the manufacturer.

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
* ["Experimental Security Assessment of Mercedes-Benz Cars". Tencent Keen Security Lab. 2021](https://keenlab.tencent.com/en/2021/05/12/Tencent-Security-Keen-Lab-Experimental-Security-Assessment-on-Mercedes-Benz-Cars/)
* ["Kaspersky identifies significant security risks in widely used Cinterion modems". Kaspersky. 2024](https://www.kaspersky.com/about/press-releases/kaspersky-identifies-significant-security-risks-in-widely-used-cinterion-modems)
* ["Pwn2Own Automotive 2024. Day One Results". Zero Day Initiative. 2024](https://www.zerodayinitiative.com/blog/2024/1/24/pwn2own-automotive-2024-day-one-results)
* ["Critical Infrastructure Still at High Risk. Forescout Research Spotlights 21 New Vulnerabilities". Forescout. 2023](https://www.forescout.com/press-releases/critical-infrastructure-still-at-high-risk-forescout-research-spotlights-21-new-vulnerabilities/)
