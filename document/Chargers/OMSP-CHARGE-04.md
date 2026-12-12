# [OMSP-CHARGE-04] Mobile charging apps

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Charging infrastructure | Short range, Remote | Charging, Not applicable |

## Summary

Mobile applications let users find charging points, start and stop sessions, pay, and in the case of home chargers, configure the device through Bluetooth or the local network. An attack on these applications could disable the charging service, change prices, start sessions on someone else's account or change the electrical configuration of a home charger.

![OMSP](/images/charger_app.png)

## Test Objectives

* Evaluate the mobile application against the OWASP MASVS.
* Determine whether the application's API enforces authorization for every charging point and session.
* Determine whether local configuration of home chargers requires authentication.

## How to Test

### OMSP-CHARGE-04.1 Mobile application

Test the application following the [OWASP MASTG](https://mas.owasp.org/MASTG/), with particular attention to storage of credentials and payment data, certificate validation and the protection of local Bluetooth commands.

**Expected result.** The application meets the MASVS requirements agreed with the client.

### OMSP-CHARGE-04.2 API authorization

With two test accounts, check whether one can start, stop or read sessions, invoices or charging points of the other.

**Expected result.** Every request is authorized against the user's identity and the ownership of the charging point.

### OMSP-CHARGE-04.3 Local pairing of home chargers

Review how the application pairs with a home charger and whether a nearby attacker can pair, change the maximum current or take control of the device.

**Expected result.** Pairing requires physical proof of possession (for example a code printed inside the charger), and configuration changes are authenticated.

## Remediation

* Apply the OWASP MASVS to the application and object level authorization to the API.
* Require proof of possession to pair with a charger.

## Tools

* [Frida](https://frida.re/), a dynamic instrumentation toolkit.
* [nRF Sniffer for Bluetooth LE](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE).

## References

* ["OWASP Mobile Application Security". OWASP](https://mas.owasp.org/)
* ["OWASP API Security Top 10 2023". OWASP](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
