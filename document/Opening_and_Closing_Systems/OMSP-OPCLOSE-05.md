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

![Remote controls in the mobile application of a car](../../images/opcloseteslaapp.png)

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
* Adding an attacker's account as a user of the vehicle through its public identifiers, without the owner's approval.
* Abuse of third party integrations that can send commands to the vehicle.

## Case Studies

* **Former lessee kept remote access (2020).** Krebs on Security reported that the former lessee of a Ford Focus Electric could still locate the vehicle, see where it had been driven, start it and lock or unlock its doors about four years after returning it. The manufacturer explained that dealers are expected to reset the vehicle to remove previous accounts. Test case [OMSP-OPCLOSE-05.4](#omsp-opclose-054-ownership-transfer) detects remote access that survives a change of user.
* **Vehicle identifiers used as authorization (2023).** Sam Curry and other researchers reported vulnerabilities in the services of many manufacturers and telematics providers, among them remote unlock, engine start and location of Honda, Nissan, Infiniti and Acura vehicles knowing only the vehicle identification number, and an authentication bypass in the administration panel of a fleet telematics provider that could send commands such as unlock and start to millions of devices. Test cases [OMSP-OPCLOSE-05.1](#omsp-opclose-051-authorization-of-the-command), [OMSP-OPCLOSE-05.6](#omsp-opclose-056-operator-and-dealer-access) and [OMSP-OPCLOSE-05.9](#omsp-opclose-059-third-party-and-delegated-access) detect these flaws.
* **Dealer portal used to take over vehicles (2024).** Researchers registered an account on a Kia dealer portal and used its dealer interfaces to obtain the owner's data from a vehicle identification number, which they derived from the licence plate, and to add themselves as users, after which they could lock, unlock, start and locate vehicles from model years 2014 to 2025. The owner received no notification, and the manufacturer fixed the issue before publication. Test cases [OMSP-OPCLOSE-05.3](#omsp-opclose-053-notification-and-logging), [OMSP-OPCLOSE-05.6](#omsp-opclose-056-operator-and-dealer-access) and [OMSP-OPCLOSE-05.7](#omsp-opclose-057-linking-a-vehicle-to-an-account) apply.
* **Administration panel takeover (2025).** Sam Curry and Shubham Shah found that the administration panel of Subaru's connected services let employee passwords be reset without a confirmation token, revealed whether an employee email address was valid, and only enforced its second factor in the browser, giving access to remote start, unlock, location and a year of location history of customer vehicles. Subaru fixed it the day after the report. Test cases [OMSP-OPCLOSE-05.6](#omsp-opclose-056-operator-and-dealer-access) and [OMSP-OPCLOSE-05.8](#omsp-opclose-058-enumeration-and-rate-limiting) target this kind of weakness.

## Test Objectives

* Determine whether remote opening can be requested by someone other than the owner or an authorized operator.
* Determine whether the telematics unit accepts commands only from the authenticated back end.
* Determine whether remote opening is notified and logged.
* Determine whether remote access is removed when ownership changes.
* Determine whether remote commands respect the vehicle state.
* Determine whether operator and dealer access is restricted and audited.
* Determine whether vehicles can be linked to new accounts or third parties without the owner's approval, and whether identifiers can be enumerated.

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

**Example.** A matrix with the test accounts in rows and the test vehicles in columns, where each cell records the result of the locate, unlock and start requests. Any success outside the account's own vehicles is a critical finding, even if it needs an identifier that is visible on the vehicle, such as the vehicle identification number.

**Expected result.** The back end authorizes every command against the relationship between the account and the vehicle and against the permissions of that account.

### OMSP-OPCLOSE-05.2 Command integrity to the vehicle

**Level.** L3

Check whether the command received by the telematics unit is signed by the back end, fresh and addressed to that vehicle, and whether the unit accepts commands from any other source (SMS, local networks, diagnostic interface).

**Evidence.** Description of the command format and of its protection, and the result of sending modified, old or unsigned commands on the bench.

**Example.** On the bench, a command recorded in an earlier session that is executed again an hour later, or a command addressed to another vehicle that is executed, is a fail. A pass rejects both and records a security event in the telematics unit.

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

**Example.** A former owner account that still shows the location of the vehicle the day after the transfer, although the new owner followed the procedure in the manual, is a fail.

**Expected result.** The transfer requires proof of ownership, removes every previous account, shared key and session, and the new owner can see and remove any remaining access.

### OMSP-OPCLOSE-05.5 Vehicle state restrictions

**Level.** L2

Check how the vehicle handles remote opening, window, remote start and remote immobilization commands while it is moving, while the ignition is on and while it is charging.

**Evidence.** Reaction of the vehicle to each command in each state, observed on a closed track or a hardware in the loop bench.

**Example.** A table with one row per command and one column per vehicle state (parked, ignition on, moving at low speed on the track, charging), with the reaction observed. A window that opens remotely while the vehicle is moving is a finding, and a remote immobilization that cuts traction in motion is a severe safety finding.

**Expected result.** Commands that could affect safety are refused or postponed while the vehicle is moving, and remote immobilization only prevents the next start instead of stopping a moving vehicle.

### OMSP-OPCLOSE-05.6 Operator and dealer access

**Level.** L2

Check how operator, dealer and support panels authenticate their users, which vehicles each user can control, and whether their actions are logged and reviewed.

**Evidence.** Authentication methods, the scope of a test operator account and the audit log entries generated by its actions.

**Expected result.** Panels require strong multifactor authentication, users can only act on the vehicles assigned to them, and every action is logged and attributable.

### OMSP-OPCLOSE-05.7 Linking a vehicle to an account

**Level.** L2

Check what is needed to add a vehicle to an account or to become an additional user of it, whether the vehicle identification number, the licence plate or data printed on documents are enough, and whether the request must be confirmed inside the vehicle or approved by the current owner.

**Evidence.** Steps and data required to link a test vehicle to a second test account, and the confirmations and notifications produced.

**Example.** A pass requires the current owner to approve the request in the application and a confirmation on the vehicle screen with a valid key inside. An account that gains control of the vehicle after entering only its vehicle identification number is a fail.

**Expected result.** Linking requires proof of possession of the vehicle and the approval of the current owner, and every new user is notified to the owner and shown in the list of users.

### OMSP-OPCLOSE-05.8 Enumeration and rate limiting

**Level.** L2

With test accounts only, check whether the account, vehicle lookup and command interfaces reveal whether an email address, a vehicle identifier or a licence plate exists, and whether repeated requests from one account or source are limited and raise an alert.

**Evidence.** Responses obtained for existing and non existing test identifiers, and the behavior of the service after a burst of requests agreed with the client.

**Example.** Different error messages for a registered and an unregistered email address in the password reset or security question interface, combined with no limit after hundreds of requests, are a finding, because they let an attacker build a list of targets.

**Expected result.** Responses do not reveal whether identifiers exist, requests are limited per account and per source, and abnormal volumes raise an alert in the security monitoring of the operator.

### OMSP-OPCLOSE-05.9 Third party and delegated access

**Level.** L2

Identify every third party that can send remote commands (telematics providers, fleet platforms, insurers, voice assistants, smartwatch applications) and check the scope and lifetime of the tokens they receive, whether the owner can see and revoke them, and whether their commands are logged with their origin.

**Evidence.** List of integrations with the functions and token lifetime granted to each one, and the result of a revocation by the owner.

**Example.** A table with the columns integration, functions allowed, token lifetime, visible to the owner, revocable by the owner and origin recorded in the log. A voice assistant integration that can unlock the doors, is not listed in the owner's application and keeps working after the owner changes the password is a fail.

**Expected result.** Third parties receive only the functions they need with short lived tokens, the owner can see and revoke each integration, and their commands are logged and notified like those of the owner.

## Remediation

* Authorize remote commands on the back end against the account, the vehicle and the permissions, and sign them end to end.
* Accept commands in the telematics unit only from the authenticated back end and use SMS only to wake it up.
* Notify the owner of every remote opening and log its origin.
* Remove all previous access when ownership changes.
* Check the vehicle state before executing remote commands.
* Protect operator and dealer panels with multifactor authentication, least privilege and audit.
* Require proof of possession and the owner's approval to link a vehicle or add users, avoid responses that reveal whether identifiers exist, and limit request rates.
* Grant third parties only the functions they need, with tokens that the owner can see and revoke.

## Tools

* [Frida](https://frida.re/), to analyze the mobile application.
* [mitmproxy](https://www.mitmproxy.org/), an open source intercepting proxy for HTTP and TLS traffic of the application.

## References

* ["OWASP API Security Top 10 2023". OWASP](https://api-security.owasp.org/editions/2023/en/0x11-t10/)
* ["Web Hackers vs. The Auto Industry: Critical Vulnerabilities in Ferrari, BMW, Rolls Royce, Porsche, and More". Sam Curry. 2023](https://samcurry.net/web-hackers-vs-the-auto-industry)
* ["Hacking Kia: Remotely Controlling Cars With Just a License Plate". Sam Curry. 2024](https://samcurry.net/hacking-kia)
* ["Hacking Subaru: Tracking and Controlling Cars via the STARLINK Admin Panel". Sam Curry and Shubham Shah. 2025](https://samcurry.net/hacking-subaru)
* ["When Your Used Car is a Little Too 'Mobile'". Brian Krebs. Krebs on Security. 2020](https://krebsonsecurity.com/2020/02/when-your-used-car-is-a-little-too-mobile/)
* ["ENISA good practices for security of smart cars". ENISA. 2019](https://www.enisa.europa.eu/publications/enisa-good-practices-for-security-of-smart-cars)
