# [OMSP-CONTROL-04] Vehicle security monitoring and incident response

| Attribute | Value |
|---|---|
| Applies to | Cars, Connected cars, Car sharing, Trains |
| Attack vector | Physical, Short range, Remote |
| Vehicle state | Stationary, In motion, Charging |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.1, 4.3.2, 4.3.6, 4.3.7 |

## Summary

No vehicle can be made immune to every attack during a service life of fifteen years or more, so manufacturers and operators must also detect attacks on the vehicles in the field and respond to them. UN Regulation No. 155 requires the manufacturer to implement measures for each vehicle type to detect and prevent cyber attacks, to support its monitoring of threats, vulnerabilities and attacks, and to provide data forensic capability to analyze attempted or successful attacks. Its cybersecurity management system must include processes to monitor for, detect and respond to attacks, with continual monitoring that includes vehicles after their first registration and analyzes vehicle data and logs while respecting the privacy of owners and drivers, and the outcome must be reported to the approval authority at least once a year. ISO/SAE 21434 describes the related continual cybersecurity activities and the incident response during operation.

In the vehicle, these obligations are usually met with a distributed intrusion detection system. In the AUTOSAR architecture, security sensors in the basic software and the applications (for example SecOC verification, the firewall of the gateway, secure boot, diagnostic authentication) report security events to the Intrusion Detection System Manager (IdsM) of each unit. The IdsM applies a chain of filters, stores the resulting qualified security events in a security event memory, and forwards them to the Intrusion Detection System Reporter, usually in the telematics unit or the central computer, which sends them to the vehicle security operations center (VSOC) of the manufacturer or the operator. There, analysts correlate the events of the fleet with threat intelligence and, when an incident is confirmed, start the response, which can include changes to the configuration of the back end, the revocation of keys or credentials, an over the air update and the notification of authorities and customers. In trains, the Train Control and Management System and the network devices send their logs to the security monitoring of the operator, in line with IEC 62443.

The figure shows the path of a security event from the sensor to the response.

```mermaid
flowchart LR
    SEN["Security sensors<br/>SecOC, firewall, secure boot,<br/>diagnostics, operating system"] --> IDSM["IdsM in each unit<br/>filters and qualification"]
    IDSM --> SEM["Security event memory<br/>in the unit"]
    IDSM --> IDSR["IDS reporter<br/>telematics unit or<br/>central computer"]
    IDSR -- "authenticated channel" --> VSOC["Vehicle security<br/>operations center"]
    VSOC --> IR["Incident response<br/>analysis, revocation,<br/>update, notification"]
    IR -. "configuration and<br/>software updates" .-> IDSM
```

This control verifies that attacks performed during the assessment, and the traces they leave, are detected, protected, reported and handled. Detection on the CAN bus is also checked in [OMSP-INTNET-02](../Internal_Network/OMSP-INTNET-02.md), and the back end that receives the reports in [OMSP-EXTNET-04](../External_Network/OMSP-EXTNET-04.md).

## Threats

* Attacks that leave no security event, because the sensors do not cover the attack or the filters discard its events, so that a vulnerability is exploited across the fleet before anyone notices.
* Deletion or modification of security events and logs by an attacker who has compromised a unit, or loss of events when their memory is flooded.
* Interruption or forgery of the reports sent to the security operations center, which hides an attack or triggers a response against vehicles that were not attacked.
* Slow or missing response to a confirmed incident, which leaves vehicles exposed and breaks the reporting obligations of the manufacturer.
* Collection of more personal data than needed in security logs, or access to them without authorization.

## Case Studies

* **Theft traced through fault codes, not security events (2023).** After his Toyota RAV4 was stolen by injecting CAN messages through the wiring of a headlight, the owner reconstructed the attack from the fault codes that the telematics system had sent to the manufacturer's servers. They showed lost communication with the lighting unit and apparent failures of the front cameras and the hybrid engine control around the time of the theft, so the trace existed, but only as fault data and not as security events. Test cases [OMSP-CONTROL-04.1](#omsp-control-041-coverage-of-security-events), [OMSP-CONTROL-04.2](#omsp-control-042-events-raised-during-the-assessment) and [OMSP-CONTROL-04.4](#omsp-control-044-reporting-to-the-security-operations-center) check that such attacks produce security events that reach the security operations center.
* **Link layer attacks out of sight of frame based detectors (2022).** The authors of CANflict note that injected application layer messages can be easily detected by modern intrusion detection systems, while link layer attacks are stealthier, and they showed such attacks from a remotely compromised unit through pin conflicts of its microcontroller. A year earlier, CANnon had shown remote bus off attacks through peripheral clock gating. Test case [OMSP-CONTROL-04.6](#omsp-control-046-evasion-and-overload-of-the-detection) checks whether error and timeout conditions caused by such attacks are reported as security events.
* **Datasets that overestimate intrusion detection (2024).** A review of public CAN intrusion detection datasets published in PLOS ONE found that they were limited to real fabrication attacks and simulated attacks, often with attacks too easily detectable to truly test a method, and introduced the ROAD dataset with real fuzzing, fabrication and advanced attacks recorded on a vehicle. Test cases [OMSP-CONTROL-04.1](#omsp-control-041-coverage-of-security-events) and [OMSP-CONTROL-04.6](#omsp-control-046-evasion-and-overload-of-the-detection) ask the manufacturer for evidence that its detection was evaluated with realistic and stealthy attacks.

## Test Objectives

* Determine which attacks the vehicle detects, and whether the attacks performed during the assessment produced security events.
* Determine whether security events are complete, time stamped, protected against deletion and retained long enough for forensic analysis.
* Determine whether events reach the security operations center through an authenticated channel, also after periods without connectivity.
* Determine whether the security operations center analyzes the events and responds to incidents as defined in its procedures.
* Determine whether the detection resists evasion and overload, and whether security logs respect the privacy of owners and drivers.

## Before You Start

* **Access.** A test vehicle or a bench with the gateway, the telematics unit and representative units with the production configuration of the intrusion detection system, and a contact in the security operations center of the manufacturer or the operator, or access to a test instance of it.
* **Information.** The list of security sensors and events with their filter configuration, the architecture of the reporting chain, the retention policy of security events and logs, the incident response plan, and the description of the response capabilities (revocation, remote configuration, updates).
* **Equipment.** CAN and automotive Ethernet interfaces, a diagnostic tester able to read the security event memory, and the tools used in the other controls of the assessment.
* **Safety.** Agree with the security operations center when and from which vehicles events will be generated, so that tests are not handled as real incidents and no response, such as blocking a vehicle or revoking its credentials, affects a vehicle in use. Run the tests on a bench or on test vehicles.

## How to Test

### OMSP-CONTROL-04.1 Coverage of security events

**Level.** L2

Map the security events that the vehicle can report to the attacks covered by the other controls of the assessment, such as failed SecOC verification, unexpected CAN identifiers, absence of expected units, failed diagnostic authentication, secure boot failures, unknown devices on the Ethernet network, connections blocked by firewalls and violations of the sandboxes of the operating systems. Ask the manufacturer for the evaluation of the detection and the attacks used in it.

**Evidence.** Coverage matrix of attacks and security events per unit, with the gaps identified and the evidence of the evaluation of the detection.

**Example.** An extract of the coverage matrix. The last row is a gap, because the loss of communication with a unit is only stored as a fault code and is never reported as a security event.

```text
Attack                                 Sensor             Security event             Reported
Spoofed gear request                   Gateway SecOC      SECOC_VERIFICATION_FAILED  Yes
Failed diagnostic authentication       Body controller    SECURITY_ACCESS_FAILED     Yes
Injection after unplugging a headlight Lighting timeout   None, fault code only      No
```

**Expected result.** Every attack class identified in the TARA as relevant for the vehicle type has at least one security event, the gaps are documented and accepted in the risk assessment, and the detection was evaluated with realistic attacks.

### OMSP-CONTROL-04.2 Events raised during the assessment

**Level.** L2

During the tests of the other controls, record the time of each attack and read afterwards the security event memory of the affected units and the events received by the security operations center. Check whether each attack produced the expected events, with the right unit, event type, time stamp, counter and context data, and whether the filters of the intrusion detection system dropped or merged events that were needed to understand the attack.

**Evidence.** Timeline of the attacks performed and of the events recorded in each unit and in the security operations center.

**Example.** A sanitized extract of the security event memory of a gateway read after the diagnostic tests. The test passes if every attack in the timeline has a matching event with a plausible time and counter.

```text
2026-06-02T09:41:07Z gateway idsm event=SECURITY_ACCESS_FAILED unit=0x7E0 count=5
2026-06-02T09:41:09Z gateway idsm event=SECURITY_ACCESS_LOCKOUT unit=0x7E0 count=1
2026-06-02T09:58:30Z gateway idsm event=UNKNOWN_DIAG_SOURCE bus=Infotainment count=12
```

**Expected result.** Every attack of the assessment that the coverage matrix declares as detected produces the expected events, with accurate time stamps and context, and the filters never hide the first occurrence of an attack.

### OMSP-CONTROL-04.3 Protection and retention of security events

**Level.** L2

Check whether security events and logs are stored where a compromised application cannot modify or delete them, whether clearing them requires authentication and is itself recorded, what happens when the memory is full, how long they are kept in the vehicle and in the back end, and whether authorized staff can extract them in a way that preserves their integrity for a forensic analysis. Check also that they contain only the personal data needed for security purposes.

**Evidence.** Storage location and protection of the events, the result of clearing attempts with and without authentication, the behavior when the memory is full, the retention periods and the content of a sample of events.

**Example.** A table with the columns unit, event storage, clearing protected, overflow behavior, retention and personal data. A head unit that keeps its security log in a file that any process with system rights can delete, and that records the location of the vehicle in every event, is recorded as a finding.

**Expected result.** Security events are protected against modification and unauthorized deletion, clearing them is authenticated and logged, the memory keeps the first and the latest events when it overflows, retention supports the forensic capability required by UN Regulation No. 155, and personal data is minimized.

### OMSP-CONTROL-04.4 Reporting to the security operations center

**Level.** L2

Check how qualified events travel from the units to the reporter and to the security operations center, whether the reports are authenticated and bound to the identity of the vehicle, whether events are buffered while the vehicle has no connectivity and sent later with their original time stamps, and whether the back end detects vehicles that stop reporting or send forged reports.

**Evidence.** Description of the reporting chain, captures of the reports where they can be observed, the result of the offline test, and the reaction of the back end to missing and forged reports.

**Example.** Events generated while the test vehicle is parked in an underground garage reach the security operations center forty minutes after it leaves, with their original time stamps. A report sent from a test device with the identity of the vehicle but without its key is rejected and raises an alert. The result is Pass.

**Expected result.** Reports are authenticated, bound to the vehicle and protected against replay, events are buffered and delivered after connectivity returns, and the back end detects silent vehicles and forged reports.

### OMSP-CONTROL-04.5 Incident response

**Level.** L2

Review the incident response plan of the manufacturer or the operator and, with its agreement, follow the handling of the events generated during the assessment as an exercise. Check how alerts are triaged, which roles and suppliers are involved, which response capabilities exist (configuration changes in the back end, revocation of keys and credentials, remote deactivation of a function, over the air updates), how the effectiveness of the measures is verified, and how authorities and customers are informed.

**Evidence.** The incident response plan, the record of the exercise with its timeline, and the list of response capabilities with the time needed to apply each one to the fleet.

**Example.** A timeline with the columns time, step, role and result. An alert that is classified correctly but only reaches the product team after five days, because the plan does not define who owns incidents in the telematics unit of a supplier, is recorded as a finding.

**Expected result.** Alerts are triaged within the defined times, responsibilities include suppliers, response capabilities are tested and fast enough for the risks identified, and the response follows the incident response of ISO/SAE 21434 and the reporting obligations of UN Regulation No. 155.

### OMSP-CONTROL-04.6 Evasion and overload of the detection

**Level.** L3

On a bench, check whether the detection still works when the attack avoids the obvious signatures, for example when an attack causes bus errors, bus off states or timeouts instead of new messages, when it imitates the timing of legitimate messages, or when it generates a large number of events to fill the memory or hit the rate limits. Check also that the configuration of the intrusion detection system can only be changed with a signed update.

**Evidence.** The scenarios tested, the events produced in each one, the behavior of the filters and rate limits under load, and the protection of the detection configuration.

**Example.** A table with the columns scenario, events expected, events recorded and result. A gateway that reports a spoofed message with an unexpected identifier, but reports nothing when an attack forces another unit into bus off and takes its place, fails the second scenario.

**Expected result.** Error states, bus off conditions and the absence of expected messages are reported as security events, flooding cannot hide the first events of an attack, and the detection configuration is protected against modification.

## Remediation

* Derive the security sensors and events from the TARA, so that every relevant attack class is detected, and evaluate the detection with realistic and stealthy attacks.
* Report communication faults, bus errors and missing units as security events in addition to fault codes.
* Protect security events against modification and unauthorized deletion, keep the first and the latest events when the memory overflows, and minimize personal data.
* Authenticate reports to the security operations center, bind them to the vehicle, buffer them while offline, and alert on vehicles that stop reporting.
* Maintain an incident response plan that includes suppliers, test the response capabilities regularly, and record the outcome for the reports required by UN Regulation No. 155.

## Tools

* [can-utils](https://github.com/linux-can/can-utils), to record the traffic of the bench while the attacks of other controls are reproduced.
* [Wireshark](https://www.wireshark.org/), to observe the reports sent from the vehicle to the back end on a test network.
* [python-udsoncan](https://github.com/pylessard/python-udsoncan), a UDS client library that can be used to read security event memories through the diagnostic services documented by the manufacturer.

## References

* ["UN Regulation No 155. Uniform provisions concerning the approval of vehicles with regards to cybersecurity and cybersecurity management system". UNECE, published in the Official Journal of the European Union. 2021](https://eur-lex.europa.eu/eli/reg/2021/387/oj)
* "ISO/SAE 21434:2021 Road vehicles. Cybersecurity engineering". ISO and SAE.
* "IEC 62443-3-3 Industrial communication networks. Network and system security. Part 3-3, System security requirements and security levels". IEC.
* ["Requirements on Intrusion Detection System". AUTOSAR. 2025](https://www.autosar.org/fileadmin/standards/R25-11/FO/AUTOSAR_FO_RS_IntrusionDetectionSystem.pdf)
* ["Specification of Intrusion Detection System Manager". AUTOSAR Classic Platform. 2025](https://www.autosar.org/fileadmin/standards/R25-11/CP/AUTOSAR_CP_SWS_IntrusionDetectionSystemManager.pdf)
* ["Specification of Intrusion Detection System Manager". AUTOSAR Adaptive Platform. 2025](https://www.autosar.org/fileadmin/standards/R25-11/AP/AUTOSAR_AP_SWS_IntrusionDetectionSystemManager.pdf)
* ["Incident Response Recommendations and Considerations for Cybersecurity Risk Management. A CSF 2.0 Community Profile". NIST SP 800-61 Rev. 3. NIST. 2025](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
* ["CAN Injection: keyless car theft". Ken Tindell, Canis Automotive Labs. 2023](https://kentindell.github.io/2023/04/03/can-injection/)
* ["CANflict: Exploiting Peripheral Conflicts for Data-Link Layer Attacks on Automotive Networks". Alvise de Faveri Tron, Stefano Longari, Michele Carminati, Mario Polino and Stefano Zanero. ACM Conference on Computer and Communications Security (CCS). 2022](https://arxiv.org/abs/2209.09557)
* ["CANnon: Reliable and Stealthy Remote Shutdown Attacks via Unaltered Automotive Microcontrollers". Sekar Kulandaivel, Shalabh Jain, Jorge Guajardo and Vyas Sekar. IEEE Symposium on Security and Privacy. 2021](https://users.ece.cmu.edu/~vsekar/assets/pdf/oakland21_cannon.pdf)
* ["A comprehensive guide to CAN IDS data and introduction of the ROAD dataset". Miki E. Verma, Robert A. Bridges, Michael D. Iannacone, Samuel C. Hollifield, Pablo Moriano, Steven C. Hespeler, Bill Kay and Frank L. Combs. PLOS ONE. 2024](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0296879)
