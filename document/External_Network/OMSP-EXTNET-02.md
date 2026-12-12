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

## Test Objectives

* Evaluate the mobile application against the OWASP MASVS.
* Determine whether the application stores credentials, tokens or vehicle keys securely.
* Determine whether remote commands are authorized against the owner of the vehicle.
* Determine how vehicles are linked to accounts, and how access is granted to and revoked from secondary users.
* Determine whether authentication and sessions are strong enough for the functions the application controls.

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

**Expected result.** The application meets the MASVS requirements agreed with the client, stores tokens and keys in hardware backed storage, validates server certificates, and contains no secret that grants access to the back end by itself.

### OMSP-EXTNET-02.2 Vehicle linking

**Level.** L2

Review how a vehicle is linked to a user account (VIN, codes shown in the vehicle, confirmation in the vehicle, dealer activation) and whether an attacker who knows the VIN or the license plate can link a vehicle that is not theirs.

**Evidence.** Description of the linking flow, the data required at each step and the result of trying to link a test vehicle from an account without physical access to it.

**Expected result.** Linking requires proof of physical presence in the vehicle or proof of ownership, and the current owner is notified and can reject the new link.

### OMSP-EXTNET-02.3 Command authorization

**Level.** L2

With two test accounts and two vehicles, check whether one account can send commands to or read data from the other vehicle by changing identifiers in the requests. The back end side of this test is detailed in [OMSP-EXTNET-04](./OMSP-EXTNET-04.md).

**Evidence.** Requests and responses for each function tested with identifiers of the other account and vehicle.

**Expected result.** Every command and every data request is authorized against the relationship between the account and the vehicle, and the role of the user.

### OMSP-EXTNET-02.4 Secondary users and change of ownership

**Level.** L2

Share access with a secondary user, revoke it, and sell or reset the vehicle. Check whether previous users keep access through the application, through tokens issued before the change, or through digital keys stored on their phones.

**Evidence.** Access available to each previous user after revocation and after the change of ownership, with timestamps.

**Expected result.** Revocation and change of ownership remove access immediately on the back end and on the vehicle, invalidate existing tokens and digital keys, and notify the affected users.

### OMSP-EXTNET-02.5 Authentication and session management

**Level.** L1

Review the sign in process (password policy, second factor, protection against password guessing, account recovery), the lifetime of access and refresh tokens, whether sessions are revoked on logout and on password change, and whether sensitive commands such as unlocking or starting the vehicle require a fresh confirmation with a PIN or a biometric check.

**Evidence.** Authentication options, token lifetimes, the behavior after logout and password change, and the confirmation required for each sensitive command.

**Expected result.** Multi factor authentication is available, guessing attempts are limited, tokens are short lived and revoked when the session ends or the password changes, and sensitive commands require a recent user confirmation on the phone.

### OMSP-EXTNET-02.6 Third party integrations

**Level.** L2

Identify the integrations that can act on the vehicle or read its data on behalf of the user, such as smartwatches, voice assistants, home automation platforms, insurance applications and data sharing under the EU Data Act. Check the permissions requested by each one, how the user grants and revokes them, and whether they are limited to what each integration needs.

**Evidence.** List of integrations with the scopes granted to each one, the consent screens shown to the user and the result of a revocation.

**Expected result.** Each integration receives only the scopes it needs after explicit user consent, the user can see and revoke every grant, and revocation takes effect immediately.

## Remediation

* Apply the OWASP MASVS to the application and keep secrets out of the application package.
* Require proof of physical presence or ownership to link a vehicle, and notify the owner of every new link.
* Authorize every command on the back end against the account, the vehicle and the role of the user.
* Offer multi factor authentication, use short lived tokens and confirm sensitive commands on the phone.
* Revoke tokens, shared access and digital keys immediately on revocation and change of ownership.
* Limit third party integrations to the minimum scopes and let the user review and revoke them.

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
