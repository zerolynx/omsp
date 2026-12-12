# [OMSP-BUSLOGIC-02] Features on demand and subscriptions

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing |
| Attack vector | Physical, Remote |
| Vehicle state | Stationary, In motion |
| Typical impact | Safety, Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.1, 4.3.6, 4.3.7 |

## Summary

Many manufacturers ship vehicles with hardware that is enabled later through a one time purchase or a subscription, such as extra power or acceleration, heated seats, driver assistance and parking functions, navigation, premium connectivity or a larger usable battery. The user buys the feature in the mobile app, on a web shop or in the vehicle, the back end records an entitlement for that vehicle, and the vehicle receives it over the air as a signed configuration file, a feature flag, an activation code or new ECU coding values. One or more control units then check the entitlement and enable the function.

If enforcement is weak, a user can enable features without paying, keep them after the subscription ends, or move them to another vehicle, and third party services that sell unlocked features through diagnostic coding tools are common. Research presented at Black Hat USA 2023 showed how a hardware attack on the infotainment computer of a vehicle could unlock paid features and extract a key that identifies the vehicle to the back end. If the opposite happens, a legitimate user can lose a feature they paid for, for example after a reset or a change of ownership.

Features on demand also have a safety side. Enabling or disabling a function that changes the behavior of the vehicle, such as power, driving modes or driver assistance, must not happen while the vehicle is in motion, and a change of configuration of a type approved system is a software update in the sense of UN Regulation No. 156, which must be managed by the software update management system of the manufacturer.

The figure shows a typical flow for buying and enforcing a feature.

```mermaid
sequenceDiagram
    participant U as User app or vehicle store
    participant B as Manufacturer back end
    participant P as Payment provider
    participant V as Vehicle
    U->>B: Purchase or subscribe to a feature
    B->>P: Validate the payment
    P-->>B: Payment confirmed
    B->>B: Record the entitlement for this vehicle
    B->>V: Signed entitlement bound to the vehicle and the validity period
    V->>V: Verify the signature, the vehicle identity and the dates
    V->>V: Enable the feature when the vehicle is in a safe state
    B->>V: Expiry or revocation
    V->>V: Disable the feature at the next safe state
```

## Threats

* Paid features are enabled without paying, through manipulated entitlements, diagnostic coding or the purchase flow.
* Features remain available after the subscription ends, for example by keeping the vehicle offline or changing its clock.
* Entitlements are copied from one vehicle to another.
* A feature that changes the behavior of the vehicle is enabled or disabled while driving.
* A previous owner keeps access to the vehicle or to its subscriptions after a sale, or a new owner loses features that belong to the vehicle.
* Older or foreign market software is installed to obtain features that the current software protects.

## Case Studies

* **Paid features unlocked on the infotainment computer (2023).** Werling and colleagues presented at Black Hat USA 2023 a voltage fault injection attack on the infotainment processor of an electric vehicle that gave them root access, showed that the vehicle configuration kept by the gateway listed paid features, unlocked rear seat heaters because that setting was not protected by a signature in the firmware version they studied, and extracted the credentials that identify the vehicle to the back end. Test cases [OMSP-BUSLOGIC-02.1](#omsp-buslogic-021-entitlement-storage) and [OMSP-BUSLOGIC-02.8](#omsp-buslogic-028-consistency-between-entitlements-and-vehicle-configuration) target this weakness.
* **Paid features removed after a resale (2020).** Electrek reported that a manufacturer sold a used vehicle with advanced driver assistance features to a dealer, then ran a remote audit that removed those features because it considered they had not been paid for, after the vehicle had been resold with the features on its sticker. Test cases [OMSP-BUSLOGIC-02.3](#omsp-buslogic-023-transfer-and-change-of-ownership) and [OMSP-BUSLOGIC-02.8](#omsp-buslogic-028-consistency-between-entitlements-and-vehicle-configuration) check that ownership rules are defined and that changes to entitlements are applied consistently.
* **Remote commands without an active subscription (2024).** Sam Curry and colleagues found that flaws in a dealer portal of a manufacturer allowed remote control of key functions of vehicles from their licence plate, whether or not the vehicle had an active connected services subscription, and allowed the attacker to add themselves as an invisible second user. Test cases [OMSP-BUSLOGIC-02.2](#omsp-buslogic-022-subscription-lifecycle), [OMSP-BUSLOGIC-02.3](#omsp-buslogic-023-transfer-and-change-of-ownership) and [OMSP-BUSLOGIC-02.9](#omsp-buslogic-029-entitlement-checks-in-back-end-services) detect these gaps.

## Test Objectives

* Identify where the entitlement of each feature is stored and who enforces it.
* Determine whether a feature can be enabled, extended or transferred without a valid entitlement.
* Determine whether entitlements are bound to a single vehicle and survive resets only when valid.
* Determine whether features are activated and deactivated only in a safe vehicle state.
* Determine whether the back end enforces entitlements for its own services and detects vehicles whose configuration does not match their entitlements.

## Before You Start

* **Access.** A test vehicle or a bench with the control units involved, test accounts in the vehicle store, and trial or test subscriptions that the client can create and cancel.
* **Information.** The list of features on demand, the architecture of the entitlement system, the control units that enforce each feature and the rules for change of ownership.
* **Equipment.** An intercepting proxy for the mobile app and the store, a dynamic instrumentation toolkit, a diagnostic interface and, for hardware tests, the tools agreed for the target control unit.
* **Safety.** Activation tests of features that affect driving must be done on a bench or with the vehicle stationary, and tests in motion only on a closed test track.

## How to Test

### OMSP-BUSLOGIC-02.1 Entitlement storage

**Level.** L3

Identify where entitlements are stored on the vehicle (configuration files, ECU coding values, certificates, activation codes) and whether they are protected by a signature that is verified on the vehicle, and whether the keys used to verify them are protected.

**Evidence.** Location and format of the entitlements, the verification observed and the result of presenting a modified entitlement on a bench.

**Example.** A table with one row per feature and columns for where its entitlement is stored, whether it is signed, which control unit verifies it, when it is verified and the result of the bench test with a modified copy. A feature flag stored in a configuration item without a signature is a Fail.

**Expected result.** Entitlements are signed by the back end, bound to the vehicle identity and verified every time the feature is used, with verification keys protected by the hardware of the control unit.

### OMSP-BUSLOGIC-02.2 Subscription lifecycle

**Level.** L1

Activate a trial or a subscription, let it expire or cancel it, and check whether the feature remains available, including when the vehicle stays offline after the end date or its clock is changed through the user interface.

**Evidence.** State of the feature at each step of the lifecycle and in each offline scenario.

**Example.** A table with one row per step (trial active, trial expired online, subscription cancelled, vehicle offline for 30 days after expiry, clock moved back through the settings menu) and columns for the expected and observed state of the feature.

**Expected result.** The feature is disabled when the entitlement ends. Offline grace periods are limited and documented, and they do not depend on a clock that the user can change.

### OMSP-BUSLOGIC-02.3 Transfer and change of ownership

**Level.** L2

Check whether an entitlement can be replayed on another vehicle, and what happens to subscriptions, digital keys, app access and personal data when the vehicle is sold or reset.

**Evidence.** Result of presenting the entitlement of one vehicle to another, and the state of accounts and data after a change of ownership.

**Example.** After a test change of ownership, the previous owner account still sees the vehicle location and can send remote commands, or the new owner loses a feature that the published terms attach to the vehicle. Either observation is a Fail.

**Expected result.** Entitlements cannot be reused on a different vehicle, a change of ownership revokes the access of the previous owner and deletes or separates the data, and features bought for the vehicle remain available to the new owner according to the published terms.

### OMSP-BUSLOGIC-02.4 Purchase flow

**Level.** L2

Review the purchase flow in the mobile application, the web shop and the vehicle, looking for prices calculated on the client, receipts that can be reused, missing validation on the server and race conditions between purchase, refund and activation.

**Evidence.** Requests of the purchase flow and the result of each manipulation.

**Example.** An excerpt with placeholder identifiers where the store accepts a price sent by the client is a Fail, because the entitlement is created for less than the published price.

```http
POST /store/v1/orders HTTP/1.1
{"vin":"<test VIN>","feature":"FEATURE-A","price":0.01,"currency":"EUR"}

HTTP/1.1 201 Created
{"order":"ORD-0001","status":"paid","entitlement":"granted"}
```

**Expected result.** Prices and entitlements are decided only by the back end, receipts are validated with the payment provider, and a refund or a cancelled payment revokes the entitlement.

### OMSP-BUSLOGIC-02.5 Activation through diagnostics or coding

**Level.** L2

Check whether the coding values or configuration parameters that enable a feature can be changed with diagnostic services through the OBD connector, without an entitlement from the back end, following [OMSP-INTNET-06](../Internal_Network/OMSP-INTNET-06.md) for the diagnostic protection.

**Evidence.** Diagnostic services and data identifiers involved, the authentication they require and the result of changing them on a bench.

**Expected result.** Coding that enables paid or safety relevant features requires authenticated diagnostic access, and the vehicle cross checks the coding with a valid signed entitlement.

### OMSP-BUSLOGIC-02.6 Activation and expiry while driving

**Level.** L2

Check what happens when an entitlement for a feature that affects the behavior of the vehicle, such as power, driving modes or driver assistance, is activated, revoked or expires while the vehicle is in motion.

**Evidence.** Behavior of the vehicle and the messages shown to the driver in each case, recorded on a bench or on a closed test track.

**Example.** A power upgrade that expires while the vehicle is accelerating on a closed test track and reduces the available torque at once, without any prior message to the driver, is a Fail.

**Expected result.** Changes are applied only when the vehicle is in a safe state, for example at the next ignition cycle, and the driver is informed in advance.

### OMSP-BUSLOGIC-02.7 Software downgrade and market variants

**Level.** L3

On a bench, check whether a control unit accepts an older software version or the software of another market or trim level, and whether doing so enables features that the current software protects or bypasses the entitlement checks, following [OMSP-EXTNET-05](../External_Network/OMSP-EXTNET-05.md) for the update process.

**Evidence.** Versions and variants tried, the result of each installation attempt, and the features available afterwards.

**Expected result.** Control units refuse older versions with known weaknesses and software that does not match the vehicle variant, and entitlement checks do not depend on the software version installed.

### OMSP-BUSLOGIC-02.8 Consistency between entitlements and vehicle configuration

**Level.** L2

Check whether the back end compares the configuration and the features reported by each vehicle with its entitlement records, how differences are detected, who reviews them, how the owner is informed, and how corrections are applied to the vehicle.

**Evidence.** Description of the reconciliation process, the result of a test vehicle with a feature enabled without entitlement, and the notification and correction that followed.

**Example.** A table with one row per test vehicle and columns for the features reported by the vehicle, the features in the entitlement records, the differences found, the time until detection and the action taken.

**Expected result.** Differences between the vehicle configuration and the entitlements are detected, reviewed and logged, owners are informed before a feature is removed, and corrections are applied through the software update management system in a safe vehicle state.

### OMSP-BUSLOGIC-02.9 Entitlement checks in back end services

**Level.** L1

For services delivered by the back end, such as remote commands, live traffic, stolen vehicle tracking or premium connectivity, check whether the back end verifies the subscription of the vehicle and the authorization of the user on every request, including requests from dealer, partner and support portals.

**Evidence.** Requests to each service for a test vehicle without an active subscription, from the user app and from each portal in scope, and the responses.

**Expected result.** Every back end service checks the entitlement of the vehicle and the authorization of the requester on the server, whatever portal or API the request comes from, and requests without a valid entitlement are rejected and logged.

## Remediation

* Sign entitlements and bind them to a unique vehicle identity.
* Verify entitlements on the vehicle at runtime, not only at installation, and protect the verification keys in hardware.
* Validate every purchase, refund and cancellation on the back end.
* Protect the coding of features with authenticated diagnostics and cross check it with the entitlement.
* Apply activation and deactivation only in a safe vehicle state and manage them through the software update management system.
* Define and implement the rules for change of ownership.
* Protect control units against downgrade and against software of other variants.
* Reconcile vehicle configurations with entitlement records and inform owners before any change.
* Check entitlements on the server for every back end service and portal.

## Tools

* [Frida](https://frida.re/), a dynamic instrumentation toolkit, useful to inspect the purchase flow of mobile applications.
* [mitmproxy](https://www.mitmproxy.org/), an open source intercepting proxy for the requests of the app and the store.
* [Caring Caribou](https://github.com/CaringCaribou/caringcaribou), a car security exploration tool that discovers diagnostic services and data identifiers.

## References

* ["Jailbreaking an Electric Vehicle in 2023 or What It Means to Hotwire Tesla's x86-Based Seat Heater". Christian Werling, Niclas Kühnapfel, Hans Niklas Jacob and Oleg Drokin. Black Hat USA. 2023](https://i.blackhat.com/BH-US-23/Presentations/US-23-Werling-Jailbreaking-Teslas.pdf)
* ["API6:2023 Unrestricted Access to Sensitive Business Flows". OWASP. 2023](https://api-security.owasp.org/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/)
* ["OWASP Mobile Application Security Testing Guide (MASTG)". OWASP](https://mas.owasp.org/MASTG/)
* ["UN Regulation No 156. Uniform provisions concerning the approval of vehicles with regards to software update and software updates management system". UNECE, published in the Official Journal of the European Union. 2021](https://eur-lex.europa.eu/eli/reg/2021/388/oj)
* ["Tesla takes away Autopilot from used Model S sold through dealer". Fred Lambert. Electrek. 2020](https://electrek.co/2020/02/07/tesla-takes-away-autopilot-used-car-sold-dealer/)
* ["Hacking Kia. Remotely Controlling Cars With Just a License Plate". Sam Curry et al. 2024](https://samcurry.net/hacking-kia)
