# [OMSP-EXTNET-02] Remote control apps

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing |
| Attack vector | Remote |
| Vehicle state | Stationary |
| Typical impact | Financial, Operational, Privacy |
| UN R155 Annex 5 | 4.3.1, 4.3.4, 4.3.5, 4.3.7 |

## Summary

Most manufacturers of connected vehicles offer mobile applications to interact with the vehicle. Functions such as locating it, locking and unlocking the doors, starting the climate control or the engine, managing the alarm, opening the windows, flashing the lights in a car park, scheduling charging or sending a destination to the navigation system improve the experience of the user. Car sharing operators offer similar applications in which the phone replaces the key for the duration of a rental.

The application does not talk to the vehicle directly. The user signs in with the manufacturer's identity provider, usually with OAuth 2.0 and OpenID Connect, and the application receives tokens that it presents to the manufacturer's API. The back end checks that the account is allowed to act on the vehicle, wakes up the telematics unit if needed and forwards the command over the vehicle's authenticated connection. The result comes back to the application, and the owner may receive a notification. Some applications also act as a digital key over Bluetooth Low Energy or ultra wideband, which is covered in [OMSP-OPCLOSE-06](../Opening_and_Closing_Systems/OMSP-OPCLOSE-06.md).

The figure shows the usual flow of a remote command.

```mermaid
sequenceDiagram
    participant U as Mobile app
    participant I as Identity provider
    participant A as Manufacturer API
    participant B as Telematics back end
    participant V as Vehicle TCU
    U->>I: Sign in with credentials and second factor
    I-->>U: Access token and refresh token
    U->>A: Remote command with access token and vehicle identifier
    A->>A: Check that the account may act on this vehicle
    A->>B: Authorized command
    B->>V: Wake up, then signed command over mutual TLS
    V-->>B: Command result
    B-->>U: Result and notification to the owner
```

These functions make the manufacturer responsible for validating every request the application sends. A manipulated application, a stolen token or a direct call to the API could trigger actions on vehicles of other users, reveal their location, or keep a previous owner or a former partner in control of a vehicle long after they should have lost access.

![OMSP](../../images/mobileApps.png)

Examples of applications from Tesla, Mercedes and BMW. Image from play.google.com.

## Threats

* Account takeover through weak authentication, leading to unlocking, starting or tracking the vehicle.
* Access to other users' vehicles by changing the vehicle or user identifiers in the requests.
* Linking a vehicle that is not owned by the attacker by knowing only its VIN or its license plate.
* Previous owners, drivers or shared users who keep access after a sale, a rental or a revocation, which can be used for stalking.
* Extraction of tokens, keys or API secrets stored insecurely on the phone or embedded in the application.
* Third party integrations with excessive permissions that expose vehicle data or functions.

## Case Studies

* **Account takeover with only an email address (2023).** Sam Curry and other researchers reported that the connected services of Hyundai and Genesis let an attacker take over an account and then lock, unlock, start, locate and honk vehicles knowing only the owner's email address, one of many flaws they found in the applications and back ends of more than a dozen manufacturers and suppliers. Test cases [OMSP-EXTNET-02.5](#omsp-extnet-025-authentication-and-session-management), [OMSP-EXTNET-02.3](#omsp-extnet-023-command-authorization) and [OMSP-EXTNET-02.8](#omsp-extnet-028-account-identifiers-and-email-verification) target this kind of weakness.
* **Owner replaced through a dealer portal (2024).** Sam Curry and other researchers showed that anyone could register an account in the Kia dealer portal and use its APIs to find the owner of a vehicle from its license plate, demote the owner and add themselves as primary user, which gave location, unlocking and starting in about 30 seconds without any notification to the owner. Kia fixed the issue before the publication. Test cases [OMSP-EXTNET-02.2](#omsp-extnet-022-vehicle-linking), [OMSP-EXTNET-02.4](#omsp-extnet-024-secondary-users-and-change-of-ownership) and [OMSP-EXTNET-02.7](#omsp-extnet-027-visibility-of-access-for-the-owner-and-the-driver) would detect the silent change of ownership.
* **Third party logging tool exposed vehicle functions (2022).** A researcher reported that he could unlock doors, open windows and locate more than 25 Tesla vehicles in 13 countries through self hosted instances of TeslaMate, an open source data logger that kept the owners' API tokens and was exposed on the Internet. The project disabled anonymous dashboard access by default within days and later encrypted the stored tokens. Test cases [OMSP-EXTNET-02.6](#omsp-extnet-026-third-party-integrations) and [OMSP-EXTNET-02.7](#omsp-extnet-027-visibility-of-access-for-the-owner-and-the-driver) cover the scope of tokens given to third parties and their visibility to the owner.
* **Connected car services used for stalking (2024).** The United States Federal Communications Commission opened a rulemaking after reports that connected car services, such as remote location and remote control, had been used to stalk and harass survivors of domestic violence, and asked what providers can do to prevent this misuse. Test cases [OMSP-EXTNET-02.4](#omsp-extnet-024-secondary-users-and-change-of-ownership), [OMSP-EXTNET-02.7](#omsp-extnet-027-visibility-of-access-for-the-owner-and-the-driver) and [OMSP-EXTNET-02.9](#omsp-extnet-029-in-vehicle-control-of-remote-access) check that people in the vehicle can see and stop remote access.

## Test Objectives

* Evaluate the mobile application against the OWASP MASVS.
* Determine whether the application stores credentials, tokens or vehicle keys securely.
* Determine whether remote commands are authorized against the owner of the vehicle.
* Determine how vehicles are linked to accounts, and how access is granted to and revoked from secondary users.
* Determine whether authentication and sessions are strong enough for the functions the application controls.
* Determine whether the owner and the driver can see who has access to the vehicle and can stop remote access from the vehicle.

## Before You Start

* **Access.** At least two test accounts and two test vehicles, or a vehicle and a back end simulator, so that authorization can be tested without affecting real customers.
* **Information.** The list of functions offered by the application, the account and vehicle linking process, and the roles available (owner, secondary user, fleet manager).
* **Equipment.** A rooted Android device or a jailbroken iOS device for dynamic analysis, an intercepting proxy, and the tools listed below.
* **Safety.** Remote commands can unlock or start a vehicle. Keep test vehicles in a controlled area while testing, and never send commands to vehicles that are not part of the scope.

## How to Test

### OMSP-EXTNET-02.1 Mobile application

**Level.** L1

Test the application following the [OWASP MASTG](https://mas.owasp.org/MASTG/), with particular attention to local storage of tokens and vehicle keys, certificate validation, the protection of the API keys and secrets embedded in the application, and the use of platform security features such as the Android Keystore and the iOS Keychain.

**Evidence.** MASVS results agreed with the client, with the location of any secret, token or key found in the application or its storage.

**Example.** A table with one row per secret found, with its location (application package, local storage, platform key store, logs), its type (API key, refresh token, digital key material) and what it grants on its own. A static API key in the application package that the back end accepts for vehicle lookups without any user token is a Fail.

**Expected result.** The application meets the MASVS requirements agreed with the client, stores tokens and keys in hardware backed storage, validates server certificates, and contains no secret that grants access to the back end by itself.

### OMSP-EXTNET-02.2 Vehicle linking

**Level.** L2

Review how a vehicle is linked to a user account (VIN, codes shown in the vehicle, confirmation in the vehicle, dealer activation) and whether an attacker who knows the VIN or the license plate can link a vehicle that is not theirs.

**Evidence.** Description of the linking flow, the data required at each step and the result of trying to link a test vehicle from an account without physical access to it.

**Example.** A sanitized record of an attempt by ACCOUNT_B to link VEHICLE_A knowing only its VIN. The result is a Pass if the link stays pending until it is confirmed inside VEHICLE_A and the current owner is notified, and a Fail if the response already grants access.

```http
POST /api/v1/vehicles/link HTTP/1.1
Authorization: Bearer TOKEN_ACCOUNT_B
Content-Type: application/json

{"vin": "VIN_A"}

HTTP/1.1 202 Accepted
{"status": "pending_in_vehicle_confirmation", "owner_notified": true}
```

**Expected result.** Linking requires proof of physical presence in the vehicle or proof of ownership, and the current owner is notified and can reject the new link.

### OMSP-EXTNET-02.3 Command authorization

**Level.** L2

With two test accounts and two vehicles, check whether one account can send commands to or read data from the other vehicle by changing identifiers in the requests. The back end side of this test is detailed in [OMSP-EXTNET-04](./OMSP-EXTNET-04.md).

**Evidence.** Requests and responses for each function tested with identifiers of the other account and vehicle.

**Example.** A matrix with one row per function (location, unlock, remote start, trip history, camera) and columns for the identifier that was changed, the expected response and the observed response. Reading the location of VEHICLE_B with the token of ACCOUNT_A is refused with an authorization error (Pass), while an unlock command for VEHICLE_B with the same token is accepted and executed (Fail).

**Expected result.** Every command and every data request is authorized against the relationship between the account and the vehicle, and the role of the user.

### OMSP-EXTNET-02.4 Secondary users and change of ownership

**Level.** L2

Share access with a secondary user, revoke it, and sell or reset the vehicle. Check whether previous users keep access through the application, through tokens issued before the change, or through digital keys stored on their phones.

**Evidence.** Access available to each previous user after revocation and after the change of ownership, with timestamps.

**Example.** A timeline for a revoked secondary user. The owner revokes the user at T0, the application of the revoked user still shows the live location at T0 plus 2 minutes, its refresh token is rejected at T0 plus 15 minutes, and the phone key stored on its phone still unlocks the vehicle the next day. The last observation is a Fail even though the back end session was revoked.

**Expected result.** Revocation and change of ownership remove access immediately on the back end and on the vehicle, invalidate existing tokens and digital keys, and notify the affected users.

### OMSP-EXTNET-02.5 Authentication and session management

**Level.** L1

Review the sign in process (password policy, second factor, protection against password guessing, account recovery), the lifetime of access and refresh tokens, whether sessions are revoked on logout and on password change, and whether sensitive commands such as unlocking or starting the vehicle require a fresh confirmation with a PIN or a biometric check.

**Evidence.** Authentication options, token lifetimes, the behavior after logout and password change, and the confirmation required for each sensitive command.

**Example.** Access tokens valid for 60 minutes, refresh tokens valid for 90 days that are not revoked when the password changes, and remote start allowed without a new PIN or biometric check. A refresh token captured before a password reset still works afterwards, which is a Fail.

**Expected result.** Multi factor authentication is available, guessing attempts are limited, tokens are short lived and revoked when the session ends or the password changes, and sensitive commands require a recent user confirmation on the phone.

### OMSP-EXTNET-02.6 Third party integrations

**Level.** L2

Identify the integrations that can act on the vehicle or read its data on behalf of the user, such as smartwatches, voice assistants, home automation platforms, insurance applications and data sharing under the EU Data Act. Check the permissions requested by each one, how the user grants and revokes them, and whether they are limited to what each integration needs.

**Evidence.** List of integrations with the scopes granted to each one, the consent screens shown to the user and the result of a revocation.

**Expected result.** Each integration receives only the scopes it needs after explicit user consent, the user can see and revoke every grant, and revocation takes effect immediately.

### OMSP-EXTNET-02.7 Visibility of access for the owner and the driver

**Level.** L1

Check whether the owner can see in the application every account, phone, digital key, third party integration and active session that has access to the vehicle, with its role, and whether the owner and the people in the vehicle are notified when someone is added, promoted or removed, when the ownership changes, and when the location is read or a remote command is sent.

**Evidence.** Access list shown to the owner compared with the accesses created during the test, and the notifications received in the application, by email and in the vehicle for each change, with timestamps.

**Example.** A passing result. After a test account is added as secondary user through the dealer portal, the owner receives a notification in the application and an email within a minute, the vehicle shows a message on the central display at the next ignition, and the access list shows the new user with its role and the date it was added.

**Expected result.** The owner can see and revoke every account, key, session and integration with access to the vehicle, every change of access or ownership is notified to the owner and shown in the vehicle, and remote location requests and commands are visible to the people who use the vehicle.

### OMSP-EXTNET-02.8 Account identifiers and email verification

**Level.** L2

Check how accounts are bound to email addresses and phone numbers. Verify whether a new identifier must be confirmed before it can be used, whether variants of an existing identifier (different case, added spaces or invisible characters, equivalent Unicode forms) can be registered as a separate account that some back end service later resolves to the existing user, and whether changing the email address or phone number of an account requires a new authentication and notifies the previous identifier.

**Evidence.** Registration and change attempts with each variant, the account that each service resolves them to, and the notifications sent to the previous identifier.

**Example.** A table with one row per variant of the owner's test address, and columns for whether the registration was accepted, whether a confirmation was required and which account the command API resolved it to. A variant with an added invisible character that is accepted at registration and later resolved to the owner's account by the command API is a Fail.

**Expected result.** Identifiers are normalized in the same way by every service before any check, are confirmed before use, cannot collide with an existing account, and can only be changed after a new authentication, with a notification to the previous identifier.

### OMSP-EXTNET-02.9 In-vehicle control of remote access

**Level.** L1

Check whether a driver who is in the vehicle can see that location sharing and remote functions are active, and whether the vehicle offers a way to suspend them, for example a privacy mode, without signing in to the owner's account. Review how the suspension is shown to the account owner, how functions required by law such as eCall are kept, and whether the manufacturer has a documented process to separate the accounts of a person at risk from those of an abuser.

**Evidence.** Indicators and settings available in the vehicle, the effect of suspending location sharing on the application and the back end, and the description of the support process.

**Expected result.** The vehicle shows when location sharing and remote access are active, the driver can suspend them from the vehicle, eCall and other legally required functions keep working, and the manufacturer has a documented and tested process to remove the access of a person who misuses it.

## Remediation

* Apply the OWASP MASVS to the application and keep secrets out of the application package.
* Require proof of physical presence or ownership to link a vehicle, and notify the owner of every new link.
* Authorize every command on the back end against the account, the vehicle and the role of the user.
* Offer multi factor authentication, use short lived tokens and confirm sensitive commands on the phone.
* Revoke tokens, shared access and digital keys immediately on revocation and change of ownership.
* Limit third party integrations to the minimum scopes and let the user review and revoke them.
* Show the owner every account, key, session and integration with access, notify every change, and show active remote access in the vehicle.
* Normalize and verify account identifiers consistently across services, and protect changes of email address or phone number.
* Let the driver suspend location sharing and remote functions from the vehicle, and offer a support process for people at risk of stalking.

## Tools

* [Frida](https://frida.re/), a dynamic instrumentation toolkit.
* [objection](https://github.com/sensepost/objection), a runtime mobile exploration toolkit based on Frida.
* [jadx](https://github.com/skylot/jadx), a decompiler for Android applications.
* [Apktool](https://apktool.org/), a tool to decode and rebuild Android application packages.
* [mitmproxy](https://mitmproxy.org/), an open source intercepting proxy for HTTP and WebSocket traffic.

## References

* ["OWASP Mobile Application Security". OWASP](https://mas.owasp.org/)
* ["OWASP Mobile Application Security Verification Standard (MASVS)". OWASP](https://mas.owasp.org/MASVS/)
* ["Web Hackers vs. The Auto Industry. Critical Vulnerabilities in Ferrari, BMW, Rolls Royce, Porsche, and More". Sam Curry. 2023](https://samcurry.net/web-hackers-vs-the-auto-industry)
* ["Hacking Kia. Remotely Controlling Cars With Just a License Plate". Sam Curry. 2024](https://samcurry.net/hacking-kia)
* ["Hacking Connected Cars. Tactics, Techniques, and Procedures". Alissa Knight. Wiley. 2020](https://www.wiley.com/en-es/shop/general-introductory-computer-science/hacking-connected-cars-tactics-techniques-and-procedures-p-9781119491736)
* ["Guidance on vehicle data, accompanying the Data Act". European Commission. 2025](https://digital-strategy.ec.europa.eu/en/library/guidance-vehicle-data-accompanying-data-act)
* ["Supporting Survivors of Domestic and Sexual Violence. Further Notice of Proposed Rulemaking, FCC 24-38". Federal Communications Commission. 2024](https://docs.fcc.gov/public/attachments/FCC-24-38A1.pdf)
* ["Teen Hacker Explains How He Gained Remote Access to Teslas Around the World". Gizmodo. 2022](https://gizmodo.com/tesla-hacker-david-colombo-teslamate-tesla-api-keys-1848418767)
* ["TeslaMate changelog, versions 1.25.1 and 1.27.0". TeslaMate. 2022](https://github.com/teslamate-org/teslamate/blob/main/CHANGELOG.md)
