# [OMSP-OPCLOSE-05] Internet

| Applies to | Attack vector | Vehicle state |
|---|---|---|
| Connected cars, Car sharing | Remote | Stationary |

## Summary

Connected vehicles can open and close their doors, boot and windows through the Internet, usually from a mobile application. In car sharing, besides the user's application, an operator can open or close any vehicle from a central platform, usually a web panel.

The command travels from the application to the back end, from the back end to the telematics unit, and from the telematics unit to the unit that drives the locks. This control checks that each step can only be used by authorized parties. It is closely related to [OMSP-EXTNET-02](../External_Network/OMSP-EXTNET-02.md), [OMSP-EXTNET-04](../External_Network/OMSP-EXTNET-04.md) and [OMSP-SHARE-02](../Car_Sharing_Systems/OMSP-SHARE-02.md).

![OMSP](/images/opcloseteslaapp.png)

## Test Objectives

* Determine whether remote opening can be requested by someone other than the owner or an authorized operator.
* Determine whether the telematics unit accepts commands only from the authenticated back end.
* Determine whether remote opening is notified and logged.

## How to Test

### OMSP-OPCLOSE-05.1 Authorization of the command

With two test accounts and two vehicles, check whether one account can open the other vehicle.

**Expected result.** The back end authorizes the command against the relationship between the account and the vehicle.

### OMSP-OPCLOSE-05.2 Command integrity to the vehicle

Check whether the command received by the telematics unit is signed by the back end and whether the unit accepts commands from any other source (SMS, local network, diagnostic interface).

**Expected result.** Only commands signed by the back end, fresh and addressed to the vehicle, are executed.

### OMSP-OPCLOSE-05.3 Notification and logging

Open the vehicle remotely and check whether the owner is notified and whether the action is logged with its origin.

**Expected result.** The owner receives a notification and the action is logged.

## Remediation

* Authorize remote commands on the back end and sign them end to end.
* Notify the owner of every remote opening.

## Tools

* [Frida](https://frida.re/), to analyze the mobile application.

## References

* ["OWASP API Security Top 10 2023". OWASP](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
