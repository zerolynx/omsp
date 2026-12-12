# [OMSP-EXTNET-02] Remote control apps

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing | Remote | Stationary |

## Summary

Most manufacturers of connected vehicles offer mobile applications to interact with the vehicle. Functions such as locating it, unlocking the doors, starting the climate control, managing the alarm, opening the windows or flashing the lights in a car park improve the experience of the user.

These functions also make the manufacturer responsible for validating every request the application sends. A manipulated application, or a direct call to its API, could trigger actions on vehicles of other users or functions that are not available in the application itself.

![OMSP](/images/mobileApps.png)

Examples of applications from Tesla, Mercedes and BMW. Image from play.google.com.

## Test Objectives

* Evaluate the mobile application against the OWASP MASVS.
* Determine whether the application stores credentials, tokens or vehicle keys securely.
* Determine whether remote commands are authorized against the owner of the vehicle.
* Determine how access is granted to and revoked from secondary users.

## How to Test

### OMSP-EXTNET-02.1 Mobile application

Test the application following the [OWASP MASTG](https://mas.owasp.org/MASTG/), with particular attention to local storage, certificate validation, authentication and the protection of the API keys embedded in the application.

**Expected result.** The application meets the MASVS requirements agreed with the client.

### OMSP-EXTNET-02.2 Vehicle linking

Review how a vehicle is linked to a user account (VIN, codes shown in the vehicle, confirmation in the vehicle) and whether an attacker who knows the VIN can link a vehicle that is not theirs.

**Expected result.** Linking requires proof of physical presence in the vehicle, and the owner is notified.

### OMSP-EXTNET-02.3 Command authorization

With two test accounts and two vehicles, check whether one account can send commands to or read data from the other vehicle by changing identifiers in the requests. The back end side of this test is detailed in [OMSP-EXTNET-04](./OMSP-EXTNET-04.md).

**Expected result.** Every command is authorized against the relationship between the account and the vehicle.

### OMSP-EXTNET-02.4 Secondary users and change of ownership

Share access with a secondary user, revoke it, and sell or reset the vehicle. Check whether previous users keep access.

**Expected result.** Revocation and change of ownership remove access immediately on the back end and on the vehicle.

## Remediation

* Apply the OWASP MASVS to the application.
* Require proof of physical presence to link a vehicle.
* Authorize every command on the back end and revoke access on change of ownership.

## Tools

* [Frida](https://frida.re/), a dynamic instrumentation toolkit.
* [jadx](https://github.com/skylot/jadx), a decompiler for Android applications.

## References

* ["OWASP Mobile Application Security". OWASP](https://mas.owasp.org/)
* ["Hacking Connected Cars: Tactics, Techniques, and Procedures". Alissa Knight. Wiley. 2020](https://www.wiley.com/en-es/shop/general-introductory-computer-science/hacking-connected-cars-tactics-techniques-and-procedures-p-9781119491736)
