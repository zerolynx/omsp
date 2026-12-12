# Changelog

OMSP numbers its versions in the same way as other open testing guides. Minor versions keep every identifier, and major versions can renumber or retire controls.

## OMSP 3.1 (December 2026)

### Added

* A Case Studies section in every control, with 168 public incidents, vulnerabilities and research results from 2010 to 2026, each one linked to the test cases that would detect it.
* Examples of results and evidence in the test cases, and a complete example finding in the [methodology](./document/Methodology.md#reporting-a-finding).
* 121 new test cases from advanced research, from 287 to 408. Among them, aftermarket devices on the diagnostic connector, CAN controller hardening, 10BASE-T1S segments, HSM configuration and lifecycle states, limits on automated actuation, modem applications, staff actions on customer vehicles, campaign rollout and halt for OTA updates, collective perception data, digital key sharing and termination, BLE TPMS sensors, adversarial robustness of perception, legacy train radio commands, power line modem keys, signed meter values, charger registration and ownership, hidden engineering modes, entitlement checks in back end services, public code and leak monitoring and CI workflow permissions.
* New controls.
  * OMSP-CONTROL-04 Vehicle security monitoring and incident response.
  * OMSP-INFO-07 In-vehicle AI and voice assistants.

### Changed

* Threats, test objectives and remediation extended in many controls with the results of the research.
* Diagrams updated with the new test cases and controls.
* The coverage chart and the table of contents show the number of case studies.
* Images reviewed. Photographs taken from third party websites, which were outdated or not covered by the licence of the project, and images that were no longer used have been removed. The CAN diagrams are now vector figures, the NMEA image is now a text example, the remaining photographs are lighter and every image has a description.

### Fixed

* References that moved or became unavailable replaced with their current or archived versions.

## OMSP 3.0 (December 2026)

### Added

* Assessment levels L1 (Essential), L2 (Standard) and L3 (Advanced) for every test case, defined in the [methodology](./document/Methodology.md#assessment-levels).
* Versioned identifiers for reports and certification evidence, for example `OMSP-v3-INTNET-06.2`.
* Mapping of every control to the threat categories of Annex 5 of UN Regulation No. 155 and to the impact categories of ISO/SAE 21434.
* Evidence to collect in every test case, and a Threats and a Before You Start section in every control.
* A reporting template for findings in the methodology.
* Mermaid diagrams in every category and in most controls, a new attack surface map and a coverage chart by category and level.
* 96 new test cases, from 191 to 287. Among them, eSIM and modem isolation, OTA key management and alternative update paths, V2X trust lists, phone projection, in cabin cameras, SecOC design, MACsec, fault injection resistance, drive by wire fallback, digital key owner pairing and secure ranging, sensor fusion, bidirectional charging, smart charging, ad hoc payment, fleet wide commands, CI and CD security gates and provenance verification.

### Changed

* Every control rewritten with the OMSP 3 template and reviewed against the 2024 to 2026 state of the art, including CAN XL, zonal architectures, automotive Ethernet, the CCC Digital Key, Galileo OSNMA, ISO 15118-20, OCPP 2.0.1 and 2.1, OCPI 2.2.1, the AFIR regulation, the EU Data Act and the Cyber Resilience Act.
* Controls renamed.
  * OMSP-CHARGE-01 from Car to Vehicle charging interface.
  * OMSP-CHARGE-02 from Charger points to Charging points.
  * OMSP-CHARGE-03 from ID card and physical token to Identification cards and tokens.
  * OMSP-OPCLOSE-02 from Radio frequency to Radio frequency keys and immobilizers.
  * OMSP-SENSOR-07 from Remote detection systems to Radar and LiDAR.
  * OMSP-SHARE-01 from Attacks to expansion kits to Car sharing kits and on board units.
  * OMSP-TESTENV-01 from Hardening review to Development environment hardening.
  * OMSP-TESTENV-02 from SSDLC to Secure development lifecycle.
* OMSP-SENSOR-05 now applies only to trains, because road side units are covered by OMSP-EXTNET-06.
* The checklist includes the level of every test case.
* References reviewed and verified, with new primary sources from standard bodies, regulators and academic and industry research. Sources that described attack procedures step by step and commercial tools were removed.
* Project team updated. Juan Antonio Calles remains as project leader, and the other leaders, contributors, editors and translators of the first versions have been removed.

### Fixed

* Image paths are now relative, so that images are shown in any copy of the repository.
* Version 1.1 is now numbered OMSP 2.0, and the release candidate v1.001 is now OMSP 1.0.

## OMSP 2.0 (December 2026, published as v1.1)

### Added

* Testing methodology ([document/Methodology.md](./document/Methodology.md)) with assessment phases, safety rules of engagement, attack vectors, vehicle states, rating of findings and the control template.
* Checklist ([document/Checklist.md](./document/Checklist.md)) with every control and test case.
* New controls.
  * OMSP-BUSLOGIC-02 Features on demand and subscriptions.
  * OMSP-SHARE-02 Fleet management platform.
  * OMSP-CHARGE-05 Charging back end and roaming.
  * OMSP-CONTROL-03 Debug interfaces and firmware protection.
  * OMSP-EXTNET-04 Telematics back end and APIs.
  * OMSP-EXTNET-05 Over the air updates.
  * OMSP-EXTNET-06 V2X communications.
  * OMSP-INFO-06 Personal data in the vehicle.
  * OMSP-INTNET-06 Diagnostic protocols.
  * OMSP-INTNET-07 Automotive Ethernet.
  * OMSP-OPCLOSE-06 Digital keys and ultra wideband.
  * OMSP-TESTENV-03 Software supply chain.
* Charging infrastructure and development environments as explicit targets.

### Changed

* Every control follows the same structure, with applicability (targets, attack vectors and vehicle states), test objectives, numbered test cases with their expected result, remediation, tools and references.
* Controls filled in where the How to Test, Tools or References sections were empty.
* OMSP-CONTROL-02 renamed from Monolithic control core to Centralized control core, to include zonal architectures.
* OMSP-INFO-03 renamed from GPS navigator to GNSS navigation, including Galileo OSNMA.
* OMSP-IFACE-01 no longer lists IP fragmentation attacks, which do not apply to physical controls, and now covers spoofing and replay of control messages.
* OMSP-INTNET-02 now covers CAN FD, AUTOSAR SecOC, CANsec, gateway filtering and intrusion detection.
* OMSP-CHARGE controls updated to ISO 15118-20 and the OCPP 2.0.1 security profiles.
* References to the OWASP MSTG updated to the OWASP MASTG and MASVS.
* Regulatory references added (UN Regulations No. 155 and 156, ISO/SAE 21434, ISO 24089, CLC/TS 50701, GDPR guidelines for connected vehicles).

### Fixed

* OMSP-TESTENV-02 header showed the identifier OMSP-TESTENV-01.
* OMSP-SENSOR-05 title appeared in Spanish in the category index.
* The references to the papers by Vinay Sunil Dherage and Ian Tabor in OMSP-INTNET-02 pointed to each other's documents.
* Broken links replaced with current or archived versions, and redirected links updated.
* Spelling and grammar errors across the document.

## OMSP 1.0 (March 2020, published as v1.001 Release Candidate)

* First public release.
