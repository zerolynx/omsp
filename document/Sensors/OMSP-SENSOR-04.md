# [OMSP-SENSOR-04] Security cameras

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Short range, Remote, Physical |
| Vehicle state | Stationary, In motion |
| Typical impact | Privacy, Financial, Operational |
| UN R155 Annex 5 | 4.3.1, 4.3.2, 4.3.5, 4.3.6 |

## Summary

Security cameras have been used for many years on board trains to monitor passengers and protect staff. The cameras are connected to an on board video recorder, and some fleets send live images to the control centre when an alarm is raised or when the train reaches a depot. Cars now also include them to watch their surroundings while parked (sentry or guard modes), to record the road while driving (built in or aftermarket dashcams), and to look inside the cabin. Car sharing services and automated vehicles use interior cameras to detect damage and misuse, and driver monitoring cameras watch the driver ([OMSP-SENSOR-06](./OMSP-SENSOR-06.md)).

The images travel from the cameras, wired or wireless, to a recorder that stores them on internal memory or a removable drive. The telematics unit can send alerts and clips to the manufacturer or operator back end, and the owner can receive notifications and watch live images from a mobile application. Aftermarket dashcams often create their own Wi-Fi network for the phone application, sometimes with default passwords, so the baseline requirements for consumer devices in ETSI EN 303 645 are a useful reference for them.

An attacker can try to disable the cameras, prevent alerts from reaching the owner or the operator, access the recordings or the live images, or alter recordings that would be used as evidence. Recordings contain personal data of the occupants and of people around the vehicle, so their collection, retention and access must follow data protection rules such as the GDPR and the EDPB guidelines on connected vehicles.

The figure shows the usual data flow of vehicle security cameras.

```mermaid
flowchart LR
    CAMS["Exterior and interior<br/>cameras"] -- "Wired or Wi-Fi" --> REC["On board recorder"]
    REC --> USB["Removable drive or<br/>internal storage"]
    REC --> TCU["Telematics unit"]
    TCU -- "Alerts and clips" --> BE["Back end and<br/>cloud storage"]
    BE --> APP["Owner app or<br/>operator console"]
    APP -. "Live view request" .-> BE
```

## Threats

* Cameras disabled or alerts suppressed without the owner or operator noticing.
* Unauthorized access to recordings on the removable drive, on the recorder or in the cloud.
* Unauthorized live view of the vehicle surroundings or of its occupants.
* Alteration or deletion of recordings needed as evidence.
* Processing of images of occupants and passers by beyond what the law allows.
* Access to recordings and live images through the local network of a recorder or dashcam.
* Access to images by staff or suppliers beyond what their role needs.

## Case Studies

* **DriveThru Hacking (2025).** Researchers presented at Black Hat Asia their analysis of more than two dozen dashcam models that could be compromised through the Wi-Fi network they create for the phone application, together with a tool that automated discovery, access and extraction of footage. In field tests it exposed private conversations and daily routes within minutes. Test cases [OMSP-SENSOR-04.3](#omsp-sensor-043-recordings) and [OMSP-SENSOR-04.6](#omsp-sensor-046-recorder-local-network) check these weaknesses.
* **Fixed credentials and unauthenticated video interfaces (2025).** Vulnerabilities published in March 2025 included dashcams that broadcast a fixed network name with default credentials that cannot be changed (CVE-2025-30139) and dashcams whose interfaces allowed recorded videos and the live stream to be downloaded without proper authentication (CVE-2025-30111). Test cases [OMSP-SENSOR-04.4](#omsp-sensor-044-remote-live-view) and [OMSP-SENSOR-04.6](#omsp-sensor-046-recorder-local-network) detect them.
* **Consumer testing of smart dash cams (2026).** Which? tested 28 smart dash cams and found security issues in 22 of them, the most serious being default Wi-Fi passwords that would let someone nearby reach journey data and recordings, and reported its findings to the UK product safety regulator. Test case [OMSP-SENSOR-04.6](#omsp-sensor-046-recorder-local-network) checks the local network of recorders.

## Test Objectives

* Identify the cameras, how they are connected and where recordings are stored.
* Determine whether cameras and alerts can be disabled without detection.
* Determine whether recordings and live images are protected against unauthorized access.
* Determine whether interior images are processed and stored as declared.
* Determine whether the local interfaces of recorders and the internal access to images are protected.

## Before You Start

* **Access.** The vehicle or train, the recorder, test accounts for the owner or operator application, and permission to analyze removable media.
* **Information.** List of cameras and their connection, retention periods, the privacy notice and the data flows to the back end.
* **Equipment.** Wi-Fi testing tools, a shielded enclosure for radio checks, a mobile phone with the application and a computer to analyze storage media.
* **Safety.** Recordings contain personal data. Minimize what is collected, store evidence encrypted and delete it at the end of the engagement, as described in the [rules of engagement](../Methodology.md#rules-of-engagement-and-safety).

## How to Test

### OMSP-SENSOR-04.1 Wireless cameras

**Level.** L2

For cameras connected by Wi-Fi or radio, check in a shielded enclosure whether interference or deauthentication frames interrupt them and whether the loss is detected.

**Evidence.** Security configuration of the wireless link, duration of the interruptions and alerts raised.

**Example.** A table with the columns camera, link type, security mode, protected management frames (yes or no), interruption observed and alert raised. A wireless camera of a train that uses WPA2 without protected management frames, and whose image freezes without any alert in the cab, is a fail.

**Expected result.** Cameras that protect safety or security are wired. If they are wireless, the connection uses WPA3 with protected management frames, and loss of connection raises an alert.

### OMSP-SENSOR-04.2 Alerts

**Level.** L1

Trigger an alarm event while the cellular connection is unavailable, and check whether the alert is delivered later and whether the event is recorded locally.

**Evidence.** Time of the event, time of delivery of the alert and the local record.

**Example.** A pass records an alarm event inside a shielded garage, delivers the alert to the owner when the vehicle regains coverage 30 minutes later, and keeps the local record with the original time of the event.

**Expected result.** Alerts are queued and delivered when the connection is restored, and the loss of connection is reported.

### OMSP-SENSOR-04.3 Recordings

**Level.** L2

Check where recordings are stored (removable drive, internal storage, cloud), whether they are encrypted and protected against modification, and who can access them.

**Evidence.** Storage locations, encryption and integrity protection observed, and the result of access attempts with accounts that should not have access.

**Example.** A table with the columns storage location, encryption, integrity protection, who can access and retention period. Recordings that can be copied in clear from the removable drive, or edited without any change in their integrity data, are a finding.

**Expected result.** Recordings are encrypted, their integrity can be verified, access is limited to authorized users, and retention follows the applicable data protection rules.

### OMSP-SENSOR-04.4 Remote live view

**Level.** L2

Check how live view is requested from the application or the operator console, which users can request it, whether the request is authorized against the vehicle, and whether occupants are informed when the cameras are being watched.

**Evidence.** Requests and responses of the live view function for authorized and unauthorized accounts, and the indications shown inside the vehicle.

**Example.** A pass refuses live view to a second test account that is not linked to the vehicle, asks the owner to authenticate again before the stream starts, and shows an indication on the cabin screen while the interior cameras are being watched.

**Expected result.** Live view is only available to authorized users of that vehicle, requires recent authentication, is logged, and occupants are informed when interior cameras are watched remotely.

### OMSP-SENSOR-04.5 Interior camera data

**Level.** L2

Check whether images from interior and driver monitoring cameras are processed only inside the vehicle or sent to the back end, and whether this matches the privacy notice and the user settings.

**Evidence.** Network traffic and stored files during the use of the interior cameras, and the privacy notice and settings.

**Expected result.** Interior images are processed locally unless the user has agreed otherwise, they are not stored or transmitted beyond what is declared, and the user can see and change the setting.

### OMSP-SENSOR-04.6 Recorder local network

**Level.** L2

For recorders and dashcams that create a Wi-Fi network or offer other local interfaces, check the network name and password policy, whether default credentials are unique per device and can be changed, which services listen on the network, whether they require authentication, and whether pairing with the phone application can be bypassed.

**Evidence.** Wi-Fi configuration, the list of services found on the recorder with their authentication requirements, and the result of connecting with a test phone that was never paired.

**Example.** A recorder that broadcasts a fixed network name with a password printed in the manual, and that serves its recordings over HTTP or RTSP to any device on its network, is a fail. A pass uses a unique password per device, lets the user change it, and requires an authenticated session for every interface.

**Expected result.** Default credentials are unique and can be changed, the network can be switched off, every local interface requires authentication, and pairing is bound to the user's phone with cryptographic keys rather than identifiers such as the MAC address.

### OMSP-SENSOR-04.7 Internal access to images

**Level.** L2

Check which employees, suppliers and support staff of the manufacturer or the operator can access recordings and live images in the back end, how access is granted and reviewed, whether it is logged, and whether images can be exported or shared outside the controlled tools.

**Evidence.** Roles with access to images, the access procedure, sample log entries for a test access and the controls on export.

**Example.** A support tool in which every agent can open the clips of any vehicle without a ticket, and download them without a log entry, is a fail.

**Expected result.** Access to images is limited to named roles with a documented purpose, every access is logged and reviewed, exports are restricted, and the retention and use of images follow the privacy notice.

## Remediation

* Wire security cameras or protect wireless links with WPA3 and protected management frames.
* Queue alerts and report loss of connectivity.
* Encrypt recordings, protect their integrity and restrict access to them.
* Authorize and log live view, and inform occupants when interior cameras are watched.
* Process interior images locally and apply data minimization and limited retention.
* Use unique default credentials and authenticated local interfaces in recorders and dashcams.
* Restrict, log and review the internal access of staff and suppliers to images.

## Tools

* [aircrack-ng](https://github.com/aircrack-ng/aircrack-ng), a suite to audit the security of Wi-Fi networks.
* [Kismet](https://www.kismetwireless.net/), a wireless network detector and sniffer.
* [ESP8266 Deauther](https://github.com/SpacehuhnTech/esp8266_deauther), to test the resistance of 802.11 networks to deauthentication with an inexpensive ESP8266 board.
* [HackRF One](https://greatscottgadgets.com/hackrf/), receive and transmit (1 MHz to 6 GHz), half duplex.
* [Wireshark](https://www.wireshark.org/), to analyze the traffic of cameras, recorders and applications.

## References

* ["Guidelines 01/2020 on processing personal data in the context of connected vehicles and mobility related applications". European Data Protection Board. 2021](https://www.edpb.europa.eu/documents/guideline/guidelines-012020-on-processing-personal-data-in-the-context-of-connected_en)
* ["ETSI EN 303 645 V3.1.3. Cyber Security for Consumer Internet of Things: Baseline Requirements". ETSI. 2024](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/03.01.03_60/en_303645v030103p.pdf)
* ["DriveThru Hacking: Fast Food, Faster Data Breach". Penelope Chua, George Chen, Alina Tan, Chee Peng Tan, Ri-Sheng Tan and Benjamin Cao. Black Hat Asia. 2025](https://i.blackhat.com/Asia-25/Asia-25-Chen-Drive-Thru-Car-Hacking-wp.pdf)
* ["CVE-2025-30111". NIST National Vulnerability Database. 2025](https://nvd.nist.gov/vuln/detail/CVE-2025-30111)
* ["CVE-2025-30139". NIST National Vulnerability Database. 2025](https://nvd.nist.gov/vuln/detail/CVE-2025-30139)
* ["Security issues found in 79% of dash cams we tested". Callum Pears. Which? News. 2026](https://www.which.co.uk/news/article/security-issues-found-in-dash-cams-we-tested-aHnkv2V623zO)
* "IEC 62676. Video surveillance systems for use in security applications". IEC.
