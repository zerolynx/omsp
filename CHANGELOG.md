# Changelog

## v1.1 (December 2026)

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

## v1.001 (Release Candidate)

* First public release.
