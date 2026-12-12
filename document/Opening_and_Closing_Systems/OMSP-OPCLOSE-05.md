# [OMSP-OPCLOSE-05] Internet

| Attribute | Value |
|---|---|
| Applies to | Connected cars, Car sharing |
| Attack vector | Remote |
| Vehicle state | Stationary, In motion |
| Typical impact | Financial, Privacy, Safety |
| UN R155 Annex 5 | 4.3.1, 4.3.2, 4.3.5 |

## Summary

Connected vehicles can open and close their doors, boot and windows through the Internet, and many can also start the engine or the climate control, usually from a mobile application, a smartwatch, a voice assistant or a web portal. In car sharing and fleets, besides the user's application, an operator can open, close or immobilize any vehicle from a central platform, usually a web panel.

The command travels from the application to the manufacturer or operator back end, which checks that the account is linked to the vehicle and has permission for that function. Because the telematics unit sleeps to save battery, the back end usually wakes it with an SMS or a push message, and the unit then opens a mutually authenticated TLS connection to receive the command. The telematics unit checks the command and the vehicle state and forwards the request over the vehicle network to the unit that drives the locks. Each step must only be usable by authorized parties.

In practice the weakest step is often the back end. Between 2023 and 2025, researchers showed that authorization flaws in manufacturer services, dealer portals and administration panels allowed vehicles of several brands to be located, unlocked and started remotely knowing only the vehicle identification number or the licence plate. Ownership changes are another weak point, because a previous owner or driver may keep remote access after the vehicle has been sold. This control is closely related to [OMSP-EXTNET-02](../External_Network/OMSP-EXTNET-02.md), [OMSP-EXTNET-04](../External_Network/OMSP-EXTNET-04.md) and [OMSP-SHARE-02](../Car_Sharing_Systems/OMSP-SHARE-02.md).

![OMSP](../../images/opcloseteslaapp.png)

The figure shows the usual path of a remote unlock command.

```mermaid
sequenceDiagram
    participant A as Mobile app
    participant B as Back end
    participant T as Telematics unit
    participant C as Body controller
    A->>B: Unlock request with the user token
    B->>B: Check the account, its link to the vehicle and its permissions
    B->>T: Wake up by SMS or push message if the unit is asleep
    T->>B: Mutually authenticated TLS session
    B->>T: Signed unlock command with vehicle identifier and timestamp
    T->>T: Verify signature, freshness and vehicle state
    T->>C: Unlock request over the vehicle network
    C-->>T: Doors unlocked
    T-->>B: Result
    B-->>A: Result, and notification to the owner
```

## Threats

* Opening, starting or locating a vehicle from another account because the back end does not check the link between the account and the vehicle.
* Sending commands to the telematics unit from a source other than the authenticated back end (SMS, local networks, diagnostic interfaces).
* Remote access kept by a previous owner, driver or operator after the vehicle has changed hands.
* Remote commands executed in an unsafe vehicle state, for example opening windows or doors while driving.
* Abuse of operator, dealer or support panels to control vehicles of any customer.

## Test Objectives

* Determine whether remote opening can be requested by someone other than the owner or an authorized operator.
* Determine whether the telematics unit accepts commands only from the authenticated back end.
* Determine whether remote opening is notified and logged.
* Determine whether remote access is removed when ownership changes.
* Determine whether remote commands respect the vehicle state.
* Determine whether operator and dealer access is restricted and audited.

## Before You Start

* **Access.** At least two test accounts and two test vehicles or vehicle simulators, an operator or dealer test account if in scope, and permission to analyze the mobile application and the telematics unit.
* **Information.** List of remote functions, the API documentation, the command flow to the vehicle and the ownership transfer procedure.
* **Equipment.** A rooted or jailbroken test phone, an intercepting proxy for the application traffic and, for the telematics checks, a bench with the telematics unit and a test SIM or a private cellular network.
* **Safety.** Only use accounts and vehicles that belong to the engagement, never query identifiers of real customers, and test commands in motion only on a closed track or with a hardware in the loop bench.

## How to Test

### OMSP-OPCLOSE-05.1 Authorization of the command

**Level.** L2

With two test accounts and two vehicles, check whether one account can locate, open or start the other vehicle by changing the vehicle identifier or other parameters of the request.

**Evidence.** Requests and responses for each account and vehicle combination.

**Expected result.** The back end authorizes every command against the relationship between the account and the vehicle and against the permissions of that account.

### OMSP-OPCLOSE-05.2 Command integrity to the vehicle

**Level.** L3

Check whether the command received by the telematics unit is signed by the back end, fresh and addressed to that vehicle, and whether the unit accepts commands from any other source (SMS, local networks, diagnostic interface).

**Evidence.** Description of the command format and of its protection, and the result of sending modified, old or unsigned commands on the bench.

**Expected result.** Only commands signed by the back end, fresh and addressed to the vehicle are executed, and SMS messages can only wake the unit, never carry a command.

### OMSP-OPCLOSE-05.3 Notification and logging

**Level.** L1

Open the vehicle remotely and check whether the owner is notified and whether the action is logged with its origin.

**Evidence.** Notifications received and the log entry with its timestamp and origin.

**Expected result.** The owner receives a notification and the action is logged with the account or operator that requested it.

### OMSP-OPCLOSE-05.4 Ownership transfer

**Level.** L2

Simulate the sale of a test vehicle, or the end of a rental or lease, and check whether the previous owner, the secondary users and their shared keys keep any remote access.

**Evidence.** Steps of the transfer procedure and the result of remote commands sent with the previous accounts after the transfer.

**Expected result.** The transfer requires proof of ownership, removes every previous account, shared key and session, and the new owner can see and remove any remaining access.

### OMSP-OPCLOSE-05.5 Vehicle state restrictions

**Level.** L2

Check how the vehicle handles remote opening, window, remote start and remote immobilization commands while it is moving, while the ignition is on and while it is charging.

**Evidence.** Reaction of the vehicle to each command in each state, observed on a closed track or a hardware in the loop bench.

**Expected result.** Commands that could affect safety are refused or postponed while the vehicle is moving, and remote immobilization only prevents the next start instead of stopping a moving vehicle.

### OMSP-OPCLOSE-05.6 Operator and dealer access

**Level.** L2

Check how operator, dealer and support panels authenticate their users, which vehicles each user can control, and whether their actions are logged and reviewed.

**Evidence.** Authentication methods, the scope of a test operator account and the audit log entries generated by its actions.

**Expected result.** Panels require strong multifactor authentication, users can only act on the vehicles assigned to them, and every action is logged and attributable.

## Remediation

* Authorize remote commands on the back end against the account, the vehicle and the permissions, and sign them end to end.
* Accept commands in the telematics unit only from the authenticated back end and use SMS only to wake it up.
* Notify the owner of every remote opening and log its origin.
* Remove all previous access when ownership changes.
* Check the vehicle state before executing remote commands.
* Protect operator and dealer panels with multifactor authentication, least privilege and audit.

## Tools

* [Frida](https://frida.re/), to analyze the mobile application.
* [mitmproxy](https://www.mitmproxy.org/), an open source intercepting proxy for HTTP and TLS traffic of the application.

## References

* ["OWASP API Security Top 10 2023". OWASP](https://api-security.owasp.org/editions/2023/en/0x11-t10/)
* ["Web Hackers vs. The Auto Industry: Critical Vulnerabilities in Ferrari, BMW, Rolls Royce, Porsche, and More". Sam Curry. 2023](https://samcurry.net/web-hackers-vs-the-auto-industry)
* ["Hacking Kia: Remotely Controlling Cars With Just a License Plate". Sam Curry. 2024](https://samcurry.net/hacking-kia)
* ["Hacking Subaru: Tracking and Controlling Cars via the STARLINK Admin Panel". Sam Curry and Shubham Shah. 2025](https://samcurry.net/hacking-subaru)
* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
